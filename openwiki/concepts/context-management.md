---
type: context-management concept
title: Context Management and Offload
description: How deepagents and dcode control model-visible context through eviction, summarization, recoverable artifacts, local context, and server-owned offload. These mechanisms remain distinct from checkpoints and long-term memory.
tags: [context-management, summarization, compaction, eviction, offload, middleware, tool-results, conversation-history]
verified:
  - by: openwiki/0.4.2
    at: 2026-09-14T08:06:17.208Z
sources:
  - id: openwiki-source-8896ee5af2462c92e51bfb6e
    resource: repo://libs/code/deepagents_code/local_context.py
  - id: openwiki-source-ea1089f0d7536fbc96c64866
    resource: repo://libs/code/deepagents_code/offload_api.py
  - id: openwiki-source-c100a7d2ff8c43af8ad1b816
    resource: repo://libs/code/deepagents_code/offload_middleware.py
  - id: openwiki-source-9b6cab59e92c8914079f0f53
    resource: repo://libs/code/deepagents_code/offload.py
  - id: openwiki-source-71b99fa3b7baf6ea6b10c6fc
    resource: repo://libs/code/tests/integration_tests/test_offload_server_side.py
  - id: openwiki-source-6a586415ef68cbe7c7967a41
    resource: repo://libs/code/tests/unit_tests/test_offload_api.py
  - id: openwiki-source-9841bc6daf811e4615c54a88
    resource: repo://libs/deepagents/deepagents/middleware/_message_eviction.py
  - id: openwiki-source-64b92f60456305edc143f48a
    resource: repo://libs/deepagents/deepagents/middleware/_overflow_clip.py
  - id: openwiki-source-f763e99e439a1356866a7aa4
    resource: repo://libs/deepagents/deepagents/middleware/summarization.py
generated: { by: "openwiki/0.4.2", at: "2026-09-14T08:06:17.208Z" }
---

# Context Management and Offload

A long-running thread has several independent consumers of a provider context window: static prompt material, tool results, and conversation messages. `FilesystemMiddleware` can evict oversized tool-result text, while `SummarizationMiddleware` turns older conversation into a summary plus a retained suffix. dcode layers hook-aware automatic compaction, local-environment prompt enrichment, diagnostics, and a server-owned `/offload` operation on top.

These controls affect **model-visible context**, not the durable record by default. SDK summarization persists a summarization event that reconstructs the effective request from the raw `messages` checkpoint; it does not delete those raw messages. An archive is a recovery artifact, not long-term memory, and `AGENTS.md` memory is separately injected prompt material. See [State Persistence](/openwiki/concepts/state-persistence.md) and [Cost and Sessions](/openwiki/operations/cost-and-sessions.md).

```mermaid
flowchart TD
    Tool["Tool returns result"] --> Oversize{"Text exceeds configured budget"}
    Oversize -->|Yes| Evict["Write artifact and retain preview"]
    Oversize -->|No| Keep["Keep result in request context"]
    Request["Prepare model request"] --> Trigger{"Summary policy or input budget"}
    Trigger -->|Yes| Partition["Partition old history"]
    Trigger -->|No| Call["Call model"]
    Partition --> Archive["Archive old history"]
    Archive --> Summary["Generate summary and preserve tail"]
    Summary --> Call
    Call -->|Context overflow| Recover["Clip trailing tool results then retry once"]
    Evict --> Read["read_file reads selected ranges"]
```

Caption: Eviction handles individual results, while summarization changes the effective conversation passed to the model.

## Eviction and artifact recovery

For a `ToolMessage` whose extracted text exceeds `tool_token_limit_before_evict`, `FilesystemMiddleware` writes that text to `{large_tool_results_prefix}/{sanitized_tool_call_id}` and replaces it with `TOO_LARGE_TOOL_MSG`. The replacement gives a line-numbered head-and-tail preview and tells the model to call `read_file` with `offset` and `limit`. A failed write leaves the original result in place. The replacement preserves `id`, tool-call identity, metadata, artifact, and non-text content blocks, so image or audio content remains visible.

The prefixes are derived from the backend: a `CompositeBackend` uses its `artifacts_root`, while another backend uses root-level `/conversation_history` and `/large_tool_results`. The backend exposed through `read_file` must therefore resolve the model-visible artifact path. See [Tools and Filesystem](/openwiki/concepts/tools-filesystem.md).

## SDK summarization and overflow recovery

`SummarizationMiddleware.wrap_model_call` first applies a prior `_summarization_event` to reconstruct effective messages, counts messages together with system prompt and tools, and optionally truncates old `write_file` and `edit_file` arguments. It summarizes when its configured trigger fires **or** the complete request exceeds a calculated input budget. With a positive cutoff, it partitions the effective conversation, offloads the old partition, produces an LLM summary, and calls the model with a summary `HumanMessage` plus the preserved suffix. It returns an `ExtendedModelResponse` whose `Command` records `_summarization_event` and `_summarization_session_id` (and any replacement tail messages).

If threshold compaction is not needed, the middleware attempts the normal call. A recognized provider context-overflow error falls back to compaction. The input-budget calculation reserves configured output tokens and five percent headroom from a model's advertised input limit; a recovery must be strictly smaller and within that budget. At most one reduced retry is sent. If that cannot make the request fit, it raises `ContextOverflowError` rather than repeatedly submitting it.

### Conversation archives

A summarization session uses one markdown file, `{artifacts_root}/conversation_history/{session_id}.md`. Each event appends an XML-rendered `## Summarized at` section; it does not overwrite prior archived sections, and it filters prior summary messages because their underlying material is already archived. The middleware reuses `_summarization_session_id` when present or generates and persists a `session_<uuid>` id.

Archiving happens before generating the summary, but archive failure is non-fatal: the summary event records `file_path=None` and the middleware warns that older details are not recoverable from an archive. Inline `data:` media is decoded, deduplicated by content hash, uploaded beneath the history media prefix, and rewritten to typed path references before both archival and summary input. Failed or undecodable media becomes a failed-offload placeholder; a successful archive with such placeholders emits an unrecoverable-media warning.

### Overflow tail clipping

Overflow recovery additionally inspects the retained suffix only when it ends in a consecutive `ToolMessage` batch. The recovery caller supplies a one-token threshold, so every nonempty trailing tool batch is eligible for clipping; the generic helper itself supports token, fraction, and message-based thresholds. Generic results are sent through the normal artifact helper. A `read_file` result is instead shortened to roughly 4,000 leading characters and points back to its original path, avoiding a redundant artifact write. Replacement messages retain their ids for reducer-based checkpoint overwrite; a failed generic write leaves the original message unchanged.

## dcode compaction and server-owned offload

`CLICompactionMiddleware` exposes the model-initiated `compact_conversation` tool and places a `PreCompact` hook gate before automatic threshold compaction and overflow recovery. If the hook declines an ordinary automatic compaction, dcode proceeds with the ordinary model call. If a provider call has already overflowed and the gate refuses recovery, it re-raises that original `ContextOverflowError`. Automatic and asynchronous model-initiated archive cycles use a process-local lock keyed by summarization session, preventing concurrent read-append-rewrite cycles for one archive.

The HTTP operation is deliberately server-owned. `OffloadOperation` reads hydrated checkpoint messages, computes a forced compaction plan, and returns an update containing only summary/session/cost channels—not `messages`. The agent attaches that operation to its own `CompositeBackend` and rejects attachment when the summarizer is bound to another backend; the forced operation, archive, and agent `read_file` route therefore share one backend.

```mermaid
flowchart TD
    Start["POST offload for thread"] --> Idle{"Idle or error status and no pending work"}
    Idle -->|No| Conflict["Return conflict with no commit"]
    Idle -->|Yes| Hydrate["Read and hydrate checkpoint"]
    Hydrate --> Hooks["Run forced compaction hooks"]
    Hooks -->|Interrupt| Resume["Return interrupt for client fulfillment"]
    Hooks -->|Allowed| Plan["Plan summary and deferred archive"]
    Plan --> Recheck{"Checkpoint unchanged"}
    Recheck -->|No| Conflict
    Recheck -->|Yes| Reserve["Commit allowlisted summary and cost state"]
    Reserve --> Append["Append archive under session lock"]
    Append --> Link["Link archive path in event"]
    Link -->|Absent| Rollback["Restore prior archive snapshot"]
    Link -->|Confirmed| Done["Return completed result"]
```

Caption: Forced offload reserves checkpoint state before its artifact side effect and protects against a stale concurrent checkpoint.

### Hooks, ownership, and trusted runtime settings

Forced compaction dispatches a synthetic `compact_conversation` call with `force=True` through `PreCompact` and `PreToolUse`. A hook transport interrupt is returned to the client without a state write. The client fulfills it and sends accumulated responses in another request; the server re-executes the operation from the top, replaying answered hooks. The forced call id derives from the attempt checkpoint namespace, so it remains stable across resume rounds but differs between attempts. Missing hook outcome state fails closed; hook denial yields a denied result.

`/offload` accepts a nonempty `operation_id`, runtime context, and accumulated hook responses, but the path supplies the thread id. It validates consumed context fields, strips client transport-routing model parameters, and replaces client model, model-parameter, and summarization-model choices with checkpointed trusted model settings when available. Thus a client cannot redirect credentialed summary calls to a chosen endpoint; a thread predating model checkpointing uses server launch configuration.

### Commit, conflicts, and cancellation

The route serializes a thread with a process-local lock, permits only `idle` or `error` thread status, and rejects active, interrupted, or pending graph work. It rechecks both idleness and checkpoint identity after planning. If the checkpoint advanced meanwhile, no state is committed, even though a summary model call may already have incurred cost. A `(thread_id, operation_id)` registry rejects duplicate active and terminal requests.

The update allowlist is `_summarization_event`, `_summarization_session_id`, and `_session_cost_usd`; `messages` is forbidden. This prevents server offload from clobbering a concurrent conversation append. Archive work is deferred: `_PendingArchive` snapshots the old archive and appends only after summary state is reserved. If the archive link is confirmed absent, `_ArchiveAppend.rollback` restores that exact previous content or deletes a newly created file. An unreadable link is indeterminate, not success. Cancellation joins the deferred commit task through settlement, then re-raises the original cancellation; the cancellation endpoint cancels an active attempt and waits for a terminal outcome.

Integration coverage verifies server-side forced compaction advances the cutoff without replacing checkpointed messages, that its archive is readable through the agent's `read_file` tool, and that a concurrent turn remains in final state. Restart/resume coverage exercises a persisted remote thread through a production-style client with no client-owned backend and verifies later server recovery of its archive.

## Local context and diagnostics

`LocalContextMiddleware` is prompt enrichment, not archive recovery or memory. It runs a bounded environment-detection shell script through the configured backend on first interaction and stores its snapshot in private state. Because execution is backend-side, the same detection works with a local shell or remote sandbox. A failure, nonzero exit, or empty output omits local context rather than failing the request.

The saved initial snapshot is appended to the system prompt with static MCP and tracing context. After a new summarization cutoff, the middleware detects again; only changed output becomes an internal, escaped `HumanMessage` with a fingerprint and cutoff-specific id. It labels that material as untrusted environment data that supersedes earlier local-context facts. This leaves the cached system-prompt prefix stable across ordinary requests.

`/context-doctor` estimates fresh-session injected context from base prompt, `AGENTS.md` memory, skills, built-in tool schemas, and MCP schemas. It separately reports conversation history and provider-reported usage when available, labels unavailable custom or remote components, and uses about four characters per token. It is a diagnostic estimate, not a persistence mechanism or provider-enforced limit.

## Local storage and operations

In local mode, conversation archives live under `DEEPAGENTS_HOME` (default `~/.deepagents`) in `conversation_history`. If that location is unusable, dcode falls back to private temporary storage and records the condition through `offload_storage_is_ephemeral`; that history may not survive restart. The archive subdirectory is ownership-checked and hardened to `0o700`, while the shared profile root permissions are intentionally unchanged.

Large-result artifacts normally use a hardened per-user temporary directory. If that predictable location is unavailable, dcode exposes the stable `/dcode-artifacts-fallback` virtual prefix and routes it to a private unique temporary directory so persisted model-visible paths stay resolvable.

`sweep_offloaded_history` applies `history.retention_days`; zero disables deletion. Before unlinking an expired regular markdown file, it rechecks mtime through an open descriptor to avoid deleting an archive concurrently refreshed by read-append-rewrite. `delete_offloaded_history` is best-effort local cleanup, rejects thread ids that would escape the archive directory, and does not remove server- or sandbox-owned artifacts.

See [Run a dcode Session](/openwiki/workflows/run-dcode-session.md) for interactive operation and [Runtime Behavior](/openwiki/architecture/runtime-behavior.md) for the wider execution lifecycle.
