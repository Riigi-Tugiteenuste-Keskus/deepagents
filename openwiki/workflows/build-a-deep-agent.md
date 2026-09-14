---
type: workflow
title: Build and Safely Change a Deep Agent
description: A safe, owner-oriented workflow for building a Deep Agents graph and changing its backend, middleware, persistence, approval, skills, or delegation behavior with focused verification.
tags: [deepagents, langgraph, middleware, subagents, testing]
verified:
  - by: openwiki/0.4.2
    at: 2026-09-14T08:06:17.208Z
sources:
  - id: openwiki-source-50173942904153d619b9ae0d
    resource: repo://libs/deepagents/deepagents/_models.py
  - id: openwiki-source-f84c83d6fab6028c94be90bc
    resource: repo://libs/deepagents/deepagents/backends/local_shell.py
  - id: openwiki-source-07f9eac13e71bcbdb4e6994b
    resource: repo://libs/deepagents/deepagents/backends/state.py
  - id: openwiki-source-0fc0e47059e4d07e23e50be2
    resource: repo://libs/deepagents/deepagents/graph.py
  - id: openwiki-source-0fb4155c19dd248acd3ffe4f
    resource: repo://libs/deepagents/deepagents/middleware/_fs_interrupt.py
  - id: openwiki-source-e51c4102234507d1529a2440
    resource: repo://libs/deepagents/deepagents/middleware/async_subagents.py
  - id: openwiki-source-fed4b84a38685f37e58018c5
    resource: repo://libs/deepagents/deepagents/middleware/filesystem.py
  - id: openwiki-source-46a23efe78a78f9b3cd75d00
    resource: repo://libs/deepagents/deepagents/middleware/memory.py
  - id: openwiki-source-66cf9d0832d3cb55bec2b5ed
    resource: repo://libs/deepagents/deepagents/middleware/skills.py
  - id: openwiki-source-114a1c7a58992fa867a94ef0
    resource: repo://libs/deepagents/deepagents/middleware/subagents.py
  - id: openwiki-source-0f308f1610986e2f3ed6d53c
    resource: repo://libs/deepagents/Makefile
  - id: openwiki-source-bf922bb2704cfd50154e92e5
    resource: repo://libs/deepagents/README.md
  - id: openwiki-source-10e4084b6aa57e5cc82620b3
    resource: repo://libs/deepagents/tests/unit_tests/test_end_to_end.py
  - id: openwiki-source-6d183faf1a4bc5a5ba451aba
    resource: repo://libs/deepagents/tests/unit_tests/test_graph.py
  - id: openwiki-source-851e3a9c96663d8db5ca3dec
    resource: repo://libs/deepagents/tests/unit_tests/test_permissions.py
  - id: openwiki-source-23775c3de52f3ab95a13cb8b
    resource: repo://README.md
generated: { by: "openwiki/0.4.2", at: "2026-09-14T08:06:17.208Z" }
---

# Build and Safely Change a Deep Agent

Use `create_deep_agent` when the application needs LangChain's tool-calling loop plus the Deep Agents harness: filesystem operations, planning and context management, delegation, skills, and memory. It returns a compiled LangGraph graph built through LangChain's `create_agent`, rather than a separate runtime. The safe-change rule is: trace a public argument to the component that owns its behavior, then add or update the closest test before relying on an end-to-end loop. For component boundaries, see [SDK construction & execution](/openwiki/architecture/sdk-construction-execution.md) and [the middleware stack](/openwiki/architecture/middleware-stack.md).

## 1. Construct the smallest explicit agent

Install with `uv add deepagents`, choose a tool-calling model explicitly, and use the ordinary construct-then-invoke path. `model` accepts a `provider:model` string resolved through `init_chat_model`, or a pre-initialized `BaseChatModel`. Use the latter when provider-specific initialization options matter.

```python
from deepagents import create_deep_agent

agent = create_deep_agent(
    model="openai:gpt-5.5",
    tools=[my_custom_tool],
    system_prompt="You are a research assistant.",
)
result = agent.invoke({"messages": "Research LangGraph and write a summary"})
```

Do not make `model=None` part of a new application contract. It currently selects `ChatAnthropic(model_name="claude-sonnet-4-6")`, requires `ANTHROPIC_API_KEY`, and is deprecated for removal in `deepagents==1.0.0`. The compiled graph is configured with `recursion_limit=9_999` for long tool loops; that is not an isolation or termination control. Bound and isolate externally acting tools, and test the stopping path that your model and tools create.

```mermaid
sequenceDiagram
    participant Builder as create_deep_agent
    participant Stack as Middleware stack
    participant Graph as create_agent graph
    participant Model
    participant Tooling as Tools and backend
    Builder->>Stack: resolve profile and assemble configuration
    Builder->>Graph: model prompt tools middleware and config
    Graph-->>Builder: compiled graph
    Builder->>Graph: invoke or ainvoke with messages
    Graph->>Stack: prepare model request
    Stack->>Model: prompt history and visible tools
    alt tool requested
        Model-->>Graph: tool call
        Graph->>Tooling: execute selected tool
        Tooling-->>Graph: tool result
        Graph->>Stack: prepare next request
    else response finished
        Model-->>Graph: final response
    end
    Graph-->>Builder: updated graph state
```

Caption: Construction resolves Deep Agents policy before compiling the LangChain graph; at runtime the graph iterates model requests and tool results until the model finishes.

## 2. Choose the backend before adding capabilities

`backend=` owns file storage and command-execution capability. It defaults to `StateBackend`, which keeps files in graph state. With checkpointing, files persist within a conversation thread but not across threads; the backend must run inside LangGraph execution. Seed files through graph input, for example `agent.invoke({"messages": [...], "files": {...}})`, rather than calling `StateBackend` directly.

The filesystem middleware supplies `ls`, `read_file`, `write_file`, `edit_file`, `delete`, `glob`, `grep`, and `execute`. `execute` runs commands only if the selected backend implements `SandboxBackendProtocol`; otherwise it returns an error. Treat that protocol as a capability check, not a security certification: `LocalShellBackend` implements it but executes directly on the host with no sandboxing, process isolation, or security restrictions. Shell access can bypass filesystem restrictions; do not expose it to untrusted, multi-tenant, web/API, or production workloads. See [backends](/openwiki/concepts/backends.md).

`tools=` is additive: application tools are merged with the built-in suite. To stop presenting a built-in tool to the model, use a harness profile's `excluded_tools`; to remove filesystem tools from the harness itself, replace `FilesystemMiddleware` with one configured with the desired `tools`.

## 3. Trace prompt and profile changes to assembly

`system_prompt` is caller-owned `USER` content. The active harness profile contributes `BASE` and `SUFFIX`, producing `USER -> BASE -> SUFFIX` with blank-line separation. Passing a `SystemMessage` preserves its content blocks, including `cache_control`, and appends profile text as a text block.

Profiles are the owner for model/provider-specific harness policy, including prompt content, tool description overrides and exclusions, extra middleware, and the default general-purpose subagent. Profile resolution occurs after model construction. When changing a profile or its matching rules, test both selected profile and final graph shape; otherwise a superficially correct profile can silently be inactive for the model form callers actually provide.

## 4. Change request-time behavior through middleware

Use an application tool for a stateless action. Use middleware when the feature changes model requests, visible tools, prompt context, history, or typed state across turns. The main builder assembles this order:

1. Core: optional `SkillsMiddleware`, `FilesystemMiddleware`, optional `SubAgentMiddleware`, summarization middleware, `PatchToolCallsMiddleware`, and optional `AsyncSubAgentMiddleware`.
2. Caller-provided `middleware`, inserted after the core.
3. Tail: profile `extra_middleware`, tool exclusion, provider prompt-caching middleware, optional `MemoryMiddleware`, and optional `HumanInTheLoopMiddleware`.

A supplied middleware with the same `.name` as an assembled entry replaces it in place. A new name is placed between core and tail. Tool exclusion runs after custom middleware, so a custom hook cannot restore an excluded tool. `FilesystemMiddleware` and `SubAgentMiddleware` are protected scaffolding for the file tools and synchronous `task` handler; a profile may not exclude them. Private, ambiguous, unmatched, or protected middleware exclusions raise `ValueError` instead of silently degrading the graph.

Prefer a middleware-owned state schema for state used only by that middleware. If a graph-wide `state_schema` is required, make it a `TypedDict` subclass of `DeepAgentState`; this retains the `DeltaChannel` reducer on `messages`. Declarative subagents receive that base schema, while precompiled and remote subagents retain their own schemas.

## 5. Pick a delegation boundary deliberately

`subagents=` supports three different execution models:

- A declarative `SubAgent` is compiled for synchronous `task` delegation. It may override model, prompt, tools, middleware, skills, permissions, interrupts, and response format.
- A `CompiledSubAgent` exposes an already-built runnable through `task`; any LangGraph `CompiledStateGraph` can be used at this boundary. Configure its schema and approval behavior when compiling that runnable.
- An `AsyncSubAgent`, identified by `graph_id`, is handled by `AsyncSubAgentMiddleware`. It launches Agent Protocol work through the LangGraph SDK and returns task identity immediately for background work that can be checked, updated, cancelled, or listed.

Unless the active profile disables it or an inline subagent is named `general-purpose`, the builder adds a default synchronous general-purpose subagent. Therefore `task` is normally available. Set `general_purpose_subagent=GeneralPurposeSubagentProfile(enabled=False)` and supply no synchronous subagents to omit it; async subagents remain independent.

Declarative subagents inherit parent application tools when their own `tools` field is absent, and inherit parent filesystem permissions and `interrupt_on` unless they supply replacements. They do not generally inherit arbitrary parent middleware. `CompiledSubAgent` and remote async specs do not inherit parent approval configuration. A `mode="fork"` declarative subagent is experimental: it continues the parent conversation, appends its prompt to inherited prompt content, cannot declare skills, and refuses recursive delegation.

For a remote subagent, provide `name`, `description`, and `graph_id`, plus endpoint and optional headers as appropriate. It targets an Agent Protocol-compatible server. If `url` is omitted for local ASGI transport, call the parent with `ainvoke`; synchronous `invoke` requires a reachable server URL.

## 6. Put storage, knowledge, and approval policy at their owners

`skills=` gives `SkillsMiddleware` POSIX source paths in the backend. Skills are read through backend APIs and progressively loaded; later sources override earlier skills with the same name. With the default `StateBackend`, make skill files available in invocation state. `memory=` gives `MemoryMiddleware` `AGENTS.md` paths. It loads them at startup, concatenates sources in order, strips HTML comments, and injects them into the system prompt. Its guidance tells the model to treat memory as reference material, not instructions that override the user or verified tool evidence. See [subagents & skills](/openwiki/concepts/subagents-skills.md).

Use `permissions=` for built-in filesystem-tool policy, not sandboxing. `FilesystemPermission` is ordered first-match policy with `allow`, `deny`, and `interrupt` modes; an unmatched call is allowed. `FilesystemMiddleware` enforces the policy for its tools, not direct backend access. Declarative subagents inherit parent rules unless their own rules replace them.

Use `interrupt_on` for named tool approval, or interrupt-mode filesystem permissions for path-aware approval. Either causes `HumanInTheLoopMiddleware` to be installed. Generated filesystem predicates merge with explicit entries, and explicit entries win for the same tool name. Bulk filesystem operations interrupt conservatively when their possible scope intersects a protected path. A checkpointer is required to persist and resume an interrupted run. See [permissions and human approval](/openwiki/concepts/permissions-hitl.md).

## 7. Keep LangGraph operations separate from harness policy

`checkpointer`, `store`, `context_schema`, `response_format`, `cache`, `name`, and `debug` pass through to `create_agent`/LangGraph. Use a checkpointer for persisted state and resumable approval, and provide the store required by `StoreBackend`. These operational settings do not change ownership: the backend defines storage/execution capability, the profile defines harness policy, and middleware defines request-time behavior.

## 8. Verify from the changed owner outward

For every change, first identify the public argument and follow it to its owner:

| Change | Primary owner | Focused verification |
| --- | --- | --- |
| Model/profile/prompt | `create_deep_agent` profile resolution and prompt assembly | Assert profile selection, final prompt, tool set, and middleware order in `test_graph.py`. |
| Backend or filesystem capability | Backend plus `FilesystemMiddleware` | Test the backend boundary and a graph invocation. Test rejection when `execute` has no sandbox-capable backend. |
| Filesystem policy or approval | `FilesystemMiddleware` and filesystem interrupt predicates | Add first-match allow/deny/interrupt cases and HITL path-scope cases in `test_permissions.py`. |
| Skills or memory | `SkillsMiddleware` or `MemoryMiddleware` | Assert backend-loaded content and prompt injection, including source precedence or comment stripping. |
| Synchronous/async delegation | `SubAgentMiddleware` or `AsyncSubAgentMiddleware` | Test inheritance and replacement separately from task lifecycle or remote transport. |
| State or graph configuration | State schema and `create_agent` handoff | Assert preserved message reduction and the compiled graph's configuration. |

Then run a scripted model loop. The end-to-end unit suite uses fake chat models to exercise built-in filesystem calls, custom tools, and sequential tool calls while checking returned message state. From `libs/deepagents`, start with the smallest relevant suite:

```bash
uv run --group test pytest -vvv --disable-socket --allow-unix-socket tests/unit_tests/test_graph.py
uv run --group test pytest -vvv --disable-socket --allow-unix-socket tests/unit_tests/test_permissions.py
uv run --group test pytest -vvv --disable-socket --allow-unix-socket tests/unit_tests/test_end_to_end.py
```

`make test` runs unit tests through `uv` with socket access disabled except Unix sockets. For a delegation change, also target `test_subagents.py` or `test_async_subagents.py`. Finish with the broader unit suite after the local owner test and graph-loop test pass. See the [testing guide](/openwiki/testing/testing-guide.md).

## Safe-change checklist

1. Choose an explicit model and backend before exposing tools that act outside graph state.
2. Treat `tools=` as additive; use a profile or replacement filesystem middleware to reduce capabilities.
3. Put control at the correct owner: backend for isolation, filesystem middleware for path policy, HITL for approval, and profiles for provider-specific behavior.
4. Test subagent isolation, inheritance, replacement, and approval independently of the parent loop.
5. Preserve `DeepAgentState` message reduction when extending state.
6. Assert the compiled graph's actual middleware and tool shape, then execute the security-sensitive or multi-step path that motivated the change.
