---
type: operations reference
title: Cost Tracking and Session Operations
description: How dcode accounts for model usage and estimated cost, persists and resumes sessions, and provides controls and diagnostics for operating threads.
tags: [dcode, sessions, cost-tracking, checkpointing, operations]
verified:
  - by: openwiki/0.4.2
    at: 2026-09-14T08:06:17.208Z
sources:
  - id: openwiki-source-dc8749c06f6da0ecc0666f26
    resource: repo://libs/code/deepagents_code/_session_stats.py
  - id: openwiki-source-9d2d5e136d0c91e85635b155
    resource: repo://libs/code/deepagents_code/_tracing.py
  - id: openwiki-source-fdf5afeb1dd1d11652374e88
    resource: repo://libs/code/deepagents_code/app.py
  - id: openwiki-source-ecf20e7a2684ba0d2ae7d701
    resource: repo://libs/code/deepagents_code/client/non_interactive.py
  - id: openwiki-source-fcc71dc507b62bee0432e12e
    resource: repo://libs/code/deepagents_code/command_registry.py
  - id: openwiki-source-f2ac9d5fb6c7c6a21f241281
    resource: repo://libs/code/deepagents_code/cost_tracking.py
  - id: openwiki-source-620b4c9d0fcbd4c7e6aa0120
    resource: repo://libs/code/deepagents_code/resume_state.py
  - id: openwiki-source-0f8622164498a685abc913d5
    resource: repo://libs/code/deepagents_code/sessions.py
  - id: openwiki-source-29a60a7d68da0bf4ec625403
    resource: repo://libs/code/deepagents_code/tui/textual_adapter.py
  - id: openwiki-source-5775d9bd08f14b550e010f4c
    resource: repo://libs/code/PRICING.md
generated: { by: "openwiki/0.4.2", at: "2026-09-14T08:06:17.208Z" }
---

# Cost Tracking and Session Operations

A dcode thread has two deliberately separate views of usage. The graph checkpoints the durable cumulative estimated cost, while the stream client maintains `SessionStats` for responsive per-request token and cost presentation. Neither is a billing control: estimates are display-only, and dcode does not cap spend or prevent a request based on them.

Related material: [Runtime behavior](../architecture/runtime-behavior.md), [Context management](../concepts/context-management.md), [State persistence](../concepts/state-persistence.md), and [Run a dcode session](../workflows/run-dcode-session.md).

## Ownership and lifecycle

| Concern | Owner | Operational meaning |
| --- | --- | --- |
| Durable thread cost | `CostTrackingMiddleware` and checkpointed `CostState` | The graph's private cumulative total is the recovery-safe figure. |
| Live usage display | `SessionStats` in the stream consumer | A replay-safe client ledger supplies request, token, model, and kind breakdowns. |
| Thread data | LangGraph checkpoints via `sessions.py` | Local threads and selected checkpoints can be listed, resumed, and deleted. |
| Rates | `genai-prices` and optional local fallbacks | Missing or invalid price data makes a request unpriced, not failed. |

```mermaid
flowchart TD
    Request["Completed model request"] --> Recorder["Process-wide recorder"]
    Recorder --> Middleware["Cost tracking middleware"]
    Middleware --> Price["Price delta or omit request"]
    Price --> Checkpoint["Additive checkpoint update"]
    Checkpoint --> Durable["Private thread cost"]
    Request --> Stream["Stream consumer"]
    Stream --> Ledger["Replay-safe SessionStats"]
    Durable --> Display["Cost display"]
    Ledger --> Display
```

*The checkpointed total is durable; stream statistics are a separate presentation ledger.*

## Checkpointed cost accounting

`CostState` owns `_session_cost_usd`, a schema-private checkpoint channel with an `operator.add` reducer. Pricing writes the newly calculated delta rather than reading and overwriting a total, so each checkpoint contributes only the spend it priced.

`_SessionCostRecorder` is installed process-wide as a LangChain callback handler. It records completed requests keyed to a thread but does not price them. Consequently, direct model calls outside the normal model node—including offload/summarization and Auto classification—and subagent calls are covered without each caller adding accounting code. The middleware also has a fallback for the main agent response when callbacks did not record that message, avoiding a double charge when they did.

`after_model` drains records completed since the preceding checkpoint and produces an additive update. `after_agent` drains calls that occurred after the final model step, such as rubric grading, so they normally land in that turn's final checkpoint. Both hooks catch exceptions: they are graph nodes, and an accounting failure must not fail the user turn. A failed charge restores drained records where possible, deferring their charge; records that were dropped because the bounded recorder queue overflowed cannot be recovered.

### Subagents and server-side operations

A nested `CostTrackingMiddleware` resets its local private total in `before_agent`, checkpoints local deltas during its run, then publishes the completed amount in `_session_cost_transfers`. Entries are addressed by checkpoint scope and include the parent `owner_scope`; the parent graph can checkpoint the transfer even if a sibling interrupts. The nested private total itself does not become the parent graph's channel directly.

Server-owned operations need a different boundary. `prepare_operation_cost(state, thread_id)` destructively claims and prices side-model records but returns a `PreparedOperationCost` rather than writing state itself. Persist `PreparedOperationCost.update` atomically with the operation update and commit it, or roll it back if the operation write fails or is abandoned. This includes a zero-cost preparation because it has still consumed records. The offload API follows this pattern and rolls back when it has nothing valid to persist.

## Pricing estimates and overrides

`estimate_cost` accepts LangChain usage metadata and returns USD or `None`. It forwards inclusive `input_tokens` together with cache, audio, and reasoning detail buckets to `genai-prices`; priced detail buckets are subtracted from their enclosing input/output bucket before rates are applied. A model with no rate for a detail leaves those tokens in the ordinary bucket. A missing input/output split, usable model identity, or catalog rate therefore results in no estimate instead of an invented one.

The first successful lazy `genai-prices` import starts one daemon updater that fetches upstream rates hourly. Disable it with `DEEPAGENTS_CODE_PRICES_AUTO_UPDATE=0`, `[update].prices_auto_update = false`, or `DEEPAGENTS_CODE_OFFLINE`. Failed fetches retain the prior snapshot, and an update with fewer providers than the bundled catalog is rejected rather than replacing healthy data.

Only after a primary catalog miss does dcode inspect fallback catalogs: `~/.deepagents/prices.json` first, then bundled `bundled_prices.json`. Upstream rates always win; for a conflicting provider/model pair, the user file wins over the bundle. The user catalog is read once when needed, so restart dcode after editing it. See `PRICING.md` for its provider-array schema and diagnostics. Overrides use private `genai-prices` APIs, so verify this integration whenever that dependency changes.

## Live usage, replay safety, and user controls

`SessionStats` tracks request count, input/output and cache-read/write tokens, estimated USD, priced-request count, and wall time. It also groups data by `(provider, model_name)` and by `UsageKind`. This is a client-side display ledger, not a replacement for the checkpointed cost channel.

```mermaid
sequenceDiagram
    participant Graph as Graph stream
    participant Ledger as Usage ledger
    participant Stats as SessionStats
    Graph->>Ledger: First chunk for a request
    Ledger->>Stats: Record contribution
    Graph->>Ledger: Later chunk
    Ledger->>Stats: Retract prior contribution
    Ledger->>Stats: Record revised contribution
    Graph->>Ledger: Round boundary
    Ledger->>Ledger: Finalize request keys
    Graph->>Ledger: Resume replay
    Ledger-->>Stats: Reject finalized replay
```

*Chunk updates revise one request within a round; finalized entries prevent a resumed round from counting it again.*

A completed `AIMessage` is idempotent. For streamed chunks, `record_message_usage` retracts the exact previous `RecordedRequest` before adding the revised aggregate, which keeps totals and model/kind breakdowns aligned and counts one API call once. Retry attempts use `(attempt_scope, message_id)` to distinguish provider ID reuse. At every stream-round boundary, `finalize_recorded_requests` closes entries and projects scoped entries to bare message IDs, blocking unscoped HITL-resume replay from merging again. Stream consumers must retain that boundary call.

In the TUI, `/cost` renders the active thread's estimated summary; `/tokens` also includes it when nonzero. `/cost` distinguishes priceable calls from unpriced calls rather than treating unavailable estimates as free. A configured session-cost threshold only issues a warning suggesting `/offload` or `/clear`; it does not gate work. At teardown, `print_usage_table` is controlled by `display.show_usage_stats` (default enabled). A configuration-resolution error shows the cosmetic table and logs the problem, except `BlockingError`, which is re-raised.

## Thread persistence, selection, and deletion

Threads are LangGraph checkpoints stored in one SQLite database at `DEFAULT_STATE_DIR/sessions.db`. `get_db_path()` hardens and caches the directory; `get_checkpointer()` yields an `AsyncSqliteSaver` backed by a module-owned connection. New thread IDs are time-ordered UUID7 strings.

`list_threads()` reads latest checkpoint metadata and supports agent, branch, and exact stored-working-directory filters. It ensures a covering index before querying so ordinary lists need not scan blob-bearing checkpoint state. The thread selector can enrich listed rows with message counts and initial prompts reconstructed from checkpoint and writes data.

`ResumeState` defines private versioned channels read from `state_values` when a specific checkpoint is resumed. These include current context-token and model facts as well as goal/rubric state; restoring them avoids replaying or re-tokenizing history and gives values as of the selected checkpoint, not a thread-wide aggregate. The cache-cold fields `_last_model_request_at`, `_last_cache_model_spec`, and `_last_cache_endpoint` are committed together only after a successful model request, preserving a coherent timestamp and request identity.

`delete_thread(thread_id)` deletes checkpoint and write rows, invalidates in-process list/message caches, and then best-effort removes the thread's offloaded conversation-history archive. Its Boolean reflects only checkpoint deletion, so an orphan archive can be cleaned while it returns `False`. Use the thread commands or the selector rather than editing SQLite directly; thread listing and deletion preserve these associated cleanup and cache behaviors.

## Diagnostics and focused verification

For an unexpected total, compare the private checkpoint total with the client `SessionStats` only after identifying their different scopes. Check missing model metadata, unsupported model rates, pricing import/catalog warnings, and server-operation commit/rollback paths before interpreting an omitted request as zero cost. For an interrupted resume, verify stream-round finalization and inspect traces tagged `dcode:resume`: the tag is added only for LangGraph `Command` resume rounds and inherits into model, tool, and subagent child runs.

Focused regression coverage is in `libs/code/tests/unit_tests/test_cost_tracking.py`, `test_session_stats.py`, and `test_sessions.py`. Important cases include callback coverage and middleware failure recovery, nested transfer and prepared-operation settlement, chunk revision and HITL replay, selected-checkpoint restoration, listing filters, and deletion cleanup.
