---
type: state persistence model
title: State, Sessions, and Workspace Persistence
description: Distinguishes LangGraph checkpoint state, backend-owned files and memory, dcode local and remote session records, offload archives, and Talon conversation archives. Explains their ownership, recovery guarantees, and deletion lifecycles.
tags: [state, persistence, checkpoints, sessions, workspace, langgraph, dcode, talon]
verified:
  - by: openwiki/0.4.2
    at: 2026-09-14T08:06:17.208Z
sources:
  - id: openwiki-source-68ae2141dbec1e0915410ac3
    resource: repo://libs/ARCHITECTURE.md
  - id: openwiki-source-b7d66cbdbe9dae9f133a7c5e
    resource: repo://libs/code/deepagents_code/client/remote_client.py
  - id: openwiki-source-2e03fee957625ca21a1c21af
    resource: repo://libs/code/deepagents_code/main.py
  - id: openwiki-source-ea1089f0d7536fbc96c64866
    resource: repo://libs/code/deepagents_code/offload_api.py
  - id: openwiki-source-620b4c9d0fcbd4c7e6aa0120
    resource: repo://libs/code/deepagents_code/resume_state.py
  - id: openwiki-source-a9eb680bb6bdae179f52a3ac
    resource: repo://libs/code/deepagents_code/server_graph.py
  - id: openwiki-source-0f8622164498a685abc913d5
    resource: repo://libs/code/deepagents_code/sessions.py
  - id: openwiki-source-0fb3334c2f2fc8575c82dca6
    resource: repo://libs/code/deepagents_code/state_migration.py
  - id: openwiki-source-030d8bd153a9c3ea2a99cb7d
    resource: repo://libs/code/deepagents_code/workspace.py
  - id: openwiki-source-627a97f8357a90c7e8c3e3c6
    resource: repo://libs/code/tests/unit_tests/test_state_migration.py
  - id: openwiki-source-877b53371bf970f1b38a1809
    resource: repo://libs/code/tests/unit_tests/test_workspace.py
  - id: openwiki-source-07f9eac13e71bcbdb4e6994b
    resource: repo://libs/deepagents/deepagents/backends/state.py
  - id: openwiki-source-0fc0e47059e4d07e23e50be2
    resource: repo://libs/deepagents/deepagents/graph.py
  - id: openwiki-source-fed4b84a38685f37e58018c5
    resource: repo://libs/deepagents/deepagents/middleware/filesystem.py
  - id: openwiki-source-995d5d95882808a64071f617
    resource: repo://libs/talon/deepagents_talon/archive_saver.py
  - id: openwiki-source-470e982344d3fb19aa4cd0a7
    resource: repo://libs/talon/deepagents_talon/history_backends.py
  - id: openwiki-source-c996df77875d3c6b30ca07cf
    resource: repo://libs/talon/tests/unit_tests/test_archive_saver.py
generated: { by: "openwiki/0.4.2", at: "2026-09-14T08:06:17.208Z" }
---

# State, Sessions, and Workspace Persistence

Persistence is not a single database or lifecycle. A `thread_id` identifies LangGraph checkpoint state, but it neither makes backend data global nor authorizes remote work in an arbitrary directory. Keep these owners distinct:

| Boundary | Durable owner | What it preserves | Important limit |
| --- | --- | --- | --- |
| Agent graph | The configured LangGraph checkpointer | Versioned state, messages, interrupts, pending writes, and resume position for a thread | Durability is only as strong as the selected saver |
| Files and memory | The selected Deep Agents backend/store | Backend-routed filesystem and memory data | Route determines scope and durability |
| Local dcode | `sessions.db` through `AsyncSqliteSaver` | Local LangGraph checkpoints and writes; the thread catalog is derived from them | It is not a separate transcript database |
| Remote dcode | Server checkpoint/thread services plus `dcode_thread_workspaces` | Graph state and a server-authoritative workspace binding | HTTP thread registration is separate from persisted checkpoints |
| Conversation archives | dcode offload storage or Talon's archive store | Historical content outside the active context | Archive and checkpoint commits are not universally one transaction |

See [Backends](/openwiki/concepts/backends.md), [Context management](/openwiki/concepts/context-management.md), [Runtime behavior](/openwiki/architecture/runtime-behavior.md), [Talon](/openwiki/integrations/talon.md), and [Cost and sessions](/openwiki/operations/cost-and-sessions.md).

## Checkpoints are the graph resume authority

Persistence in Deep Agents has two separate axes: LangGraph checkpoints preserve conversation state, message history, interrupts, and resumability per thread, while Deep Agents backends handle filesystem and memory persistence whose durability depends on the backend route.

`create_deep_agent` forwards its optional `checkpointer` and `store` to LangChain's `create_agent`. A checkpointer persists graph state between runs; a backend using a store route separately requires `store`. Thus choose a restart-durable saver for restart-safe graph resume, and choose a backend route for the desired sharing and data lifetime.

The default `StateBackend` is deliberately thread-scoped. It reads and queues `files` updates through LangGraph's `CONFIG_KEY_READ` and `CONFIG_KEY_SEND`; those files are checkpointed with the conversation and do not cross threads. It can run only in graph execution. `fresh=True` applies pending writes through the reducer, so a tool can read a file it wrote in the same superstep.

### Delta channels and schema additions

`DeepAgentState` is the default `state_schema`. It changes only LangChain `AgentState.messages`, using `DeltaChannel(_messages_delta_reducer, snapshot_frequency=50)`. Deltas avoid repeating the entire message list at every checkpoint, while periodic snapshots bound replay depth. The reducer accepts HTTP message representations, replaces duplicate IDs, honors removal tombstones, and resets at `REMOVE_ALL_MESSAGES`; it relies on LangGraph to assign stable message IDs before serialization. `FilesystemState.files` uses the same 50-step delta/snapshot approach.

A custom `state_schema` should extend `DeepAgentState` to retain this channel contract. Since it is a `TypedDict`, that requirement is static type checking rather than runtime `issubclass` validation. dcode resume fields are private checkpoint channels: successful graph model turns write token and effective-model facts with the response; TUI acceptance of goal/rubric choices may use `aupdate_state`; pending proposals and agent status changes are graph-written. Selecting an older checkpoint restores those facts at that checkpoint, not a thread-wide aggregate.

## Local dcode sessions

The CLI hardens its state directory, opens `DEFAULT_STATE_DIR / "sessions.db"`, calls the `AsyncSqliteSaver` setup, and passes that saver into CLI agent graphs. dcode therefore derives its local session list from LangGraph checkpoint metadata rather than copying conversations into another table.

`list_threads` records agent name, timestamps, Git branch, working directory, and latest checkpoint ID, and can enrich entries with a prompt and message count. Agent, branch, and `cwd` filters operate on metadata; `cwd` is an exact string comparison, not path normalization. Its opportunistic covering index avoids loading large checkpoint blobs; if index creation fails, listing remains correct but may be slow.

For a delta checkpoint without inline `messages`, dcode reconstructs the visible count from root-namespace `messages` writes, ordered by checkpoint, task, and write index. It intentionally excludes subgraph writes under the same thread ID. This is a listing calculation, not a second persistence format.

Deleting a local thread removes checkpoint and write rows first, then makes a best-effort attempt to remove its local offloaded-history file. Cleanup failures are logged and do not change the checkpoint deletion result. On startup, dcode also migrates legacy internal state from `~/.deepagents/` into `~/.deepagents/.state/`; it is idempotent and fail-soft, preserves collisions, and moves the SQLite WAL and shared-memory sidecars with `sessions.db`.

## Remote dcode: state, registration, and workspace are separate

`RemoteAgent` is a thin `RemoteGraph` wrapper: streaming/state snapshots are server-owned and snapshots remain serialized until a caller converts them. A checkpoint may survive a development-server restart while the corresponding HTTP thread row is absent. Before remote state mutation or server-owned offload, the client uses idempotent `aensure_thread` registration; that repairs the live thread record but does not itself recreate or replace checkpoint history.

Workspace binding is a separate server-authoritative SQLite record per thread. The server validates a nonempty, absolute, existing `cwd`, resolves its canonical identity and project root, resolves policy itself, and stores version 3 identity, resource key, configuration fingerprint, and policy. Client attempts to claim project workspace policy are rejected.

```mermaid
flowchart TD
    Client["Remote client"] --> Bind["Workspace endpoint"]
    Bind --> Resolve["Resolve workspace and server policy"]
    Resolve --> Record["Durable thread workspace binding"]
    Record --> Mirror["Mirror HTTP thread metadata"]
    Mirror --> Run["Graph execution with context"]
    Run --> Verify["Verify binding and re-resolve identity"]
    Verify --> Runtime["Select workspace runtime"]
    Mirror --> Split["Metadata mirror failure leaves binding durable"]
```

This flow shows the distinct remote records: binding occurs before the metadata mirror, while graph execution revalidates the durable binding.

`BEGIN IMMEDIATE` plus `INSERT OR IGNORE` makes equivalent binds idempotent and prevents concurrent first claims from mixing workspaces. A different workspace or protected policy raises `WorkspaceConflictError`. Compatible older bindings are upgraded only after identity and recorded session-policy checks; current bindings reject configuration drift. On every execution, the public context must exactly match the stored binding, the workspace is resolved again to detect changed identity, and current server policy/fingerprint must still agree. A process-wide sandbox can impose an additional single-workspace refusal.

## Server-owned remote offload is checkpoint-first, with best-effort archive repair

Remote `/offload` is not a client-side state mutation. The client sends one generated `operation_id`, server context, and accumulated hook replies, and reuses that ID while fulfilling at most 32 hook rounds. The client first ensures the HTTP thread exists and attaches the bound workspace. Cancellation waits for the server to acknowledge `cancelled` or `finished`; it is bounded, not a guarantee that an arbitrary network failure is recoverable.

The server locks the thread, rejects active, interrupted, pending, unregistered, or checkpoint-less work, reads and hydrates the checkpoint itself, and verifies the workspace binding. It runs compaction in an isolated offload namespace, then rechecks that the checkpoint did not advance. Only an allowlisted state update may commit: an offload operation may not write `messages`, preventing a late compaction from clobbering a concurrent conversation turn.

```mermaid
sequenceDiagram
    participant Client
    participant API as Offload API
    participant Checkpoint
    participant Archive
    Client->>API: operation ID context and hook replies
    API->>Checkpoint: Read idle checkpoint
    API->>API: Run compaction or request hook
    API->>Checkpoint: Recheck checkpoint then reserve summary state
    API->>Archive: Append historical archive
    API->>Checkpoint: Link archive path
    API-->>Client: Complete result or failure
```

This sequence shows the ordering: checkpoint state is reserved before archive append, and archive linking is a later checkpoint update.

The endpoint has no suspended server coroutine between hook rounds; it reruns the operation and replays replies by stable invocation ID. A 409 means no state committed; 422 means malformed input; 503 means runtime construction did not run the operation. A 500 can be indeterminate: compaction may have happened but the state or archive link could not be confirmed, so users should inspect `/context` rather than blindly rerunning it. Archive append failure after summary reservation also leaves an incomplete archive relationship. In local mode, offload history normally lives under `~/.deepagents/conversation_history` with a private directory; an unwritable home falls back to temporary storage and is explicitly ephemeral. Retention sweeping and deletion are best effort.

## Talon: an independent archive composed with checkpoints

Talon's experimental `ConversationSaver` wraps an async LangGraph saver and a separate `StoreConversationArchive`; the host owns both lifetimes. For a top-level checkpoint carrying trusted Talon channel/chat metadata, it records message revisions in the archive as part of `aput`. Nested checkpoint namespaces and unscoped checkpoints are not archived.

There is no cross-store transaction. The wrapper writes the checkpoint first and appends archive entries afterward; if archive append fails, the checkpoint remains durable and the exception propagates. Retrying the same checkpoint repairs the archive without duplicate revisions. Its lock and cancellation handling wait for both writes to settle, so a history reset cannot race an unfinished archive write.

```mermaid
flowchart TD
    Put["Top level checkpoint put"] --> Scope{"Trusted Talon scope"}
    Scope -->|"No or nested"| Save["Save checkpoint only"]
    Scope -->|"Yes"| Register["Register archive revision"]
    Register --> Save
    Save --> Append["Append committed messages to archive"]
    Append --> Done["Checkpoint and archive available"]
    Append --> Repair["Failure leaves checkpoint durable retry append"]
```

This lifecycle separates the checkpoint's commit from the archive's independently retryable append.

`clear_history` deletes each owned backend thread before deleting its archive registration, and `delete_conversations` refuses the active session. A failure can leave a partially deleted batch or preserved registration for retry after restart; callers must stop chat workers before clearing. Talon history storage is selected by `history_uri` (defaulting to the checkpoint path) and supports SQLite, PostgreSQL, MongoDB, and exactly one plugin entry point for another scheme. Startup is bounded and maps backend details to safe configuration errors.

## Operational rules

- Promise restart resume only when the chosen checkpointer is durable; a backend or archive is not a substitute for graph checkpoints.
- Treat `StateBackend` as checkpointed, thread-local scratch storage. Use an appropriate store/filesystem route for cross-thread or external durability.
- Back up `sessions.db`, `sessions.db-wal`, and `sessions.db-shm` together, and manually inspect migration collisions.
- Do not use checkpoint metadata such as `cwd` as remote authorization. Bind first, retain the returned workspace payload, and expect deliberate refusal on identity or policy drift.
- For remote offload failures labeled indeterminate, verify current context before retrying. The durable owner is the server checkpoint; archive repair is best effort where the two stores cannot transact together.
- In Talon, provision and back up checkpoint and archive stores separately, and make history deletion retryable.
