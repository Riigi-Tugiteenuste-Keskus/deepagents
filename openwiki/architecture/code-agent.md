---
type: "Reference"
title: "dcode Product Architecture"
openwiki_generated: true
verified:
  - by: openwiki/0.4.2
    at: 2026-09-14T08:06:17.208Z
sources:
  - id: openwiki-source-6f5b1b7a043ee1d414708793
    resource: repo://libs/code/ARCHITECTURE.md
  - id: openwiki-source-1728494bdd59604ce9b5f65b
    resource: repo://libs/code/deepagents_code/_server_config.py
  - id: openwiki-source-4d4186e9d62fb4abe495cdd0
    resource: repo://libs/code/deepagents_code/acp.py
  - id: openwiki-source-05106e66a949150d557266a2
    resource: repo://libs/code/deepagents_code/agent.py
  - id: openwiki-source-b9ef532d79a0667acf40e58b
    resource: repo://libs/code/deepagents_code/client/launch/server_manager.py
  - id: openwiki-source-074ce96a8baea27a6c43328b
    resource: repo://libs/code/deepagents_code/client/launch/server.py
  - id: openwiki-source-ecf20e7a2684ba0d2ae7d701
    resource: repo://libs/code/deepagents_code/client/non_interactive.py
  - id: openwiki-source-b7d66cbdbe9dae9f133a7c5e
    resource: repo://libs/code/deepagents_code/client/remote_client.py
  - id: openwiki-source-52d96f61bc4737f02a18cf79
    resource: repo://libs/code/deepagents_code/configuration/resolver.py
  - id: openwiki-source-2e03fee957625ca21a1c21af
    resource: repo://libs/code/deepagents_code/main.py
  - id: openwiki-source-ea1089f0d7536fbc96c64866
    resource: repo://libs/code/deepagents_code/offload_api.py
  - id: openwiki-source-a9eb680bb6bdae179f52a3ac
    resource: repo://libs/code/deepagents_code/server_graph.py
  - id: openwiki-source-030d8bd153a9c3ea2a99cb7d
    resource: repo://libs/code/deepagents_code/workspace.py
  - id: openwiki-source-5dc287d30945406e0821cb29
    resource: repo://libs/code/tests/integration_tests/test_acp_mode.py
  - id: openwiki-source-439d3e6c6f1b62e6d282df3f
    resource: repo://libs/code/tests/unit_tests/test_remote_client.py
  - id: openwiki-source-784e764f7f5eb5169220c3d2
    resource: repo://libs/code/tests/unit_tests/test_server_graph.py
  - id: openwiki-source-877b53371bf970f1b38a1809
    resource: repo://libs/code/tests/unit_tests/test_workspace.py
generated: { by: "openwiki/0.4.2", at: "2026-09-14T08:06:17.208Z" }
---


# dcode Product Architecture

`deepagents-code` (`dcode`) is a reference terminal coding-agent product built on the `deepagents` SDK harness. It packages the harness with a terminal experience, persistence, tools, skills, and optional sandboxed execution.

The product has two intentionally different execution paths:

- **Normal interactive and headless dcode** use a terminal client and an owned local `langgraph dev` server in separate processes. The client owns presentation, input, and approvals; the server owns the model, graph, tools, memory, skills, backend, and checkpoints.
- **`dcode --acp`** is an in-process ACP server over stdio. It builds session-local graphs and does not start `langgraph dev` or use `RemoteAgent`.

This is an ownership boundary, not simply a different transport. Changes to normal server startup, workspace routing, or RemoteAgent should be assessed separately from ACP.

## Normal run: client routes, server executes

Interactive mode uses the Textual app; headless mode uses the same server and `RemoteAgent` arrangement for one task, replacing the UI with stdout streaming. `--quiet` leaves response text rather than tool and file-operation diagnostics. The terminal detail is deliberately subordinate to the boundary: both modes submit execution to the server, where graph state and tool resources live.

```mermaid
sequenceDiagram
    participant User
    participant Client as Terminal client
    participant Manager as Server manager
    participant Server as LangGraph server
    participant Graph as Agent graph

    Client->>Manager: Resolve project and launch settings
    Manager->>Manager: Validate MCP and scaffold workspace
    Manager->>Server: Spawn langgraph dev on loopback
    Manager->>Server: Wait for agent graph readiness
    Manager-->>Client: Return configured RemoteAgent
    User->>Client: Submit prompt or approval
    Client->>Server: Bind workspace for thread
    Client->>Server: Stream run with workspace context
    Server->>Graph: Validate binding and select runtime
    Graph-->>Server: Events and checkpoints
    Server-->>Client: SSE events
    Client-->>User: Render or print output
```

This sequence shows the normal local lifecycle. The server, rather than the terminal, makes the final workspace-to-runtime decision.

### Launch handoff and persistence

`start_server_and_get_agent` captures project context, validates an explicit MCP file before spawning, and scaffolds a temporary LangGraph workspace. It writes a `pyproject.toml`, `langgraph.json`, and a checkpointer module. The generated checkpointer reads the application session database path from an environment variable and yields `AsyncSqliteSaver`; the database path is not embedded in generated source.

`langgraph.json` references `deepagents_code.server_graph:make_graph`. For that built-in graph only, it also installs dcode's authenticated offload HTTP application; a custom graph reference has no `/offload` implementation. The normal server binds loopback and requests an OS-selected ephemeral port instead of taking the usual `langgraph dev` port 2024.

The app serializes resolved launch configuration as `DEEPAGENTS_CODE_SERVER_*` environment variables. `ServerConfig.to_env()` and `ServerConfig.from_env()` form the shared client/server schema. Resolver precedence selects lower numeric ranks first: managed policy, command-line arguments, retained reload values, process environment, user `config.toml`, and typed manifest defaults. See [configuration layering](/openwiki/concepts/config-layering.md).

The child environment is also a safety boundary. Startup strips inherited startup-sensitive variables including `PYTHONPATH`; its original value is carried separately only for approval-gated shell execution. Child profile selection is pinned to the client launch profile.

## Durable workspace routing

`RemoteAgent` is a thin dcode layer over LangGraph's `RemoteGraph`. The underlying client handles HTTP/SSE, `messages-tuple` negotiation, namespaces, and interrupts. dcode normalizes thread IDs and turns streamed message dictionaries into message objects for the Textual adapter, while state snapshots remain serialized server values. On a state-update HTTP 409, it cancels pending or running runs and retries once.

Before streaming or offloading a thread, `RemoteAgent` obtains a workspace descriptor by posting the cwd and, when configured, a session-policy claim and fingerprint to `/dcode/threads/{thread_id}/workspace`; it caches the returned descriptor per thread. This is not client authority: the endpoint resolves policy server-side, rejects project-policy claims and mismatched claims, persists the trusted binding, constructs or verifies its runtime, and creates or updates the live thread metadata. `aensure_thread()` remains an idempotent HTTP registration step for operations after server restart, when durable checkpoints may outlive the server's live thread record.

```mermaid
flowchart TD
    Start["RemoteAgent needs a thread workspace"] --> Claim["POST workspace claim"]
    Claim --> Policy["Server resolves trusted policy"]
    Policy --> Persist["Persist or verify thread binding"]
    Persist --> Build["Build or verify workspace runtime"]
    Build --> Stream["Run carries returned workspace descriptor"]
    Stream --> Verify["make_graph verifies durable binding"]
    Verify --> Match{"Context and policy match"}
    Match -- No --> Reject["Return workspace conflict"]
    Match -- Yes --> Use["Use runtime for resource key"]
```

This flow shows the change-routing invariant: client-provided cwd and session policy are inputs to server validation, while the persisted server result controls execution.

The server canonicalizes cwd and project root and atomically stores a binding in session SQLite. Its public runtime payload omits the persisted policy JSON; the durable policy excludes model credentials and system-prompt material. A later binding or run context must exactly match the stored workspace payload and configuration fingerprint or receives `WorkspaceConflictError`. Older schemas can migrate only after identity and retained session policy checks.

For an execution context, `make_graph` requires both a thread ID and workspace context, validates the durable binding, and routes to the runtime identified by its resource key. Without execution context it uses the configured launch workspace, if any, otherwise a lock-protected process runtime. Each workspace lookup re-resolves policy and rejects project-policy or server-configuration drift even if a runtime is cached; bound extension trust is preserved, so a later grant does not silently alter a bound thread.

## Server runtime composition and constraints

`create_cli_agent` is the composition point for the resolved model, built-in and MCP tools, optional sandbox, filesystem and approval policy, memory, skills, interpreter settings, subagents, grading context, extension registry, and workspace environment and credentials. It returns the compiled graph and composite backend. The server derives its offload operation from that same backend, keeping graph execution and `/offload` on compatible backend resources.

Criteria drafting and rubric grading receive built-in external-context tools and only MCP tools that are explicitly and coherently read-only. Missing, malformed, contradictory, or mutating annotations fail closed.

A no-context runtime is built once under a lock. This prevents repeated MCP discovery, sandbox creation, and `atexit` registration. Context-bound workspace runtimes are cached in a shared-lock LRU keyed by persisted resource key, capped at 32. Construction snapshots the workspace environment and credentials without mutating the server process environment.

Some resources are process-scoped rather than workspace-scoped. The first workspace to use a configured sandbox claims it, and another workspace is refused. LangSmith tracing settings are likewise pinned for the server lifetime; a workspace with different tracing or redaction settings is refused. Use another normal server process when either restriction prevents co-hosting.

Extensions are loaded during workspace runtime construction only when the experimental environment flag is enabled. The server passes the resolved workspace, mode, project trust decision, and configured extension paths to the extension loader; active extensions are bound to the server and shut down through the HTTP app lifespan. Extensions, MCP tools, skills, subagents, sandboxes, hooks, and commands are therefore product composition points, but resource-affecting policy is pinned when the thread binds.

## Failure and teardown semantics

Runtime construction is a startup barrier. A construction failure emits `DEEPAGENTS_STARTUP_ERROR:` and exits with code 1, which allows the parent to identify the cause from child logs. Request-scoped workspace and offload construction contain `SystemExit` and return service-unavailable rather than terminating the server during a request.

The manager stops its owned process if spawn, graph readiness, remote-client setup, or workspace setup fails. Its `finally` cleanup is cancellation-safe. On normal session exit it stops the process and emits queued debug-log notices. POSIX startup uses a dedicated process group so teardown signals and waits for descendants before escalation; Windows hard-kill escalation can reach only the root process handle.

Focused tests protect the boundary behaviors: remote message and interrupt conversion, HTTP 409 recovery, workspace first-bind races and conflicts, non-secret durable policy, workspace cache and drift checks, sandbox ownership, read-only MCP grading tools, and ACP protocol startup.

## ACP stdio mode

`--acp` calls `_run_acp_cli_async` in the launching process. It resolves the initial model and MCP tools, opens a checkpointer for the serving lifetime, and supplies an ACP `build_agent(context)` callback. That callback uses the session's selected model or the resolved default and its cwd to construct `ProjectContext` and call `create_cli_agent`. These graphs are session-local and are not normal workspace-runtime-cache entries.

In Auto mode, dcode uses `AgentServerACP`, which wraps local graph streaming to set trusted Auto approval state and prompt metadata. YOLO requires acknowledgement, and an Auto classifier model is accepted only when resolved approval mode is Auto. ACP failures go to stderr and produce a nonzero status; they do not use the normal server subprocess startup marker. A `finally` block cleans up the ACP MCP session manager.

The ACP smoke test launches `deepagents --acp --no-mcp`, initializes ACP, creates a session at the current cwd, and verifies a session ID. See [ACP](/openwiki/integrations/acp.md).

## Operational change guidance

When changing dcode, route each concern to its owner: client code owns presentation and input; server code owns workspace validation, resources, graph execution, and persisted checkpoints. Preserve the workspace endpoint's server-authoritative claim validation and `make_graph`'s repeat validation together; weakening either permits a client descriptor to select the wrong runtime. Custom graph users need a separate offload strategy.

For usage and adjacent lifecycle details, see [run a dcode session](/openwiki/workflows/run-dcode-session.md), [runtime behavior](/openwiki/architecture/runtime-behavior.md), [context management](/openwiki/concepts/context-management.md), [state persistence](/openwiki/concepts/state-persistence.md), [MCP](/openwiki/integrations/mcp.md), and [configuration layering](/openwiki/concepts/config-layering.md).
