---
type: architecture source map
title: Source Map and Change Routing
description: Route a Deep Agents behavior change to its owning package, public surface, implementation seam, focused tests, and release boundary. Use this responsibility map to find the correct change owner rather than as a directory inventory.
tags: [source-map, architecture, monorepo, deepagents, dcode, release]
verified:
  - by: openwiki/0.4.2
    at: 2026-09-14T08:06:17.208Z
sources:
  - id: openwiki-source-5e59f90a38f5bdf9ed76984b
    resource: repo://.release-please-manifest.json
  - id: openwiki-source-96d0addee4aedab20d360121
    resource: repo://action.yml
  - id: openwiki-source-10a1d084c1eedc02cd086462
    resource: repo://libs/acp/deepagents_acp/__main__.py
  - id: openwiki-source-ffc41789c892ca61e2829a4c
    resource: repo://libs/acp/deepagents_acp/server.py
  - id: openwiki-source-8134f31fb22085cb0e6b4054
    resource: repo://libs/acp/README.md
  - id: openwiki-source-68ae2141dbec1e0915410ac3
    resource: repo://libs/ARCHITECTURE.md
  - id: openwiki-source-6f5b1b7a043ee1d414708793
    resource: repo://libs/code/ARCHITECTURE.md
  - id: openwiki-source-3396dda6599f7426e19ed526
    resource: repo://libs/code/deepagents_code/__init__.py
  - id: openwiki-source-1728494bdd59604ce9b5f65b
    resource: repo://libs/code/deepagents_code/_server_config.py
  - id: openwiki-source-05106e66a949150d557266a2
    resource: repo://libs/code/deepagents_code/agent.py
  - id: openwiki-source-a9eb680bb6bdae179f52a3ac
    resource: repo://libs/code/deepagents_code/server_graph.py
  - id: openwiki-source-7ba50bd13eb62341a2061ef9
    resource: repo://libs/code/pyproject.toml
  - id: openwiki-source-fd64c1b88759a3b897a5452c
    resource: repo://libs/deepagents/deepagents/__init__.py
  - id: openwiki-source-0fc0e47059e4d07e23e50be2
    resource: repo://libs/deepagents/deepagents/graph.py
  - id: openwiki-source-b27554b5c0e5b26fae2efb38
    resource: repo://libs/deepagents/deepagents/profiles/__init__.py
  - id: openwiki-source-fb60ee46c55b974b8341651c
    resource: repo://libs/DEVELOPMENT.md
  - id: openwiki-source-b57141bb692e5ccd2249f996
    resource: repo://libs/evals/deepagents_evals/cli.py
  - id: openwiki-source-f2bb883b9cbec377de535c00
    resource: repo://libs/evals/pyproject.toml
  - id: openwiki-source-667fd72e0b93552f91d3888d
    resource: repo://libs/partners/AGENTS.md
  - id: openwiki-source-1f066b147d667a7aac442f6f
    resource: repo://libs/talon/deepagents_talon/__init__.py
  - id: openwiki-source-6a038e6e1a11f450bcafce54
    resource: repo://libs/talon/deepagents_talon/__main__.py
  - id: openwiki-source-686a5e2ba1fe4ce0f98b9bf2
    resource: repo://libs/talon/pyproject.toml
  - id: openwiki-source-fdd0c2c3830b8e9a88502a57
    resource: repo://libs/talon/README.md
generated: { by: "openwiki/0.4.2", at: "2026-09-14T08:06:17.208Z" }
---

# Source Map and Change Routing

Start from the user-visible contract—an SDK import, command, protocol operation, Action input, or released distribution—and trace to its assembly or lifecycle owner. This page complements the [architecture overview](/openwiki/architecture/overview.md), [SDK construction and execution guide](/openwiki/architecture/sdk-construction-execution.md), [code-agent map](/openwiki/architecture/code-agent.md), [development guide](/openwiki/operations/development.md), and [testing guide](/openwiki/testing/testing-guide.md).

## Ownership boundaries

`libs/` is a monorepo of independently versioned packages. Work inside the package that owns the public contract: its `Makefile` is the source of truth for commands, and local sibling dependencies are editable. Use `make help` to find supported targets and add the narrowest network-free test where practical. The release manifest separately tracks the SDK, ACP, dcode, Talon, and the listed partners; `evals` is a package but is not in that manifest.

```mermaid
flowchart TD
    SDK["deepagents SDK"] --> Chain["LangChain create_agent"]
    Chain --> Graph["LangGraph runtime"]
    Dcode["dcode client and server"] --> SDK
    ACP["ACP adapter"] --> SDK
    Talon["Talon host"] --> SDK
    Evals["Evaluation suite"] --> SDK
    Partners["Partner integrations"] --> SDK
    Action["GitHub Action"] --> Dcode
```

This shows dependency and responsibility direction: generic agent policy belongs in the SDK, while terminal presentation, ACP translation, host lifecycle, evaluation, vendor integration, and CI orchestration belong to their consumer.

## Change-routing table

| Intended behavior change | Owner and public surface | Follow this seam | Focused validation and release boundary |
| --- | --- | --- | --- |
| Build an agent; change defaults for tools, backends, prompts, subagents, or middleware | `libs/deepagents`; `deepagents` imports and `create_deep_agent()` | `deepagents/graph.py:create_deep_agent()` assembles the harness before calling LangChain. Put model construction in provider profiles and runtime shaping in harness profiles. | Begin with `tests/unit_tests/test_graph.py`; use the closest middleware, backend, permission, or profile test. SDK release boundary applies. |
| Change the SDK import contract | `libs/deepagents`; `deepagents/__init__.py` | Re-export only supported API, then trace the exported object to its implementation and call sites. | Test the observable import/API contract and preserve signatures and keyword compatibility. SDK release boundary applies. |
| Change dcode invocation or terminal behavior | `libs/code`; `dcode` and `deepagents-code` | Both scripts resolve `deepagents_code:cli_main` lazily. Keep presentation and input in the client, and model, tools, memory, and graph startup in the server. | Start in `tests/unit_tests/` with command, main, client, or UI coverage matching the changed contract. dcode release boundary applies. |
| Change dcode graph composition, server configuration, MCP startup, sandboxing, or offload | `libs/code`; server graph/config boundary | Follow `ServerConfig.to_env()`/`from_env()`, then `server_graph.py:make_graph()` and workspace runtime construction. A request execution context needs both a thread ID and a valid workspace binding. | Use `tests/unit_tests/test_server_config.py`, `test_server_graph.py`, and the closest MCP, sandbox, or offload test. Preserve runtime caching and startup-error behavior. |
| Change editor/protocol sessions, streamed updates, approval behavior, or ACP model/mode options | `libs/acp`; `AgentServerACP` | `deepagents_acp/server.py` translates ACP sessions/content to a compiled Deep Agent. Durable `session/load` is opt-in and checks the original working directory before replay. | Start with `tests/test_agent.py`; use command-allowlist, dangerous-pattern, model-switching, or module-entrypoint tests for those contracts. ACP release boundary applies. |
| Change local channels, cron, persistence, MCP management, or Talon CLI lifecycle | `libs/talon`; `deepagents-talon` and `deepagents_talon` | `__main__.py` selects commands, channels, runtime, persistence, and `TalonHost`; an absent model deliberately selects the echo runtime. | Start with `tests/test_main.py`, `test_host.py`, `test_runtime.py`, or `test_data_lifecycle.py`; use channel, cron, MCP, or history coverage for that edge. Talon release boundary applies. |
| Measure an end-to-end behavioral regression | `libs/evals`; `deepagents-evals` | The CLI owns trials, aggregation, charts, catalog/model-group checks, and discovery. Add deterministic coverage in the owning runtime package first; use evals when a real-model trajectory is the contract. | Run the relevant eval/report workflow. Do not assume an evals change is release-please managed. |
| Add or change a vendor integration | `libs/partners/<partner>` | Keep vendor and sandbox mechanics in the partner package and preserve its SDK contract. | Tests alone are insufficient: update release, CI/change detection, labels, secrets, and applicable Harbor wiring. Listed partners are independently release-managed. |
| Change GitHub automation around dcode | repository root `action.yml` | Treat Action inputs and outputs as the workflow contract; map each option to the dcode invocation and validate before execution. | Exercise the affected workflow scenario and account for installed dcode version/flag compatibility. |

## SDK: construction and extensions

The `deepagents` package root is the supported import boundary: it re-exports `create_deep_agent`, `DeepAgentState`, middleware classes, subagent types, and profile-registration helpers. `create_deep_agent()` resolves the model and profiles, backend, middleware, default and caller subagents, and prompt content, then delegates to LangChain's `create_agent()`.

The layers establish the routing rule: Deep Agents owns the opinionated harness; LangChain owns the generic agent loop; LangGraph owns runtime state, checkpoints, streaming, and interrupts. Provider profiles affect model construction, including initialization arguments and pre-initialization effects. Harness profiles shape an already-built agent: prompt assembly, tool visibility, middleware, and default subagent behavior. Profile registrations merge with an existing provider or `provider:model` registration, so check the merge interaction rather than assuming replacement.

## dcode: process boundary and workspace safety

`deepagents-code` is a prebuilt terminal coding agent with a terminal client and agent-server process connected by streaming. The lazy `deepagents_code:cli_main` entry point avoids importing terminal startup machinery for ordinary submodule imports. Use `agent.py` for dcode-specific composition and `server_graph.py` for server-owned behavior.

The server factory caches the agent, backend, and offload operation shared by interactive-graph and operation routes. This is lifecycle protection, not merely optimization: repeated construction repeats MCP discovery, can leak sandbox sessions, and adds duplicate process-exit handlers. MCP discovery runs asynchronously through a process-wide session manager tied to the server event loop; sandbox/runtime construction failure emits a machine-readable startup error for the parent process.

Workspace policy is also a security boundary. On each bound request, the server re-resolves policy and rejects a changed project policy or configuration fingerprint. When a different project is resolved, it drops launch-project MCP and sandbox setup rather than applying one checkout's trusted configuration to another.

## ACP: translation with conditional persistence

`AgentServerACP` is the protocol adapter, not a second SDK-policy layer. It adapts a compiled Deep Agent to ACP and translates session/content updates while streaming graph events and interrupts back to the client.

`session/load` is available only with `load_sessions=True` and a durable checkpointer that survives process restart. Loading restores the LangGraph thread, verifies persisted ACP metadata and the original working directory, restores applicable options, and replays the conversation. `python -m deepagents_acp` runs the test ACP server via `asyncio`; production code constructs an adapter around an agent and serves it with ACP's `run_agent` API.

## Talon: host lifecycle, not a security boundary

The `deepagents-talon` distribution installs `deepagents-talon`, targeting `deepagents_talon.__main__:main`. Its package root exposes host, configuration, cron, interface, and speech types and lazy-loads runtime classes. The CLI loads configuration, handles `import-fleet` and MCP management commands before host startup, initializes persistent cron storage, prepares the home/state lifecycle, selects requested channels, and runs the host.

For host startup, no configured model selects `EchoAgentRuntime`. With a model, Talon accepts a supplied checkpointer or creates SQLite checkpoint/history persistence wrapped in `ConversationSaver`, loads MCP tools, and builds `DeepAgentRuntime`. It installs the persistent scheduler only when channels exist; `--once` starts then stops the host, otherwise it runs until stopped.

Talon is experimental and alpha-status. It lacks production-grade complete approval policy, channel administrator controls, sandbox-backed isolation, and multi-tenant boundaries. Treat channel access as access to the operator's agent, credentials, MCP tools, and local resources—not as an isolation boundary.

## Evals, partners, and the Action

`deepagents-evals` owns single and repeated trials, aggregation, radar charts, catalog/model-group generation or checks, and discovery. It supports JSON and dry-run output and uses distinct exit codes for evaluation failures, configuration or drift errors, and unusable/missing reports.

Partner packages are independently versioned. Adding one needs package code and tests plus repository-level release configuration, CI/change detection, labels, secret gating, and—where relevant—Harbor sandbox and integration-test wiring.

The composite **Deep Agents Code** Action installs a selected or latest dcode version, optionally restores agent memory and installs repository skills, then runs headless dcode. It emits `response`, `exit_code`, and `cache_hit`. Input validation covers numeric, boolean, and JSON-object values; it rejects empty prompts and `stdin` with a skill, and an unknown memory scope falls back to a PR/ref cache key rather than repo-wide sharing.

## Safe change sequence

1. Identify the public contract, owner, and release boundary in the table.
2. Trace to the assembly or lifecycle seam; do not move a generic behavior into a consumer merely because it exposes the symptom.
3. Preserve the applicable invariant: SDK layer ownership, dcode workspace/runtime safety, ACP durable-session and working-directory checks, Talon's experimental-security posture, or Action input validation.
4. Add the smallest observable focused test in the owner package. Escalate to integration, eval, or workflow coverage only when the changed contract crosses that boundary.
5. Run the owning package's documented `make` target; use `make help` in that package for supported commands.
