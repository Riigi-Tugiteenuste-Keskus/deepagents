---
type: operator workflow guide
title: Run and Change a dcode Session
description: Trace interactive, headless, resume, remote-workspace, approval, MCP, context-offload, ACP, and sandbox dcode sessions from CLI dispatch through server-owned execution and recovery.
tags: [dcode, deepagents-code, cli, sessions, headless, acp, approvals, mcp, hooks, sandboxes, offload]
sources:
  - id: openwiki-source-05106e66a949150d557266a2
    resource: repo://libs/code/deepagents_code/agent.py
  - id: openwiki-source-fdf5afeb1dd1d11652374e88
    resource: repo://libs/code/deepagents_code/app.py
  - id: openwiki-source-a9143c1c174362216a1cfa2c
    resource: repo://libs/code/deepagents_code/approval_mode.py
  - id: openwiki-source-b9ef532d79a0667acf40e58b
    resource: repo://libs/code/deepagents_code/client/launch/server_manager.py
  - id: openwiki-source-074ce96a8baea27a6c43328b
    resource: repo://libs/code/deepagents_code/client/launch/server.py
  - id: openwiki-source-ecf20e7a2684ba0d2ae7d701
    resource: repo://libs/code/deepagents_code/client/non_interactive.py
  - id: openwiki-source-b7d66cbdbe9dae9f133a7c5e
    resource: repo://libs/code/deepagents_code/client/remote_client.py
  - id: openwiki-source-2e03fee957625ca21a1c21af
    resource: repo://libs/code/deepagents_code/main.py
  - id: openwiki-source-ea1089f0d7536fbc96c64866
    resource: repo://libs/code/deepagents_code/offload_api.py
  - id: openwiki-source-a9eb680bb6bdae179f52a3ac
    resource: repo://libs/code/deepagents_code/server_graph.py
  - id: openwiki-source-0f8622164498a685abc913d5
    resource: repo://libs/code/deepagents_code/sessions.py
  - id: openwiki-source-29a60a7d68da0bf4ec625403
    resource: repo://libs/code/deepagents_code/tui/textual_adapter.py
  - id: openwiki-source-030d8bd153a9c3ea2a99cb7d
    resource: repo://libs/code/deepagents_code/workspace.py
  - id: openwiki-source-88fb8e5a1d032ebc6b6d11b3
    resource: repo://libs/code/EXTENSIONS.md
  - id: openwiki-source-a7917911d186cc47811a1430
    resource: repo://libs/code/HOOKS.md
  - id: openwiki-source-1d73b3e2b56b5f0d27273379
    resource: repo://libs/code/README.md
  - id: openwiki-source-6e002fd7a8a5dcb5186cae05
    resource: repo://libs/code/tests/integration_tests/test_compact_resume.py
  - id: openwiki-source-71b99fa3b7baf6ea6b10c6fc
    resource: repo://libs/code/tests/integration_tests/test_offload_server_side.py
  - id: openwiki-source-c8dacdfd6192dd22d24a9362
    resource: repo://libs/code/tests/integration_tests/test_pending_work_recovery.py
verified:
  - by: openwiki/0.4.2
    at: 2026-09-14T08:06:17.208Z
generated: { by: "openwiki/0.4.2", at: "2026-09-14T08:06:17.208Z" }
---

# Run and Change a dcode Session

`deepagents-code` (`dcode`) has three launch shapes: the normal interactive Textual TUI, a one-task headless client, and an ACP server. TUI and headless are clients of a temporary local LangGraph server. ACP is a separate in-process stdio integration, not a normal-session variant.

See [code-agent architecture](../architecture/code-agent.md), [runtime behavior](../architecture/runtime-behavior.md), [configuration layering](../concepts/config-layering.md), [context management](../concepts/context-management.md), [state persistence](../concepts/state-persistence.md), [ACP](../integrations/acp.md), and [MCP](../integrations/mcp.md).

## Choose a mode and establish trust

```bash
curl -LsSf https://langch.in/dcode | bash
dcode

# One bounded CI or scripting task
dcode -n "run the focused tests" --max-turns 8 --timeout 600

# Separate ACP service over stdin/stdout
dcode --acp
```

The working directory is a trust boundary: project artifacts are read before an approval panel exists. Approvals gate model-requested tools, not startup reads. Do not use an untrusted checkout on the host; choose a remote sandbox when execution must be isolated from it.

No `--sandbox` means local execution. A bare `--sandbox` resolves the configured default; a provider name selects it. `--sandbox-id`, `--sandbox-snapshot-name`, and `--sandbox-setup` select or provision the remote environment. Agent construction uses the sandbox as its backend; local mode uses a local filesystem or shell backend. The code interpreter is local-only and rejects a remote-sandbox pairing.

## Dispatch and normalize input before startup

The CLI parses arguments and applies managed policy before an agent launch. If managed configuration cannot be enforced, normal operations fail closed with exit 78. Help and the diagnostic `config`, `doctor`, and `auth path` routes remain available; `threads list`/`ls` and `threads delete` operate on SQLite without starting an agent.

Piped stdin is capped at 10 MiB. Its precedence is an existing headless task, an interactive initial prompt, an auto-detected startup-skill prompt, then a new headless task; explicit `--stdin` requires non-terminal stdin. Headless-only output, turn, timeout, and rubric controls require a task. A headless shell is disabled unless a shell allow-list is supplied. Turn and wall-clock timeout expiry use exit 124.

## Normal TUI and headless session

```mermaid
sequenceDiagram
    participant CLI
    participant Client as dcode client
    participant Server as loopback server
    participant Graph as workspace graph
    participant Store as SQLite state
    participant User
    CLI->>Client: resolved arguments and policy
    Client->>Client: validate explicit MCP configuration
    Client->>Server: start temporary runtime
    Server->>Graph: load configuration and graph
    Client->>Server: wait for agent graph
    Client->>Server: bind thread workspace
    Client->>Graph: stream prompt with thread context
    Graph->>Store: checkpoint state
    Graph-->>Client: messages updates custom events
    Client->>User: render output or interrupt
    User-->>Client: reply or approval
    Client->>Graph: resume stream
    Graph->>Store: persist state
    Client->>Server: stop session runtime
```

*The normal-session sequence: the client owns launch and presentation, while the server owns execution and durability.*

### Startup, server process, and binding

`server_session` builds a resolved `ServerConfig`, validates an explicit MCP file before spawning, serializes configuration through `DEEPAGENTS_CODE_SERVER_*`, and scaffolds a temporary `langgraph dev` workspace with a SQLite checkpointer. The process normally binds `127.0.0.1` on an ephemeral port, waits for the `agent` graph, then creates a `RemoteAgent` and binds the launch workspace. Failed or cancelled startup stops the process; context-manager teardown stops a handed-off process.

A bind is an atomic durable association of a thread with canonical workspace identity, a resource key, configuration fingerprint, and server-resolved workspace policy. The client can claim only session policy and must match the server fingerprint; it cannot supply project policy. Subsequent streams carry the persisted descriptor. The server re-resolves workspace policy on execution and rejects project-policy or configuration drift rather than silently running under changed trust or configuration.

The graph factory requires a thread ID and workspace context for request execution, loads that thread's binding, and selects its workspace runtime. Runtimes use an LRU bounded at 32 entries. MCP discovery, sandbox construction, and `atexit` setup must happen once per runtime; because a sandbox backend is process-wide, a second workspace is rejected after the sandbox is claimed.

While constructing a runtime, the server snapshots workspace environment and credentials, resolves model, built-in tools, MCP tools, and optional sandbox, then passes those resources to `create_cli_agent`. The composite backend and its offload operation are shared by graph execution and the custom offload route. Keep environment, tool, and compaction changes on that server-owned path.

### Streaming, tools, and approvals

`RemoteAgent` requires a thread ID, adds the thread workspace context to every stream, and converts server messages and HITL interrupts into client values. The TUI requests `messages`, `updates`, and `custom` streams with subgraphs, renders output and tool activity, collects an approval or `ask_user` response, and resumes the graph. Rendering changes belong in the TUI/app boundary; tools, interrupt policy, and backends belong in graph construction and `create_cli_agent`.

Interactive approval has Manual, Auto, and YOLO modes. Invalid persisted values fall back to Manual, Shift+Tab omits unavailable modes, and YOLO requires acknowledgement of the current policy version. Classifier-backed Auto is disabled for sandbox-backed runtimes. In headless mode every process creates a new UUID7 thread. Without a shell allow-list shell access is disabled; a restrictive list enables shell middleware and `all` permits unrestricted shell use.

## Resume and state

Checkpoints live in global SQLite state. UUID7 thread IDs are time-sortable, and thread listing uses a covering index to avoid checkpoint blobs while retaining a correct full-scan fallback if index creation fails. Deleting a thread also attempts to remove offloaded history.

TUI `-r` selects the recent eligible thread and `-r <ID>` selects a named thread. A configured absolute or rolling age cutoff blocks stale resumes; the user can choose a fresh thread or exit. A stored-cwd mismatch offers a switch, unknown IDs produce similar-ID suggestions, and database failures or a declined resume fall back to a new thread. Headless always creates a new thread.

A resumed server may have the SQLite checkpoint but lack the temporary server's thread registration. `RemoteAgent.aoffload` registers the thread before posting `/offload`; a custom or old graph without the route instead produces an actionable request to use the built-in dcode server or upgrade it.

## Workspace and server-owned `/offload`

```mermaid
flowchart TD
    Start["Client posts workspace bind"] --> Validate["Server validates cwd and policy claim"]
    Validate --> Claim{"Claim matches server policy"}
    Claim -- no --> BindConflict["Return conflict or validation error"]
    Claim -- yes --> Persist["Persist thread workspace binding"]
    Persist --> Run["Stream graph with binding context"]
    Run --> Request{"User requests offload"}
    Request -- no --> Checkpoint["Checkpoint normal turn"]
    Request -- yes --> Idle{"Thread idle and no pending work"}
    Idle -- no --> OffloadConflict["Return 409 and do not commit"]
    Idle -- yes --> Compact["Use bound runtime offload operation"]
    Compact --> Hook{"Hook needs response"}
    Hook -- yes --> Replay["Repeat operation with same operation ID"]
    Replay --> Compact
    Hook -- no --> Commit["Commit allowed summary state and archive link"]
```

*Workspace binding makes the server authoritative for execution policy, and `/offload` runs only against a quiescent bound thread.*

`/offload` is a server operation, not a client filesystem action. It reads and hydrates the checkpoint, requires an idle registered thread with no pending graph work, checks its workspace binding, and uses the matching runtime's offload operation. The route rejects concurrent, interrupted, unregistered, changed, or pending-work threads with 409 before committing. It permits only the state channels declared by `OffloadStateUpdate`, refusing message writes that could overwrite conversation messages.

The client supplies UX context and fulfills hook prompts, but it does not choose server policy or the offload model transport. The route restores the main model and parameters from the checkpoint and drops the request summarization-model selection; transport, endpoint, proxy, header, and HTTP-client parameters are stripped as defense in depth. Thus a loopback client cannot redirect the server's credentialed summarizer to an endpoint of its choosing.

Offload hook interrupts are resumable HTTP rounds, not a suspended server coroutine: the client repeats the same operation ID with accumulated hook responses, and the server re-executes while replaying answered calls. On client cancellation, `RemoteAgent` calls the operation-specific cancel endpoint and waits for its terminal acknowledgement before re-raising cancellation.

The route distinguishes retry-safe failures from ambiguous persistence: 422 means malformed input and 409 means no commit from a thread conflict; 503 means the runtime could not be built. A 500 can report an indeterminate write, so the operator must run `/context` to determine whether compaction landed before retrying. This avoids both repeated compaction and double-counting model cost.

This design keeps compaction and archive I/O on the backend used by the agent. A resumed thread on a fresh server can therefore read its persisted archive through its own backend; compaction advances a summarization cutoff rather than deleting raw checkpoint messages.

When custom route authentication is configured, `/dcode/*` routes use the same auth middleware as graph routes. Normal local development uses loopback trust, but a deployed or customized server must preserve that route registration and auth configuration rather than treating the client as the authorization authority.

## MCP, extensions, and hooks

`--mcp-config` has highest precedence and is preflight-validated for normal sessions; `--no-mcp` disables MCP loading. Project MCP servers require trust. Experimental project Python extensions require trust and are not automatically placed in dcode's human-approval map.

Hooks run user-privilege commands with JSON lifecycle payloads; project hooks require workspace trust, matching handlers run concurrently and reduce project → user → plugin, and exit code 2 is event-specific blocking. Server hooks wrap both normal tool activity and the offload operation. Keep trusted hook execution and policy resolution separate from a client renderer that only presents hook requests and sends its response.

## ACP is separate

`dcode --acp` does not call `server_session`, start a loopback `langgraph dev` process, or construct a `RemoteAgent`. It imports ACP dependencies, resolves model and project context, loads MCP tools, opens SQLite checkpointing, builds agents for ACP session contexts, and calls `run_acp_agent`; MCP cleanup is in `finally`. Dependency or MCP-load errors return 1 before serving, and serving exceptions are reported as ACP server failures with exit 1. Treat it as an editor-host protocol integration, not headless automation.

## Change and regression guide

| Change | Owning boundary | Focused verification |
| --- | --- | --- |
| CLI syntax, policy, stdin, and exit status | `main.py` | CLI argument and dispatch tests |
| Server scaffolding, environment serialization, binding, and cleanup | `client/launch/server_manager.py` | `test_server_manager.py` plus a launch smoke test |
| Workspace validation, runtime selection, and drift | `workspace.py`, `server_graph.py`, `offload_api.py` | binding and conflict tests |
| Stream conversion and interrupt resume | `remote_client.py`, TUI adapter | stream and approval-resume tests |
| Middleware, approval map, sandbox behavior, and backend routes | `agent.py` | focused agent-construction tests |
| Offload protocol, persistence, and restart | `offload_api.py`, `offload_middleware.py` | `test_offload_server_side.py` and `test_compact_resume.py` |
| Abandoning interrupted graph work | remote-client recovery path | `test_pending_work_recovery.py` |

The server-side offload test constructs the production app with `backend=None`, verifies that `/offload` leaves raw checkpoint messages intact while advancing the summary cutoff, then reads the archive through the agent's own `read_file` tool. Its race case starts a real run while summary generation is blocked and requires that the concurrent message survive whether offload commits or conflicts. Its auth case verifies that a configured auth backend protects `/dcode/threads/.../offload` identically to graph routes. The compaction-resume test adds the restart guarantee; the pending-work recovery test establishes that a graph paused before a tool node is abandoned without executing that tool and records a cancellation `ToolMessage`.
