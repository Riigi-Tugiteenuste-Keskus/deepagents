---
type: runtime behavior
title: dcode Runtime Behavior and Failure Handling
description: Request routing, workspace and thread lifecycle, streaming and interruption semantics, error boundaries, and shutdown behavior for the dcode LangGraph runtime.
tags: [dcode, runtime, workspace, threads, streaming, cancellation, shutdown, observability]
verified:
  - by: openwiki/0.4.2
    at: 2026-09-14T08:06:17.208Z
sources:
  - id: openwiki-source-1728494bdd59604ce9b5f65b
    resource: repo://libs/code/deepagents_code/_server_config.py
  - id: openwiki-source-fbcd05ce80d8937d10353ade
    resource: repo://libs/code/deepagents_code/_tool_stream.py
  - id: openwiki-source-05106e66a949150d557266a2
    resource: repo://libs/code/deepagents_code/agent.py
  - id: openwiki-source-b9ef532d79a0667acf40e58b
    resource: repo://libs/code/deepagents_code/client/launch/server_manager.py
  - id: openwiki-source-074ce96a8baea27a6c43328b
    resource: repo://libs/code/deepagents_code/client/launch/server.py
  - id: openwiki-source-b7d66cbdbe9dae9f133a7c5e
    resource: repo://libs/code/deepagents_code/client/remote_client.py
  - id: openwiki-source-c101168dc0286ff6c29ed37f
    resource: repo://libs/code/deepagents_code/model_retry.py
  - id: openwiki-source-ea1089f0d7536fbc96c64866
    resource: repo://libs/code/deepagents_code/offload_api.py
  - id: openwiki-source-a9eb680bb6bdae179f52a3ac
    resource: repo://libs/code/deepagents_code/server_graph.py
  - id: openwiki-source-030d8bd153a9c3ea2a99cb7d
    resource: repo://libs/code/deepagents_code/workspace.py
  - id: openwiki-source-c8dacdfd6192dd22d24a9362
    resource: repo://libs/code/tests/integration_tests/test_pending_work_recovery.py
  - id: openwiki-source-c04c6318f6e59e0d1c9d6182
    resource: repo://libs/code/tests/unit_tests/test_model_retry.py
  - id: openwiki-source-439d3e6c6f1b62e6d282df3f
    resource: repo://libs/code/tests/unit_tests/test_remote_client.py
  - id: openwiki-source-784e764f7f5eb5169220c3d2
    resource: repo://libs/code/tests/unit_tests/test_server_graph.py
  - id: openwiki-source-f598809da8d8fbff2d7ae090
    resource: repo://libs/code/tests/unit_tests/test_server_manager.py
generated: { by: "openwiki/0.4.2", at: "2026-09-14T08:06:17.208Z" }
---

# dcode Runtime Behavior and Failure Handling

Interactive dcode runs the `agent` graph in an owned loopback `langgraph dev` process. The local client is responsible for UI adaptation, session interaction, and forwarding a workspace claim; the server owns graph construction, workspace-policy resolution and validation, backend resources, and checkpointed execution. This separation is important: a client workspace cache is a convenience, not authorization to choose a server runtime. For agent composition, see [Deep Agents Code Architecture](/openwiki/architecture/code-agent.md); for user-facing session procedure, see [Run a dcode session](/openwiki/workflows/run-dcode-session.md).

## Startup and request path

`start_server_and_get_agent` captures the explicit or current project context, pre-validates an explicit MCP configuration, produces and exports `ServerConfig`, scaffolds a temporary LangGraph project, and starts `langgraph dev`. Its default host is `127.0.0.1` and its default port is `0`, allowing an ephemeral port. It waits for the `agent` graph before constructing `RemoteAgent` and configuring it with the workspace's session claim and fingerprint. Until that handoff succeeds, the manager owns the child and its `finally` cleanup stops it even when setup is cancelled.

```mermaid
sequenceDiagram
    participant Client as dcode client
    participant Manager as server manager
    participant Child as LangGraph server
    participant Remote as RemoteAgent
    participant Factory as graph factory
    Client->>Manager: start server and get agent
    Manager->>Manager: capture context and build ServerConfig
    Manager->>Manager: validate explicit MCP and scaffold project
    Manager->>Child: launch on loopback
    Child->>Factory: load make_graph
    Factory->>Factory: build or retrieve runtime
    Manager->>Child: wait for agent ready
    Manager->>Remote: construct client and set workspace claim
    Manager-->>Client: hand off agent and process
```

This sequence shows ownership before and after successful startup. An invalid explicit MCP file fails before spawning; server-side discovery handles non-explicit configuration. The parent and child share `ServerConfig` as the environment-serialized contract. Its policy partition is deliberate: only the client-claimable session policy crosses in the workspace request, while server-resolved project policy remains server controlled.

At construction, `_make_graphs` snapshots the selected workspace environment and credentials, then activates that immutable environment while it resolves the model and creates tools. Blocking bootstrap and construction steps run outside the event loop. The resulting `ServerRuntime` contains the compiled agent, its `CompositeBackend`, MCP metadata, and an offload operation produced from that exact backend. Thus graph execution and server-side offload have one backend and archive policy, rather than independently constructed resources.

Configured sandboxes are process-lifetime resources: creation is cancellation-safe, the opened context is retained, and cleanup is registered for process exit. Unsupported or failed sandbox setup is a startup failure. Experimental extensions receive the workspace, mode, project-trust decision, and explicit paths; load errors are warnings, but active extensions are shut down if later graph construction fails. MCP runtime sessions likewise belong to the server event loop and are not returned to the client.

## Durable workspace routing

A request with LangGraph execution context must supply both a nonempty thread ID and workspace context. `make_graph` then reads the thread's durable binding and selects a runtime for that binding; it does not trust a directory simply because the client supplied one. Calls made without execution context use the configured launch runtime.

```mermaid
flowchart TD
    Request["make_graph request"] --> Context{"Execution context present"}
    Context -- No --> Launch["Return launch runtime agent"]
    Context -- Yes --> Required{"Thread ID and workspace supplied"}
    Required -- No --> Invalid["Raise ValueError"]
    Required -- Yes --> Binding["Read durable thread binding"]
    Binding --> Validate["Resolve and validate current server policy"]
    Validate --> Drift{"Binding still valid"}
    Drift -- No --> Refuse["Raise workspace conflict"]
    Drift -- Yes --> Cached{"Runtime in LRU cache"}
    Cached -- Yes --> Return["Refresh recency and return agent"]
    Cached -- No --> Build["Claim sandbox and build runtime"]
    Build --> Store["Store bounded runtime entry"]
    Store --> Return
```

This flow shows the authority boundary: binding and policy validation occur on the server before runtime selection.

The workspace binding is persisted in `dcode_thread_workspaces`. It canonicalizes a real absolute directory, derives workspace identity from canonical `cwd` and project root, and records canonical policy JSON, a fingerprint, and a resource key. The bind operation uses an immediate SQLite transaction and returns an existing compatible binding or a conflict; older schemas can be migrated only after preserving identity and session-policy compatibility.

`RemoteAgent` initially posts `cwd` and, when configured, its session claim plus fingerprint to `/dcode/threads/{thread_id}/workspace`. It caches the returned server-validated descriptor per thread, and `set_workspace` requires policy and fingerprint together and clears that cache. The server verifies the claim against server-resolved policy before creating the durable binding, so clients cannot enable checkout-scoped or other project settings just by asserting a claim.

The base runtime is lock-protected and constructed once. Workspace runtimes form a separate lock-protected LRU of at most 32 entries keyed by the durable resource key. Before cache reuse or construction, the server resolves current workspace policy and detects both project-policy drift and fingerprint drift. It also reserves a process-wide sandbox for one workspace ID, refusing a second workspace rather than silently sharing that resource. Server-wide tracing settings are similarly pinned for the process lifetime and incompatible workspace tracing settings are refused.

## Streaming, interrupts, and state recovery

`RemoteAgent.astream` requires `config.configurable.thread_id`. It obtains the thread's workspace descriptor, includes it in the runtime context, and delegates SSE framing, `messages-tuple` negotiation, namespaces, and interrupt detection to `RemoteGraph`. The wrapper defaults to `messages` and `updates`, converts streamed message dictionaries and `__interrupt__` payloads for the UI, but preserves state snapshots in server serialization. It logs a count of conversion failures after the stream instead of ending unrelated events.

The shared tool-stream layer keeps tool-call buffering and hook-payload construction consistent between the Textual and headless surfaces. It incrementally accumulates JSON argument fragments, avoids repeated parsing of incomplete data, treats malformed container payloads as a logged non-fatal call-level problem, and keeps whole arguments and fragments mutually exclusive. For hook consumers, `tool.use` fires at most once per real call ID; executed calls receive a terminal `tool.result`, error status also emits `tool.error`, and output is capped with an explicit truncation marker. Timing and UI-specific HITL handling intentionally remain surface-specific.

```mermaid
sequenceDiagram
    participant UI as client surface
    participant Remote as RemoteAgent
    participant Server as LangGraph server
    UI->>Remote: astream with thread ID
    Remote->>Remote: obtain validated workspace descriptor
    Remote->>Server: run with workspace context
    Server-->>Remote: SSE messages and updates
    Remote-->>UI: converted messages and interrupts
    UI->>Remote: cancel or recover pending work
    Remote->>Server: cancel active runs
    Remote->>Server: repair trailing tool calls and write end
    Server-->>Remote: checkpoint state
    Remote-->>UI: success or remaining-work failure
```

The diagram distinguishes stream adaptation from state mutation. State and the development server's live HTTP thread record have different lifecycles. `aget_state` maps a missing thread and the SDK's no-checkpoint state-shape `TypeError` to empty state, but logs and propagates other failures. `aensure_thread` idempotently materializes the HTTP row, allowing state persisted across a server restart to be updated again.

When an update receives a conflict, `RemoteAgent` lists pending and running runs, cancels them concurrently with a ten-second per-run wait, and retries the update once. Failure to obtain or list through the SDK is logged rather than hidden; the retry can then re-raise its conflict. `aabandon_pending_work` is deliberately destructive rather than a resume mechanism: it cancels active runs, appends error results only for unanswered calls in the trailing AI turn, writes `__end__`, then re-reads state and fails if nodes, tasks, or interrupts remain. This prevents queued tools from running after a lost session while preserving valid tool-call/result adjacency.

Server-owned offload is a separate custom HTTP operation but uses the same runtime backend. The client ensures the live thread row, supplies workspace context, validates operation responses, and can fulfill server hook interrupts over bounded resume rounds. If the client task is cancelled, it asks the server cancellation route for a terminal acknowledgement before re-raising cancellation. Server status boundaries distinguish malformed or conflicting requests that commit nothing, unavailable runtime construction, indeterminate commits, and unexpected server faults.

## Failure containment, observability, and shutdown

Model retry middleware wraps a model-node call inside automatic compaction, not an entire agent turn. Its retry budget can come from the request model, so it remains installed even when the startup budget is zero. Therefore a retry can repeat the failed provider attempt without replaying completed tools, summary generation, or archive append. `GraphBubbleUp` remains control flow; only classified transient failures retry while budget remains, using usable `Retry-After` guidance or jittered exponential backoff. Terminal errors are re-raised rather than converted into invented AI output. Correlated attempt and retry stream events include whether visible output may have begun, while diagnostic emission failure is reported without failing the run; consumers can use that signal to mark superseded partial output incomplete.

Runtime construction is a startup barrier. Construction failures emit `DEEPAGENTS_STARTUP_ERROR:` and exit nonzero; parent early-exit health checking extracts that marker for the user-facing failure. Request-scope consumers of `get_server_runtime` must contain `SystemExit` and translate it to an HTTP failure instead of terminating an already-serving process. Remote exceptions are formatted from the server's serialized error type and message when available, preserving a useful boundary between server failure and UI display.

The child launch environment strips `PYTHONPATH` from server startup while preserving it only in a dedicated carrier for downstream execute commands. Local generated configuration uses noop auth; custom operation routes use configured custom-route authentication when a deployment supplies it.

`ServerProcess` owns process teardown. POSIX starts the child in a dedicated process group, sends group `SIGTERM`, waits, and escalates to `SIGKILL` without targeting dcode's own group. Windows uses Ctrl+Break followed by root-process termination, which can leave descendants orphaned. Cleanup signaling failures are logged, so operators should treat a failed stop as potentially leaving a process behind.

## Regression coverage and safe changes

Focused tests cover cached and concurrent graph construction, startup-marker behavior, remote stream conversion and recovery, retry behavior, and cancellation-safe pending-work abandonment. The integration pending-work test builds an in-memory queued `tools` node and verifies that recovery clears the queue, emits an error tool result, and does not execute the tool side effect.

When changing this area:

1. Keep client claims, server policy resolution, durable binding validation, and runtime-cache keys aligned.
2. Do not make a process-wide sandbox or tracing configuration silently reusable by incompatible workspaces.
3. Keep graph and offload creation tied to the same `ServerRuntime` backend.
4. Preserve cancellation-safe startup cleanup and request-scope containment of `SystemExit`.
5. Preserve the recovery order: cancel, repair only the trailing turn, write `__end__`, verify.
6. Validate tool-stream parity across Textual and headless paths when changing shared buffering or surface-specific dispatch.
