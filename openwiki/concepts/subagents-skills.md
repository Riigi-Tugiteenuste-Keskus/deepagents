---
type: agent delegation and prompt extensions
title: Subagents, Background Work, and Skills
description: How Deepagents delegates inline, forked, compiled, and remote work, and how skills and memory contribute prompt context. Covers Talon's fresh local agents, attachment controls, background result delivery, and reload lifecycle.
tags: [subagents, skills, delegation, middleware, progressive-disclosure, agent-protocol, talon]
sources:
  - id: openwiki-source-0fc0e47059e4d07e23e50be2
    resource: repo://libs/deepagents/deepagents/graph.py
  - id: openwiki-source-e51c4102234507d1529a2440
    resource: repo://libs/deepagents/deepagents/middleware/async_subagents.py
  - id: openwiki-source-66cf9d0832d3cb55bec2b5ed
    resource: repo://libs/deepagents/deepagents/middleware/skills.py
  - id: openwiki-source-114a1c7a58992fa867a94ef0
    resource: repo://libs/deepagents/deepagents/middleware/subagents.py
  - id: openwiki-source-6a038e6e1a11f450bcafce54
    resource: repo://libs/talon/deepagents_talon/__main__.py
  - id: openwiki-source-ef66a16bd57d322614dc349d
    resource: repo://libs/talon/deepagents_talon/async_subagents.py
  - id: openwiki-source-cd45145a8c3a51b52eab3c2b
    resource: repo://libs/talon/deepagents_talon/background.py
  - id: openwiki-source-665a21e2fbd09a89d3f13ac0
    resource: repo://libs/talon/deepagents_talon/runtime.py
  - id: openwiki-source-2d1f686d24d8182f60108ae7
    resource: repo://libs/talon/deepagents_talon/subagents.py
  - id: openwiki-source-8ca4576d19f02a613c296c83
    resource: repo://libs/talon/tests/test_async_subagents.py
  - id: openwiki-source-82dab853903c3a574614fd1e
    resource: repo://libs/talon/tests/unit_tests/test_background.py
verified:
  - by: openwiki/0.4.2
    at: 2026-09-14T08:06:17.208Z
generated: { by: "openwiki/0.4.2", at: "2026-09-14T08:06:17.208Z" }
---

# Subagents, Background Work, and Skills

Deepagents separates **delegation** from **prompt-source discovery**. `SubAgentMiddleware` runs a local child through `task`; `AsyncSubAgentMiddleware` starts a remote Agent Protocol graph and preserves a handle in agent state. `SkillsMiddleware` makes skill metadata available in the prompt while leaving full instructions on disk until needed. Talon wraps those ideas differently: its local work is fresh, and both local and remote delegation are detached into ephemeral background workers. See [middleware stack](/openwiki/architecture/middleware-stack.md), [context management](/openwiki/concepts/context-management.md), [permissions and HITL](/openwiki/concepts/permissions-hitl.md), and [Talon](/openwiki/integrations/talon.md).

## Select a delegation boundary

`create_deep_agent` classifies every `subagents` specification structurally:

| Specification shape | Runtime boundary | Entry point |
| --- | --- | --- |
| `graph_id` | Remote Agent Protocol graph | async-task tools |
| `runnable` | Caller-provided compiled runnable | inline `task` |
| Other declarative fields | Builder compiles a child agent | inline `task` |

The default local mode is `isolated`; `handoff` is a legacy spelling for the same mode. Only experimental `fork` inherits parent context. Invalid modes, duplicate inline names, and a declarative fork that declares its own `skills` fail validation.

```mermaid
flowchart TD
    Parent["Parent agent"] --> Classify["Classify subagent specification"]
    Classify -->|"graph_id"| Remote["Async task tools and remote graph"]
    Classify -->|"runnable"| Compiled["Caller-owned runnable and task"]
    Classify -->|"declarative"| Build["Build child middleware and task"]
    Compiled --> LocalResult["Wait for child report"]
    Build --> LocalResult
    Remote --> Handle["Return persisted task ID"]
```
*SDK delegation either waits for an inline report or records a remote task handle immediately.*

## Inline `task`: isolation, forks, and reports

`SubAgentMiddleware` exposes one `task(description, subagent_type)` tool. It selects by registered name, returns an explanatory error for an unknown type, and requires a tool-call ID before it can return the parent-side `Command`. The constructor rejects duplicate names.

### Isolated and compiled work

An isolated child gets a state whose `messages` is exactly one `HumanMessage(description)`. The middleware strips parent messages, todos, structured output, the fork marker, and private middleware state. Put all required context and expected output in the description.

This is state isolation, not configuration isolation: LangGraph's ambient per-key configuration merge propagates callbacks, tags, and configurable values. The middleware adds `ls_agent_type="subagent"` tracing metadata, while a child runnable's bound configuration wins collisions. On completion, the middleware forwards compatible non-private, non-excluded state updates and a `ToolMessage`; deliberately public custom state channels may therefore cross the boundary.

The returned state must contain `messages` or the call raises `ValueError`. A non-null `structured_response` is JSON serialized first; otherwise the result is the last non-empty `AIMessage` text. A compiled runnable is opaque and does not inherit `create_deep_agent(state_schema=...)`, so its author must supply a compatible `messages` state schema. Declarative specs are compiled with resolved model, tools, middleware, optional state schema, `interrupt_on`, and response format. They can receive a per-call `configurable["__deepagents_subagent_response_format"]` override; compiled entries cannot.

### Defaults, permissions, and `fork`

A declarative child inherits the parent model, tools, and filesystem permissions unless overridden. Its own permissions replace parent rules; first matching filesystem rule wins. The normal builder begins with filesystem, summarization, and patching middleware, adds declared skills, then applies profile, caching, exclusion, and custom middleware machinery. It auto-adds `general-purpose` with the parent model, tools, permissions, and default stack unless the harness profile disables it or a supplied inline agent already uses that name.

A fork instead constructs the child input from the parent's **effective** history: it removes a trailing unresolved tool-call AI message, applies the parent summarization event, and appends a task preamble. A declarative fork rebuilds the inherited prompt and relevant private state, including parent skill and memory prompt sources when configured; it may not declare a divergent skill library. A compiled fork receives effective messages but not private state. The fork marker keeps a `task` tool in the layout but refuses nested delegation, preventing recursive forks.

## SDK remote asynchronous tasks

`AsyncSubAgentMiddleware` adds `start_async_task`, `check_async_task`, `update_async_task`, `cancel_async_task`, and `list_async_tasks`. Start creates a LangGraph SDK thread and run with the description as a user message, then returns the thread ID as `task_id`. The `async_tasks` reducer merges records by task ID, retaining the remote thread/run IDs and timestamps across updates and compaction.

```mermaid
sequenceDiagram
    participant Main as Main agent
    participant Tools as Async middleware
    participant Server as Agent Protocol server
    Main->>Tools: start_async_task
    Tools->>Server: create thread
    Tools->>Server: create run with description
    Tools-->>Main: task ID and async_tasks update
    Main->>Tools: check or list later
    Tools->>Server: get current run
    Server-->>Tools: run status and final thread values
    Tools-->>Main: result and updated task record
```
*The SDK stores a durable remote-task reference in graph state; it does not push a completion into a later parent turn.*

`check_async_task` fetches the tracked run and, for success, reads the final thread message. `update_async_task` creates a replacement run on the same remote thread with `multitask_strategy="interrupt"`; the `task_id` remains stable but `run_id` changes. Cancellation calls the remote cancellation endpoint and records `cancelled`.

Task listing filters using cached status before live lookup. Terminal `cancelled`, `success`, `error`, `timeout`, and `interrupted` records are not queried; a failed live lookup preserves cached status. Clients are lazy-cached by URL and resolved headers. `x-auth-scheme: langsmith` is added unless supplied; URL-less ASGI transport works only through asynchronous parent invocation.

## Skills and memory as prompt sources

`SkillsMiddleware` implements progressive disclosure. Before an agent session it lists each configured backend source, scans immediate child directories, downloads candidate `SKILL.md` files, and injects a skill index into the system prompt. The index contains source locations, name, description, annotations, recommended tools, and the exact file path to read; full instructions and supporting files are accessed only when applicable.

A skill needs YAML frontmatter with non-empty `name` and `description`. Loading skips malformed YAML, inaccessible or missing content, non-UTF-8 bytes, and oversized files with warnings. Name-format and directory-name mismatch are compatibility warnings rather than rejection. Sources are processed in order and a later skill of the same name wins.

`skills_metadata` and recoverable `skills_load_errors` are private state. Discovery occurs once when that metadata key is absent, including when the initial load found no skills. A custom template must retain `{skills_locations}`, `{skills_load_warnings}`, and `{skills_list}`. `system_prompt=None` disables injection but still loads metadata and logs source errors. For a fork, the builder mirrors the parent skills and memory middleware where needed so inherited state can reconstruct the parent-derived prompt rather than silently losing those prompt sources.

## Talon: fresh agents, explicit attachments, and background results

Talon's async-subagent loader reads `[async_subagents.<name>]` tables from `~/.deepagents/config.toml`. Each entry requires non-empty string `description` and `graph_id`; optional `url` must be non-empty and `headers` must map strings to strings. The loader is fail-closed: a malformed file or any invalid definition logs a warning and raises, rather than starting with only a subset. A missing file means no remote agents.

Talon local specifications compile as fresh task-only agents. They have an optional model and exact configured tool attachments, only retain approval rules for tools they actually receive, and use no checkpointer. Talon rejects SDK `fork` mode. Its replacement `task` wrapper can add unique catalog tools for one named local task, never replace configured tools, and rejects unavailable or delegation tools. A child gets no parent history or skills; put task context and any needed skill directions in its description.

`get_agent_tools` returns a credential-free inventory: local attachment names, selectable main-graph tools, and `null` tools for opaque compiled or remote agents. It also signals saved but inactive changes. This is an operational aid, not a capability grant.

### Talon background lifecycle

Talon's `BackgroundSubagents` intercepts main-agent `task` and `start_async_task` calls and returns a Talon task ID immediately. It keeps jobs only in process memory, requires an owning conversation thread, and limits the shared pool to 128 jobs and four running workers. A job runs with its own thread ID, a 500 recursion limit, and a one-hour timeout. It preserves scoped host context required by child tools, but clears the authorization handler and disables operator approvals; an approval interrupt becomes a result saying that the protected action did not run.

```mermaid
sequenceDiagram
    participant Main as Main Talon turn
    participant Background as Background middleware
    participant Worker as Background worker
    participant Next as Later main turn
    Main->>Background: task or start_async_task
    Background-->>Main: immediate Talon task ID
    Background->>Worker: detached work with job thread ID
    Worker-->>Background: result, failure, timeout, or cancellation
    Next->>Background: collect owner pending results
    Background-->>Next: result as user message data
    Next-->>Background: acknowledge after completed turn
```
*Only a successful later main turn acknowledges a completed non-cancelled result; delivery remains conversation-scoped and in memory.*

For a remote Talon job, the worker streams the configured original graph target with `on_disconnect="cancel"`; a later reload cannot redirect work already started. Results are capped at 64,000 characters. Exceptions are logged but reported using a credential-free generic failure message; timeout has a distinct message. `list_subagents` and `cancel_subagent` are owner-scoped. Cancellation suppresses pending results, including finished-but-unacknowledged ones, while cancelling an already finished job leaves its result available.

When a runtime turn begins, it injects pending result data as user messages before the new request. It acknowledges those IDs only after the main turn completes and returns them in `AgentResult.background_results` so the host can requeue them if it discards the reply. Failed turns count delivery attempts; after three failed attempts, the result is marked dropped. Requeue is limited to IDs from the discarded turn and ignores cancelled or pruned jobs. Background work and queued results disappear on runtime restart.

### Reload is prospective

`reload_subagent_configuration` explicitly resolves definitions, builds a replacement graph under the tools lock, and swaps it in only after success. The reload tool reports failure without exposing configuration and keeps previous agents active. Definitions are not automatically reloaded. An invocation snapshots its graph at the start, and a background worker snapshots the intercepted tool and remote target, so running turns and tasks retain their original capabilities; a reload takes effect for a subsequent turn. Inspect and cancel running work before treating a tool or agent removal as fully effective.

## Focused tests and safe changes

SDK tests cover routing, mode validation, state filtering, fork inheritance and recursion refusal, result extraction, dynamic response formats, async task reducers, headers, list refresh behavior, and ASGI restrictions. Skills tests cover source scanning, parser failure paths, precedence, one-time private state, and template validation.

Talon's focused tests cover fail-closed TOML parsing; fresh local-agent validation and attachment selection; owner and capacity limits; remote target snapshotting and disconnect cancellation; context and authorization isolation; failure and timeout redaction; result acknowledgement, requeue, and three-attempt drop behavior; and reload semantics. Preserve these boundaries when changing the system: state inheritance, capability attachment, result delivery, and prospective reload behavior are security and lifecycle contracts.

## Related

- [Middleware stack](/openwiki/architecture/middleware-stack.md)
- [Context management](/openwiki/concepts/context-management.md)
- [Permissions and HITL](/openwiki/concepts/permissions-hitl.md)
- [Talon](/openwiki/integrations/talon.md)
- [Build a deep agent](/openwiki/workflows/build-a-deep-agent.md)
