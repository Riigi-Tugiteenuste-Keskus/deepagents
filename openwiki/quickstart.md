---
type: maintainer-quickstart
title: Repository Quickstart
description: Route Deep Agents maintainer work to the independently released package that owns it, then to the focused architecture, workflow, operations, integration, and test guides. Start package-local development to avoid mixing environments or changing the wrong release boundary.
tags: [quickstart, monorepo, navigation, deepagents, dcode, maintenance]
verified:
  - by: openwiki/0.4.2
    at: 2026-09-14T08:06:17.208Z
sources:
  - id: openwiki-source-5e59f90a38f5bdf9ed76984b
    resource: repo://.release-please-manifest.json
  - id: openwiki-source-96d0addee4aedab20d360121
    resource: repo://action.yml
  - id: openwiki-source-bb78950c8b36b7b9f6746e96
    resource: repo://libs/acp/pyproject.toml
  - id: openwiki-source-68ae2141dbec1e0915410ac3
    resource: repo://libs/ARCHITECTURE.md
  - id: openwiki-source-006b62af9993da1b48c11de8
    resource: repo://libs/code/Makefile
  - id: openwiki-source-7ba50bd13eb62341a2061ef9
    resource: repo://libs/code/pyproject.toml
  - id: openwiki-source-0f308f1610986e2f3ed6d53c
    resource: repo://libs/deepagents/Makefile
  - id: openwiki-source-478a579b56d29c6928ec2320
    resource: repo://libs/deepagents/pyproject.toml
  - id: openwiki-source-fb60ee46c55b974b8341651c
    resource: repo://libs/DEVELOPMENT.md
  - id: openwiki-source-be7f6aa28551fac7310db803
    resource: repo://libs/evals/Makefile
  - id: openwiki-source-f2bb883b9cbec377de535c00
    resource: repo://libs/evals/pyproject.toml
  - id: openwiki-source-da577cbe81ec29338f1388b2
    resource: repo://libs/partners/daytona/pyproject.toml
  - id: openwiki-source-936554ac5f0a201f8696be25
    resource: repo://libs/partners/modal/pyproject.toml
  - id: openwiki-source-b38d20ec21c25c8c726dc1b6
    resource: repo://libs/partners/quickjs/pyproject.toml
  - id: openwiki-source-8d2c8381956c1c023bcdb565
    resource: repo://libs/partners/runloop/pyproject.toml
  - id: openwiki-source-03a39f44d8ccfde2fd47e57a
    resource: repo://libs/partners/vercel/pyproject.toml
  - id: openwiki-source-7da6afe7fe64c6589cf1fed0
    resource: repo://libs/README.md
  - id: openwiki-source-686a5e2ba1fe4ce0f98b9bf2
    resource: repo://libs/talon/pyproject.toml
  - id: openwiki-source-fdd0c2c3830b8e9a88502a57
    resource: repo://libs/talon/README.md
  - id: openwiki-source-23775c3de52f3ab95a13cb8b
    resource: repo://README.md
generated: { by: "openwiki/0.4.2", at: "2026-09-14T08:06:17.208Z" }
---

# Repository Quickstart

Start from the package that owns the behavior. Deep Agents is an opinionated harness: `create_deep_agent()` configures harness behavior and delegates agent construction to LangChain's `create_agent()` on the LangGraph runtime. This page routes work; use each package's README and Makefile for its detailed contract and commands.

## Choose an entry point

- **Try or change the terminal coding agent:** dcode is the prebuilt terminal coding agent in `libs/code`.

  ```bash
  curl -LsSf https://langch.in/dcode | bash
  dcode
  ```

  For interactive, headless, resume, approval, MCP, sandbox, or ACP work, see [Run a dcode Session](./workflows/run-dcode-session.md).
- **Build a custom agent:** install with `uv add deepagents` and construct it with `create_deep_agent(model=..., tools=..., system_prompt=...)`. Continue with [Build and Safely Change a Deep Agent](./workflows/build-a-deep-agent.md).
- **Change repository behavior:** find the owning boundary below, enter that package, and use its `Makefile`. For setup, locks, CI, and releases, start at [Development, CI, and Releases](./operations/development.md).

## Package boundaries and release state

`libs/` is a monorepo of independently versioned packages. There is no root `pyproject.toml`; each package owns its `pyproject.toml`, `Makefile`, and README. Work inside the package being changed. Local first-party dependencies are editable, so a sibling consumer can observe a dependency change without publishing it first.

| Boundary | Owner and current release | Responsibility | Read first |
| --- | --- | --- | --- |
| SDK | `libs/deepagents/` — `0.7.13` | Reusable `deepagents` SDK: `create_deep_agent`, middleware, backends, profiles, skills, memory, and subagents. | [Architecture Overview](./architecture/overview.md), [Build a Deep Agent](./workflows/build-a-deep-agent.md) |
| Coding product | `libs/code/` — `0.1.68` | `deepagents-code`, run via `dcode`: terminal UI, CLI/headless behavior, sessions, configuration, tools, and workspace runtime. | [Run a dcode Session](./workflows/run-dcode-session.md), [dcode Product Architecture](./architecture/code-agent.md) |
| Editor bridge | `libs/acp/` — `0.0.11` | `deepagents-acp`, the Agent Client Protocol editor integration; dcode also has ACP mode. | [ACP Editor Integration](./integrations/acp.md) |
| Long-running host | `libs/talon/` — `0.0.8` | Experimental `deepagents-talon`: local host lifecycle, channel adapters, cron schedules, and agent runtime. | [Talon Runtime Host](./integrations/talon.md) |
| Evaluation suite | `libs/evals/` — package version `0.0.1` | `deepagents-evals`: behavioral evaluation suite and Harbor integration. It is not listed in the release-please manifest. | [Run Evaluations](./workflows/run-evals.md), [Testing Guide](./testing/testing-guide.md) |
| Provider integrations | `libs/partners/` — Daytona `0.0.8`, Modal `0.0.6`, Runloop `0.0.7`, Vercel `0.0.2`, QuickJS `0.3.7` | Separately released provider and sandbox integration boundaries. | [Sandbox and Partner Integrations](./integrations/sandbox-partners.md) |
| Workflow adapter | repository-root `action.yml` | Composite GitHub Action that runs dcode in a workflow. | [GitHub Action Integration](./integrations/github-action.md) |

The manifests show consumer direction, not a runtime call graph: `deepagents-code` pins `deepagents==0.7.13`; ACP consumes `deepagents`; evals consumes Deep Agents, dcode, and Harbor; Talon consumes Deep Agents and dcode; and every listed partner consumes Deep Agents.

```mermaid
flowchart TD
    Code["deepagents-code and dcode"] --> SDK["deepagents SDK"]
    ACP["deepagents-acp"] --> SDK
    Evals["deepagents-evals"] --> SDK
    Evals --> Harbor["Harbor"]
    Evals --> Code
    Talon["deepagents-talon"] --> SDK
    Talon --> Code
    Partners["Partner packages"] --> SDK
    Action["GitHub Action"] --> Code
```

Declared package and adapter dependency direction; arrows point from a consumer to the capability it uses.

### Runtime ownership

- **LangGraph** owns runtime state, checkpoints, streaming, and interrupts.
- **LangChain `create_agent`** owns the agent abstraction: model, tools, middleware, and the model/tool loop.
- **Deep Agents** is the harness above `create_agent`, not a second runtime. `create_deep_agent()` assembles default middleware and can configure backends, subagents, skills, memory, and profiles before delegation.

For the system model use [Architecture Overview](./architecture/overview.md); for an implementation seam and nearest coverage use [Source Map and Change Routing](./architecture/source-map.md).

## Route the task

| Change or question | Primary guide | Useful follow-up |
| --- | --- | --- |
| SDK assembly, middleware ordering, backends, tools, permissions, profiles, skills, memory, or subagents | [Build a Deep Agent](./workflows/build-a-deep-agent.md) | [SDK Construction and Execution](./architecture/sdk-construction-execution.md), [Middleware Stack](./architecture/middleware-stack.md), [Testing Guide](./testing/testing-guide.md) |
| dcode CLI/TUI, workspace runtime, client/server behavior, sessions, persistence, streaming, or context offload | [Run a dcode Session](./workflows/run-dcode-session.md) | [dcode Product Architecture](./architecture/code-agent.md), [dcode Runtime Behavior](./architecture/runtime-behavior.md), [State, Sessions, and Workspace Persistence](./concepts/state-persistence.md) |
| Model selection, profile behavior, or retries | [Models, Profiles, and Retries](./concepts/profiles-models.md) | Follow the SDK or dcode owner from [Source Map](./architecture/source-map.md) |
| ACP protocol, editor session, or dcode ACP mode | [ACP Editor Integration](./integrations/acp.md) | [Testing Guide](./testing/testing-guide.md) |
| Talon channels, schedules, history, host lifecycle, or MCP | [Talon Runtime Host](./integrations/talon.md) | [Security Boundaries](./operations/security.md) |
| Evals, repeated trials, datasets, or Harbor benchmarks | [Run Evaluations](./workflows/run-evals.md) | [Testing Guide](./testing/testing-guide.md) and the package that owns the behavior |
| MCP discovery, credentials, loading, reload, or failures | [MCP Integration](./integrations/mcp.md) | [Security Boundaries](./operations/security.md) and dcode or Talon as applicable |
| Sandbox choice, remote execution, or a partner package | [Sandbox and Partner Integrations](./integrations/sandbox-partners.md) | [Source Map](./architecture/source-map.md), [Testing Guide](./testing/testing-guide.md) |
| GitHub Action prompt, credentials, workspace, memory, skills, sandbox, MCP, or output mode | [GitHub Action Integration](./integrations/github-action.md) | [Run a dcode Session](./workflows/run-dcode-session.md), [Security Boundaries](./operations/security.md) |
| Dependencies, locks, release metadata, CI, or package validation | [Development, CI, and Releases](./operations/development.md) | [Testing Guide](./testing/testing-guide.md) |

The root Action requires `prompt`; its optional inputs include model/provider credentials, working directory, cache-backed memory, skills, sandbox, MCP, and headless output controls. Treat an input as a workflow contract and trace it to dcode before changing it.

## Use the package-local loop

Use `uv` for interpreters, environments, and dependencies—do not use `pip`, Poetry, or Conda. `uv` provisions a suitable interpreter; do not impose a repository-wide Python pin. The package `Makefile` is the command authority.

```bash
cd libs/deepagents
uv sync --all-groups
make help
make test
make lint
```

Select Python for the package being run: Deep Agents is `>=3.11,<4.0`; dcode is `>=3.12,<4.0`; ACP is `>=3.11`; evals is `>=3.12,<3.14`; and Talon is `>=3.12`. The five partner packages are `>=3.11,<4.0`. In particular, evals excludes Python 3.14.

Use `make help` before assuming a target exists. The SDK and dcode `make test` targets run unit tests with network sockets disabled; their integration targets are separate. Evals also disables sockets for unit tests. `make evals MODEL=<id>` requires `MODEL` and runs real-model tests in `tests/evals`, so use it as a complement to deterministic coverage.

For a focused change, identify the public boundary and state owner, edit the narrowest owning package, then update the nearest observable test. Use the [Testing Guide](./testing/testing-guide.md) to select the appropriate unit, integration, or evaluation coverage.

## Talon caution

Talon is an experimental local host, not a production security boundary. It does not provide complete HITL policy, channel administrator controls, sandbox-backed execution isolation, or multi-tenant boundaries. Treat channel access as direct access to the operator's agent, model credentials, MCP tools, and local host resources. Read [Talon Runtime Host](./integrations/talon.md) and [Security Boundaries](./operations/security.md) before operating or extending it.

For broader navigation, use [Architecture](./architecture/overview.md), [Workflows](./workflows/index.md), [Integrations](./integrations/index.md), [Operations](./operations/development.md), and [Testing](./testing/testing-guide.md).
