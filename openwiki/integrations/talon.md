---
type: integration runtime host
title: Talon Runtime Host
description: Talon is an experimental single-assistant asyncio host that connects a Deep Agents runtime to channels, durable history, cron jobs, and background subagents. This page explains its lifecycle, turn replacement, approvals, persistence, and operational limits.
tags: [talon, runtime-host, channels, cron, mcp, experimental]
sources:
  - id: openwiki-source-6a038e6e1a11f450bcafce54
    resource: repo://libs/talon/deepagents_talon/__main__.py
  - id: openwiki-source-cd45145a8c3a51b52eab3c2b
    resource: repo://libs/talon/deepagents_talon/background.py
  - id: openwiki-source-81698d033a5726401d48b135
    resource: repo://libs/talon/deepagents_talon/config.py
  - id: openwiki-source-f55101eb12af3c6ae9b9d823
    resource: repo://libs/talon/deepagents_talon/cron/jobs.py
  - id: openwiki-source-363e56d368aecc6ab73d3e2f
    resource: repo://libs/talon/deepagents_talon/cron/scheduler.py
  - id: openwiki-source-470e982344d3fb19aa4cd0a7
    resource: repo://libs/talon/deepagents_talon/history_backends.py
  - id: openwiki-source-6801a88de6305bc8cbdd259f
    resource: repo://libs/talon/deepagents_talon/host.py
  - id: openwiki-source-cebe4ea270e21dce4de9b074
    resource: repo://libs/talon/deepagents_talon/interfaces.py
  - id: openwiki-source-5c7840a55ecf6660d9f718f2
    resource: repo://libs/talon/deepagents_talon/observability.py
  - id: openwiki-source-665a21e2fbd09a89d3f13ac0
    resource: repo://libs/talon/deepagents_talon/runtime.py
  - id: openwiki-source-fdd0c2c3830b8e9a88502a57
    resource: repo://libs/talon/README.md
  - id: openwiki-source-a69daa62c9a3eb9a49f09bf9
    resource: repo://libs/talon/tests/test_host.py
verified:
  - by: openwiki/0.4.2
    at: 2026-09-14T08:06:17.208Z
generated: { by: "openwiki/0.4.2", at: "2026-09-14T08:06:17.208Z" }
---

# Talon Runtime Host

> **Experimental; not a security boundary.** Talon is alpha software that may change or be removed. It does not provide complete production HITL policy, channel administration gates, sandbox isolation, or multi-tenant isolation. Giving a channel access should be treated as giving its users direct access to the operator's agent, credentials, MCP tools, and local host.

Talon (`libs/talon`) hosts **one assistant** in an asyncio process. `TalonHost` owns the agent runtime, channel adapters, and an optional scheduler; it turns a channel event into a conversation-scoped request and routes the current result back to the originating chat. The runtime also supports detached background subagents whose completed results are fed back into a later main-agent turn.

## Boot, configuration, and managed lifecycle

Run `deepagents-talon` from `libs/talon`. Channel flags or their enablement environment variables select WhatsApp, Telegram, and Discord adapters; `--once` starts and immediately stops the host. The CLI uses `EchoAgentRuntime` when no model is configured. With a model it opens local SQLite checkpoints plus the selected history archive, wraps them in `ConversationSaver`, loads MCP tools, and constructs `DeepAgentRuntime`. It installs `PersistentCronScheduler` only when there is a channel, because scheduled output needs a delivery route.

`DEEPAGENTS_TALON_ASSISTANT_ID` takes precedence over `AGENT_ASSISTANT_ID`, defaults to `default`, and is validated as a safe path segment. `DEEPAGENTS_TALON_MODEL` similarly takes precedence over `AGENT_MODEL`. The default home is `~/.deepagents/<assistant-id>/`, unless `DEEPAGENTS_TALON_HOME` selects its base. `ensure_home()` creates the home, manifest, `agents/`, `cron/`, `channels/`, and `media/inbound/` directories with `0700` permissions, and ensures the per-assistant tool-approval store.

`start()` ensures that home, starts the runtime, binds inbound message callbacks and optional reaction callbacks, starts channels, and then starts the scheduler. A failed partial start unwinds already-started channels and the runtime in reverse order. `run_until_stopped()` installs supported `SIGINT`/`SIGTERM` handlers, while `request_shutdown()` sets the host stop event. During shutdown Talon stops its background dispatch loop, cancels active work and pending approval/authorization futures, stops channels in reverse order, then scheduler and runtime. It attempts every component stop even if an earlier stop failed.

```mermaid
sequenceDiagram
    participant User
    participant Channel
    participant Host
    participant Runtime
    participant Graph
    User->>Channel: Send message
    Channel->>Host: receive_message
    Host->>Host: Lock conversation and replace active turn
    Host->>Runtime: invoke request
    Runtime->>Graph: ainvoke with thread id
    Graph-->>Runtime: Result or interrupt
    Runtime-->>Host: AgentResult
    Host->>Host: Check generation is current
    Host->>Channel: Send result or attachments
    Channel-->>User: Deliver response
```

This is the ordinary channel turn; generation checks prevent an older turn from delivering after replacement.

## Conversation turns, commands, and cancellation

A conversation is always keyed by trusted channel/provider plus that channel's conversation ID. This avoids cross-channel collisions, but it is a deliberate migration boundary: upgrading from the former bare-key scheme leaves old checkpoints and reset counters unreachable. A persisted reset count is appended to the conversation root as `:talon-reset:<n>` for the agent thread ID.

Commands are recognized before normal turns: `/help`, `/new`, `/stop`, `/reset-all-history`, and `/mcp-reload` (case-insensitive, with an optional `@bot` suffix). `/new` cancels the current thread and persists an incremented reset counter; the next request is therefore a fresh thread while old data remains searchable. `/reset-all-history` is available only with a history-capable runtime: it cancels work, clears the archive/checkpoints for that channel and chat, and moves to a new thread. The reset counter is rolled back if clearing history fails, except that a failed rollback write may cause a restart to select a new thread while old history remains stored.

A new ordinary message replaces—not queues behind—an active turn in the same conversation; different conversations can run concurrently. Talon increments a generation, cancels the task, then uses a shared 30-second budget for waiting and `recover_interrupted()`. DeepAgentRuntime repairs pending tool calls in the latest committed state and appends an interruption marker. A replacement can proceed with degraded metadata if recovery fails, but a timeout blocks that conversation until restart. A finished turn may send output only if both its generation and thread are still current.

## Runtime graph and detached subagents

The `AgentRuntime` protocol (`start`, `stop`, `invoke`, `recover_interrupted`) separates host orchestration from implementation. `EchoAgentRuntime` returns the request text. `DeepAgentRuntime.start()` reads the approval snapshot, resolves subagents, and builds a `create_deep_agent` graph with the model, tools, local shell backend, skills, memory, middleware, subagents, approval interrupts, and checkpointer. Each graph call has the Talon conversation ID as LangGraph `thread_id` and a per-invocation recursion limit.

The runtime adds time and messaging tools; persistent archive tools exist only with `ConversationSaver`, cron management tools only with a cron store, and the subagent-reload tool when an assistant directory or loader is configured. History scope, session ID, cron origin, authorization handler, and message handler are context-local for each invocation, then reset. Refresh or explicit MCP reload builds a replacement graph before installing it, so a failed rebuild retains the old graph. Reloaded subagents apply to later turns; active turns and detached tasks retain the graph and capabilities captured at start.

`BackgroundSubagents` detaches supported task-tool work from the main turn. It keeps up to 128 in-memory jobs, with at most four running and a one-hour task timeout. The host polls completed work every second and starts a follow-up turn on the owning thread; it avoids locked or blocked conversations and exponentially spaces repeat delivery attempts. Results are acknowledged only after the main agent completes a turn. If the host discards that turn's stale reply, it requeues the result; failures to process a result three times mark it dropped. `/stop` and `/new` cancel background workers for their conversation; runtime shutdown waits only 10 seconds for workers and leaves runtime resources open if they outlive that wait.

The default backend is non-virtual `LocalShellBackend`, rooted at `DEEPAGENTS_TALON_WORKSPACE` or the current directory. It runs with a scrubbed, non-inherited child environment and a fixed safe `PATH`; this reduces accidental credential propagation, **not** host access or sandbox risk. Retryable provider, parse, context-limit, and transport errors receive exponential backoff. Empty graph text receives configured continuation nudges and then a force-summary prompt. Approval interrupt/resume rounds are capped at 50.

## Channels, approvals, media, and OAuth

A `ChannelAdapter` supplies lifecycle, inbound registration, text/media send, edit, typing, and status operations; a `ReactionChannelAdapter` additionally registers reactions. The host transcribes voice where configured, prepares inbound media/model content, maintains typing best-effort, and sends nonempty output. Markdown media references are attachments only when the resolved file is inside the configured outbound media root; rejected or failed attachments are reported in fallback text.

For a channel-triggered approval interrupt, the host records a future keyed by agent conversation, shows action names and argument previews, and accepts a text decision or matching reaction only from the sender who started the turn. Operator status is separately derived from configured channel exposure; approval handlers are withheld for cron and background-delivery turns. The runtime auto-denies gated tools when the trigger is cron, or when no approval handler exists, rather than waiting indefinitely.

For channel MCP OAuth, the host sends the authorization URL or device code only to the originating chat and accepts a callback only if sender, provider, conversation, binding, and expiry match the pending flow. Authorization values are held outside model content and tracing. `/mcp-reload` calls the optional runtime reload capability and reports only a safe success/failure message; terminal commands `deepagents-talon mcp config` and `deepagents-talon mcp login <server>` support discovery and terminal OAuth.

## History and cron

The standard model-backed CLI uses `ConversationSaver` over `checkpoints.sqlite`: it provides persistent LangGraph checkpoints and a channel/chat-scoped archive. A directly constructed `DeepAgentRuntime` defaults to `InMemorySaver`. Scheduled requests do not enter channel history. `DEEPAGENTS_TALON_HISTORY_URI` can select local SQLite, MongoDB, PostgreSQL, or exactly one trusted installed `deepagents_talon.history_backends` entry point for a scheme; archive records are namespaced by assistant ID while checkpoints stay local. Vector history is optional and may send archive text and queries to its selected embedding provider.

`CronJobStore` keeps assistant-scoped, versioned jobs in `cron/jobs.json`: prompt, schedule/repeat state, origin, next run, and outcome. Its atomic fsynced replacement uses mode `0600`. Agent-facing cron tools are supplied only with a store and use the request's context-local origin.

`PersistentCronScheduler` scans immediately and normally every 60 seconds. A scan failure is logged and retried after the normal interval, leaving jobs due. Before executing a due job it calls `advance_next_run` to claim the interval, then records `ok` or `error`; one-shots and exhausted repeats are disabled by store advancement. It sends nonempty output to the recorded origin unless trimmed output starts or ends with `[SILENT]`. If delivery fails after successful generation, it overwrites the persisted outcome with an error. Scheduled invocations use a job-specific thread and preempt an in-progress follow-up on that thread rather than writing underneath it.

```mermaid
sequenceDiagram
    participant Scheduler
    participant Store
    participant Host
    participant Runtime
    participant Channel
    Scheduler->>Store: Find due job
    Scheduler->>Store: advance_next_run
    Scheduler->>Host: run_scheduled_job
    Host->>Runtime: Invoke job thread
    Runtime-->>Host: Text
    Scheduler->>Store: mark_job_run ok
    alt Text is silent
        Scheduler->>Scheduler: Suppress delivery
    else Text is nonempty
        Scheduler->>Channel: Deliver to recorded origin
        alt Delivery fails
            Scheduler->>Store: mark_job_run error
        end
    end
```

This sequence shows interval claiming before work and the delivery error overwrite.

## Observability and verification

Talon emits redacted structured `talon_event` logs; optional `DEEPAGENTS_TALON_AGENT_ACTIVITY_LOGGING` emits bounded local agent activity and tool previews, not hidden chain-of-thought. LangSmith tracing requires both `LANGSMITH_TRACING` and `LANGSMITH_API_KEY` and receives assistant, conversation, trigger, and request metadata. Traces, MCP servers, remote history stores, and embedding providers are outbound data surfaces. Channel log level follows `DEEPAGENTS_CODE_DEBUG` or `DEEPAGENTS_CODE_LOG_LEVEL` (`DEBUG`, `INFO`, `WARNING`, `ERROR`, or `CRITICAL`).

Focused tests in `test_host.py` cover startup unwind and stop ordering, commands, cancellation/recovery, stale delivery, media containment, approval identity, OAuth binding, scheduled routing, and background result delivery. `test_runtime.py` exercises graph wiring, context scoping, retry/continuation, approvals, reload safety, and backend environment handling. `test_mcp.py` exercises tool loading, configuration refresh, authorization behavior, and argument/protocol handling.

See [architecture overview](../architecture/overview.md), [permissions and HITL](../concepts/permissions-hitl.md), [state persistence](../concepts/state-persistence.md), [subagents and skills](../concepts/subagents-skills.md), [MCP integration](./mcp.md), and [security operations](../operations/security.md).
