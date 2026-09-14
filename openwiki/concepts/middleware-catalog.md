---
type: capability reference
title: Middleware Capability Catalog
description: Capability-to-module map for Deep Agents SDK and Deep Agents Code middleware. It identifies hook timing, prompt, tool, and state effects, plus the graph-assembly boundary that owns each layer.
tags: [middleware, deepagents, deepagents-code, filesystem, context-management, permissions, subagents]
verified:
  - by: openwiki/0.4.2
    at: 2026-09-14T08:06:17.208Z
sources:
  - id: openwiki-source-05106e66a949150d557266a2
    resource: repo://libs/code/deepagents_code/agent.py
  - id: openwiki-source-55d5c39401ac52584ce1f973
    resource: repo://libs/code/deepagents_code/configurable_model.py
  - id: openwiki-source-8896ee5af2462c92e51bfb6e
    resource: repo://libs/code/deepagents_code/local_context.py
  - id: openwiki-source-c100a7d2ff8c43af8ad1b816
    resource: repo://libs/code/deepagents_code/offload_middleware.py
  - id: openwiki-source-dc1e984fa4e6a51458e9ff9d
    resource: repo://libs/code/deepagents_code/plugins/adapters/skills_middleware.py
  - id: openwiki-source-71e473baacaf08609c569e5e
    resource: repo://libs/code/deepagents_code/reliable_rubric.py
  - id: openwiki-source-0fc0e47059e4d07e23e50be2
    resource: repo://libs/deepagents/deepagents/graph.py
  - id: openwiki-source-fc54598423086acf9d53d9fd
    resource: repo://libs/deepagents/deepagents/middleware/__init__.py
  - id: openwiki-source-0fb4155c19dd248acd3ffe4f
    resource: repo://libs/deepagents/deepagents/middleware/_fs_interrupt.py
  - id: openwiki-source-9841bc6daf811e4615c54a88
    resource: repo://libs/deepagents/deepagents/middleware/_message_eviction.py
  - id: openwiki-source-64b92f60456305edc143f48a
    resource: repo://libs/deepagents/deepagents/middleware/_overflow_clip.py
  - id: openwiki-source-7a16b9a53a07e882b7305459
    resource: repo://libs/deepagents/deepagents/middleware/_prompt_caching.py
  - id: openwiki-source-421bc4b065189ae1165ca326
    resource: repo://libs/deepagents/deepagents/middleware/_state.py
  - id: openwiki-source-8b1aaf77fc0430fd00711a73
    resource: repo://libs/deepagents/deepagents/middleware/_tool_exclusion.py
  - id: openwiki-source-454ab6b822ad87c53f679f58
    resource: repo://libs/deepagents/deepagents/middleware/_video.py
  - id: openwiki-source-e51c4102234507d1529a2440
    resource: repo://libs/deepagents/deepagents/middleware/async_subagents.py
  - id: openwiki-source-fed4b84a38685f37e58018c5
    resource: repo://libs/deepagents/deepagents/middleware/filesystem.py
  - id: openwiki-source-46a23efe78a78f9b3cd75d00
    resource: repo://libs/deepagents/deepagents/middleware/memory.py
  - id: openwiki-source-13b8cea81b8a29f0950cc836
    resource: repo://libs/deepagents/deepagents/middleware/patch_tool_calls.py
  - id: openwiki-source-b93c32bc33a8fa17b52b8a0e
    resource: repo://libs/deepagents/deepagents/middleware/rubric.py
  - id: openwiki-source-66cf9d0832d3cb55bec2b5ed
    resource: repo://libs/deepagents/deepagents/middleware/skills.py
  - id: openwiki-source-114a1c7a58992fa867a94ef0
    resource: repo://libs/deepagents/deepagents/middleware/subagents.py
  - id: openwiki-source-f763e99e439a1356866a7aa4
    resource: repo://libs/deepagents/deepagents/middleware/summarization.py
generated: { by: "openwiki/0.4.2", at: "2026-09-14T08:06:17.208Z" }
---

# Middleware Capability Catalog

Middleware is for behavior that must participate in the agent lifecycle—before a run, around every model request, or at tool dispatch—not merely for a callable the model may choose to invoke. `AgentMiddleware` wrappers can alter the request's system prompt, messages, and advertised tools and can maintain typed cross-turn state; a consumer callable in `tools=` runs only after the model has selected it. The SDK public surface is `deepagents.middleware`; underscore-prefixed SDK modules are graph-assembly helpers rather than consumer imports.

This is a capability map, not an API inventory. For stack ordering see [Middleware stack](../architecture/middleware-stack.md); for the domain contracts see [Context management](context-management.md), [Permissions and HITL](permissions-hitl.md), [Subagents and skills](subagents-skills.md), and [Filesystem tools](tools-filesystem.md).

## SDK capability map

| Capability | Middleware and hook timing | Effect and ownership boundary | Assembly location |
| --- | --- | --- | --- |
| Filesystem tools and large result handling | `FilesystemMiddleware`; model and tool-call wrappers | Supplies the allowlisted filesystem tool set; filters unavailable backend capabilities and turns oversized tool output into retrievable previews. It owns filesystem tool behavior, not approval policy. | [`create_deep_agent`](../../libs/deepagents/deepagents/graph.py#L861-L890) |
| Conversation compaction | `SummarizationMiddleware` around model calls; `SummarizationToolMiddleware` exposes `compact_conversation` | Automatically compacts at a threshold and records private recovery state; the tool variant lets the model request eligible compaction. | [`create_deep_agent`](../../libs/deepagents/deepagents/graph.py#L886-L890) |
| Persistent instruction files | `MemoryMiddleware`; `before_agent` then model wrapper | Loads configured `AGENTS.md` material into private state once and normally appends it to each system prompt. | [`create_deep_agent`](../../libs/deepagents/deepagents/graph.py#L904-L915) |
| Progressive skill disclosure | `SkillsMiddleware`; `before_agent` then model wrapper | Discovers skill metadata and advertises paths for later reading instead of placing every skill body in the prompt. | [`create_deep_agent`](../../libs/deepagents/deepagents/graph.py#L861-L865) |
| Blocking specialist delegation | `SubAgentMiddleware`; `task` tool | Delegates to local or compiled child agents and waits for their result; private parent state is stripped at the child boundary. | [`create_deep_agent`](../../libs/deepagents/deepagents/graph.py#L872-L885) |
| Remote background delegation | `AsyncSubAgentMiddleware`; task-management tools | Starts Agent Protocol runs and persists tracked task records while returning a task id immediately. | [`create_deep_agent`](../../libs/deepagents/deepagents/graph.py#L893-L896) |
| Definition-of-done gate | `RubricMiddleware`; natural-stop hook | Runs a separate grader when the main loop would finish; only revision feedback resumes the main model loop. | Caller-supplied middleware; dcode installs its specialization at [`create_cli_agent`](../../libs/code/deepagents_code/agent.py#L3412-L3444). |
| Resumed-history repair | `PatchToolCallsMiddleware`; `before_agent` | Repairs dangling AI tool-call/result pairs before the agent consumes the history. | [`create_deep_agent`](../../libs/deepagents/deepagents/graph.py#L886-L890) |
| Filesystem approval conversion | `_fs_interrupt` plus `HumanInTheLoopMiddleware` | Converts interrupt-mode filesystem rules into per-call HITL predicates. Deny remains filesystem enforcement. | [`create_deep_agent`](../../libs/deepagents/deepagents/graph.py#L916-L921) |
| Provider cache hints | `append_prompt_caching_middleware` | Appends provider-specific prompt-cache middleware ahead of memory. | [`create_deep_agent`](../../libs/deepagents/deepagents/graph.py#L898-L915) |
| Harness tool exclusions | `_ToolExclusionMiddleware`; model and tool-call wrappers | Removes profile-excluded names from requests and rejects those names at dispatch, keeping advertised and executable tools aligned. | [`create_deep_agent`](../../libs/deepagents/deepagents/graph.py#L928-L938) |

## Lifecycle and state boundaries

```mermaid
flowchart TD
    Run["Agent run"] --> Before["before_agent loaders and repair"]
    Before --> Request["Model request wrappers"]
    Request --> Model["Model receives prompt messages and tools"]
    Model --> Calls{"Tool calls"}
    Calls -->|"yes"| ToolWrap["Tool wrappers enforce or transform"]
    ToolWrap --> Request
    Calls -->|"no"| Grade{"Rubric active"}
    Grade -->|"needs revision"| Feedback["Synthetic grader feedback"]
    Feedback --> Request
    Grade -->|"no or terminal"| Done["Finish"]
```

The lifecycle shows where capabilities belong: `before_agent` establishes or repairs state, model wrappers construct every request, tool wrappers govern execution or results, and rubric evaluation operates at the natural-stop boundary.

Middleware-only state should use `PrivateStateAttr` where it must not enter public agent I/O or cross a subagent boundary. `private_state_field_names` resolves this marker across assembled schemas before assigning the resulting keys to `SubAgentMiddleware`. A schema with unresolvable annotations is skipped with a warning, which means its purported private fields can be forwarded to and merged back from children.

## Filesystem, output, and permission ownership

`FilesystemMiddleware` can build an allowlisted set from `ls`, `read_file`, `write_file`, `edit_file`, `delete`, `glob`, `grep`, and `execute`. An explicit allowlist must include `read_file`; naming `execute` or `delete` does not overcome a backend capability check. It proactively offloads oversized tool output to artifact storage and replaces text with a head-and-tail preview that tells the model how to retrieve the original. If storage fails, it retains the original result; exceptions from the underlying tool propagate. `_message_eviction` provides the shared preview helper, while `_overflow_clip` implements the summarization overflow fallback: `read_file` is head-sliced with its source pointer, whereas other results are offloaded and stubbed. `_video` is a lazy PyAV boundary: video `read_file` uses offset and limit as seconds and returns sampled text-and-image frames.

Authorization and approval are deliberately separate. `FilesystemMiddleware` enforces deny rules. `_fs_interrupt` turns interrupt rules into `HumanInTheLoopMiddleware` configuration: exact operations match the target path; bulk operations interrupt when their subtree can intersect a protected rule, and a pathless bulk operation is conservatively interrupted. The SDK rejects unscoped filesystem permissions when the backend can execute commands because execute-level permission rules do not exist. `_ToolExclusionMiddleware` is presentation/dispatch consistency, not an authorization boundary.

## Context, memory, skills, and caching

`SummarizationMiddleware` creates a summary and offloads evicted history when its token threshold is crossed; its private event state reconstructs later effective requests from the summary and retained messages. A `ContextOverflowError` triggers an attempted fallback compaction and trailing tool-result clipping even if the normal threshold did not fire. `SummarizationToolMiddleware` provides model-invoked compaction, and `create_summarization_tool_middleware` creates the paired tool layer using model-profile defaults.

`MemoryMiddleware` loads configured `AGENTS.md` sources into private `memory_contents` before the run and injects the resulting persistent context by default. `system_prompt=None` disables injection but not loading. `SkillsMiddleware` implements progressive disclosure through backend APIs only: sources are processed in order, later duplicate names win, and checkpointed `skills_metadata` avoids discovery on resume.

`append_prompt_caching_middleware` always appends Anthropic caching and adds Bedrock and Fireworks caching only when their optional packages are installed. It is inserted before memory, allowing memory to add the later Anthropic cache breakpoint. Tool exclusion is appended after custom middleware, so a custom model wrapper cannot re-advertise an excluded tool.

## Delegation, quality, and repair

`SubAgentMiddleware` exposes a synchronous `task` tool: the parent waits for its child. `AsyncSubAgentMiddleware` instead launches remote Agent Protocol work through the LangGraph SDK, returns a task id immediately, and tracks that task in state for later management. Keep this distinction visible to callers: these mechanisms have different latency and persistence semantics.

At a natural stop, `RubricMiddleware` invokes its structured grader. The grader can return `satisfied`, `needs_revision`, or `failed`; the middleware itself can also produce `max_iterations_reached` or `grader_error`. Only `needs_revision` adds a synthetic `HumanMessage` and continues the loop. `PatchToolCallsMiddleware` runs before the agent: it finds valid and invalid AI tool calls with a non-null id that have no matching tool result, inserts an error `ToolMessage` immediately after the AI message (with a malformed-arguments explanation for invalid calls), and replaces the complete message list. It omits hook inputs from traces by default.

## Deep Agents Code overlay

Deep Agents Code constructs its own middleware list and passes it to the SDK factory, so dcode policy augments or replaces the SDK layer rather than becoming a second agent runtime.

| dcode concern | Middleware and behavior | Assembly location |
| --- | --- | --- |
| Runtime model selection | `ConfigurableModelMiddleware` is intended as an outer wrapper; it reads `runtime.context` model and model settings, reroutes the request, and can checkpoint private resume metadata. | Main and child assembly in [`create_cli_agent`](../../libs/code/deepagents_code/agent.py#L3300-L3313); final handoff at [`create_deep_agent`](../../libs/code/deepagents_code/agent.py#L3488-L3500) |
| Local environment context | `LocalContextMiddleware` runs a backend detection script on first interaction, stores a private snapshot, and appends changed post-summary context as an internal message rather than churning the cached prompt prefix. Detection failure only omits context. | Added only for executable backends in [`create_cli_agent`](../../libs/code/deepagents_code/agent.py#L3053-L3062) |
| CLI compaction and `/offload` | `CLICompactionMiddleware` is created from the SDK summarization-tool middleware, installs dcode retry ownership, and is also retained by `OffloadOperation` for the server-owned offload boundary. | Creation and attachment in [`create_cli_agent`](../../libs/code/deepagents_code/agent.py#L3164-L3220); factory in [`offload_middleware.py`](../../libs/code/deepagents_code/offload_middleware.py#L1597-L1625) |
| dcode skills | `PluginSkillsMiddleware` extends SDK skills loading with recursive plugin discovery and namespace-qualified names, while ordinary sources retain SDK behavior. | Constructed during [`create_cli_agent`](../../libs/code/deepagents_code/agent.py#L2960-L2975) |
| CLI rubric verification | `ReliableRubricMiddleware` specializes the SDK rubric with request-selected grader model, verification middleware, and hidden retry stream output. | [`create_cli_agent`](../../libs/code/deepagents_code/agent.py#L3316-L3444) |
| Filesystem allowlist replacement | When `fs_tools` is explicit, dcode supplies a replacement `FilesystemMiddleware` using its composite backend and injects the same restriction into its subagent specifications. | [`create_cli_agent`](../../libs/code/deepagents_code/agent.py#L3222-L3254) |

## Safe change guidance

Use a plain tool for isolated consumer behavior; use middleware when the capability changes requests, needs lifecycle hooks, or owns persistent state. Preserve the distinction between filesystem enforcement, HITL assembly, and profile exclusions. When changing an assembly boundary, test both sync and async hooks, checkpoint/resume behavior, and the model-visible tool list as well as actual dispatch. Focused tests live under `tests/unit_tests/middleware/` and the relevant agent, permissions, profile, and subagent tests under `tests/unit_tests/`.
