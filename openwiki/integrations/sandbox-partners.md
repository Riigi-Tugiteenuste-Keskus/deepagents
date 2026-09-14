---
type: integration-guide
title: Sandbox and Partner Integrations
description: How dcode selects and owns sandbox providers, how partner adapters implement the deepagents shell and filesystem boundary, and how QuickJS differs from remote execution.
tags: [sandbox, backends, integrations, deepagents, dcode, partners, quickjs]
verified:
  - by: openwiki/0.4.2
    at: 2026-09-14T08:06:17.208Z
sources:
  - id: openwiki-source-5e59f90a38f5bdf9ed76984b
    resource: repo://.release-please-manifest.json
  - id: openwiki-source-9f207ab48c42b84dcfd05f43
    resource: repo://libs/code/deepagents_code/integrations/sandbox_config.py
  - id: openwiki-source-bcf1f68e7989964d2fcec7aa
    resource: repo://libs/code/deepagents_code/integrations/sandbox_factory.py
  - id: openwiki-source-03e3942e51522a3aa485168d
    resource: repo://libs/code/deepagents_code/integrations/sandbox_provider.py
  - id: openwiki-source-668d65d09330d04370b47300
    resource: repo://libs/code/deepagents_code/integrations/sandbox_registry.py
  - id: openwiki-source-a9eb680bb6bdae179f52a3ac
    resource: repo://libs/code/deepagents_code/server_graph.py
  - id: openwiki-source-7ba50bd13eb62341a2061ef9
    resource: repo://libs/code/pyproject.toml
  - id: openwiki-source-ea49272aef6bfc33d634a15c
    resource: repo://libs/code/tests/integration_tests/test_sandbox_factory.py
  - id: openwiki-source-ba6aa10dca5a8aea05030887
    resource: repo://libs/code/tests/integration_tests/test_sandbox_operations.py
  - id: openwiki-source-f84c83d6fab6028c94be90bc
    resource: repo://libs/deepagents/deepagents/backends/local_shell.py
  - id: openwiki-source-e3efb5f3e4a9e8517eb6d8f5
    resource: repo://libs/deepagents/deepagents/backends/protocol.py
  - id: openwiki-source-d4463137befa776cd47750d4
    resource: repo://libs/deepagents/deepagents/backends/sandbox.py
  - id: openwiki-source-667fd72e0b93552f91d3888d
    resource: repo://libs/partners/AGENTS.md
  - id: openwiki-source-7c1cff57fb2b25a4a7848547
    resource: repo://libs/partners/daytona/langchain_daytona/sandbox.py
  - id: openwiki-source-a7a618389fa5cf95185c7070
    resource: repo://libs/partners/daytona/tests/integration_tests/test_integration.py
  - id: openwiki-source-5e387cb8bab7ca8537e7d97c
    resource: repo://libs/partners/modal/langchain_modal/sandbox.py
  - id: openwiki-source-47e7cf704d54342cf95c8125
    resource: repo://libs/partners/modal/tests/integration_tests/test_integration.py
  - id: openwiki-source-e93ea9e1f8eb3113683abb76
    resource: repo://libs/partners/quickjs/langchain_quickjs/middleware.py
  - id: openwiki-source-432765ddd062caf048e7f51e
    resource: repo://libs/partners/quickjs/README.md
  - id: openwiki-source-cbe167006ecbe803d01c6520
    resource: repo://libs/partners/runloop/langchain_runloop/provider.py
  - id: openwiki-source-c16a7598b4b3a3ef0cee3328
    resource: repo://libs/partners/runloop/tests/integration_tests/test_integration.py
  - id: openwiki-source-edb310aff3786a7a99593231
    resource: repo://libs/partners/vercel/langchain_vercel_sandbox/sandbox.py
  - id: openwiki-source-1176ea0659c06327fcdf25b1
    resource: repo://libs/partners/vercel/tests/integration_tests/test_integration.py
generated: { by: "openwiki/0.4.2", at: "2026-09-14T08:06:17.208Z" }
---

# Sandbox and Partner Integrations

A sandbox integration has two deliberately separate boundaries:

- A **backend adapter** exposes an execution environment through the deepagents filesystem-and-shell contract.
- A dcode **provider** owns lifecycle: create or attach an environment, establish readiness, and delete environments created for its context.

This is not a promise of isolation. `SandboxBackendProtocol` represents shell-execution capability and is intended for containers, VMs, and remote hosts, but `LocalShellBackend` also implements it and runs `subprocess.run(..., shell=True)` directly on the host. Select a provider based on its actual isolation, reachable files and networks, credentials, quotas, and retention policy—not merely on this protocol. See [Backends](../concepts/backends.md), [Filesystem tools](../concepts/tools-filesystem.md), and [Security](../operations/security.md).

## Execution contract: a small provider edge and shared filesystem semantics

`SandboxBackendProtocol` extends the generic `BackendProtocol` with a stable `id` and `execute()` / `aexecute()`. Commands return combined output, an exit code, and truncation status. `None` selects the backend default; callers should use non-negative integer timeouts portably, because adapters may interpret `0` as an unlimited wait.

`BaseSandbox` is the normal adapter base. A subclass supplies only `execute()`, `upload_files()`, `download_files()`, and `id`; the base derives agent-facing filesystem operations. Transfer implementations are expected to return one response per requested file and report per-file partial failures rather than abandon a batch.

```mermaid
sequenceDiagram
    participant Agent as Agent tools
    participant Base as BaseSandbox
    participant Adapter as Provider adapter
    participant Environment as Provider environment

    Agent->>Base: filesystem operation or execute
    Base->>Base: build command or transfer request
    Base->>Adapter: execute or transfer primitive
    Adapter->>Environment: provider SDK request
    Environment-->>Adapter: command or file result
    Adapter-->>Base: response object
    Base-->>Agent: structured result
```

*Agent filesystem calls are normalized by `BaseSandbox`, while the adapter owns the provider SDK boundary.*

`ls`, `read`, `grep`, and `glob` generate a shell command or server-side `python3` program, run it with `execute()`, and parse the response. `write` creates parents then uploads UTF-8 bytes. `edit` runs a server-side replacement for small payloads; for larger content, it uploads temporary old/new strings and performs the replacement in the environment, so the source file is not downloaded. The parent-creation preflight and later upload are separate calls, leaving an inherent TOCTOU window.

These convenience methods do **not** narrow shell authority. `delete()` quotes the path so it is one `rm -rf` argument, but quoting does not confine a path or prevent traversal: anything reachable by the environment shell is deletable. Recursive deletion can partially succeed before a nonzero exit is reported.

### Result bounds and failure meaning

- The remote glob program limits expansions to 1,000, matches to 10,000, and walking time to 5 seconds. A bound produces a truncation warning rather than an apparently exhaustive listing. Since that budget excludes startup and transport, `aglob` adds a 30-second outer timeout and `agrep` adds `(2 * DEFAULT_GREP_TIMEOUT) + 5`; both return a structured narrowing error on expiry.
- `execute_with_offload()` is disabled unless an adapter sets `enable_capture_offload=True`. When enabled, it stores oversized combined output in the environment, returns a head/tail preview, and caps captured bytes without killing the command so its exit code survives. When disabled, the command is unwrapped and the complete result is returned with `offloaded=False`.

## dcode selection, configuration, and lifecycle ownership

`SandboxProvider` standardizes synchronous `get_or_create()` and `delete()` with `asyncio.to_thread` wrappers. Its static `SandboxProviderMetadata` exposes working directory, install guidance, attach and snapshot capability, and an optional dependency-probe module without instantiating a credential-dependent provider.

`SandboxRegistry` merges curated built-ins, third-party providers registered under `deepagents_code.sandbox_providers`, and providers declared in `[sandboxes.providers]`. Collision precedence is **config > entry point > built-in**. A config-declared provider needs a `class_path` in `module.path:ClassName` form and can set its working directory, install package, capability flags, and `params` passed to `get_or_create()`. Importing that class executes user-selected Python, so this configuration is a trusted local-administration boundary.

The built-in metadata names `agentcore`, `daytona`, `langsmith`, `modal`, `runloop`, and `vercel`; dcode offers installable extras for AgentCore, Daytona, Modal, Runloop, and Vercel, while LangSmith sandbox support is a regular dependency. A configured default does not silently enable sandbox mode: it applies only after the user opts into sandbox execution. A malformed or unreadable user configuration degrades to no user sandbox settings while retaining managed policy and exposing a parse error to callers.

`create_sandbox()` validates snapshot support before lifecycle work and forbids combining a snapshot with an attached ID. It merges configured `params` first and call-time parameters second, so explicit invocation values win; it forwards a selected snapshot as `snapshot`. Once the backend is ready, an optional setup file expands `${VAR}` from the active workspace environment and runs through `bash -c`. A nonzero setup exit aborts startup.

```mermaid
flowchart TD
    Request["Provider request"] --> Validate["Resolve metadata and validate options"]
    Validate --> Provision["Create or attach backend"]
    Provision --> Setup{"Setup file supplied"}
    Setup -->|yes| ExecuteSetup["Expand workspace variables and run bash -c"]
    Setup -->|no| Use["Use backend"]
    ExecuteSetup --> Use
    Use --> Closing{"Context exits"}
    Closing -->|fresh backend| Delete["Delete by backend id"]
    Closing -->|attached backend| Retain["Leave backend running"]
```

*Provisioning validates before creation, setup runs after creation, and cleanup belongs only to fresh environments.*

Only a context that created an environment (no `sandbox_id`) deletes it; attachment leaves the environment running. Cleanup failure is reported but does not mask a body failure. The server holds its opened context for the process lifetime and its runtime factory cache ensures creation and cleanup registration happen once. Because that sandbox is process-wide, the first workspace reserves it and another workspace is refused rather than sharing the environment; use another server process for another sandboxed workspace.

### Provider lifecycle differences that matter

- **Daytona:** dcode cannot attach by ID. It creates and readiness-polls a sandbox; startup failure deletes the new sandbox. The adapter executes each command in a unique asynchronous session, polls until an exit code exists using `sync_polling_interval`, reads session logs, and removes the session in `finally`. Timeout returns exit code `124`; `0` waits indefinitely.
- **Modal:** dcode can create or attach and terminates a newly created sandbox on readiness failure. Its adapter runs `sandbox.exec("bash", "-c", command, timeout=...)`, combines stdout and stderr, uses binary sandbox file handles, and exposes the Modal `object_id`. `0` waits indefinitely. A workspace that provides exactly one of `MODAL_TOKEN_ID` and `MODAL_TOKEN_SECRET` fails closed instead of falling back to the server identity.
- **Runloop:** `RunloopProvider` attaches to an ID or creates a devbox. Fresh creation resolves blueprints in order `RUNLOOP_SANDBOX_BLUEPRINT_ID`, `snapshot`, `RUNLOOP_SANDBOX_BLUEPRINT_NAME`, then an empty devbox; named blueprints must be build-complete or are built from `blueprint_dockerfile` or the default Dockerfile. Missing attachment becomes `KeyError`, creation errors become contextual `RuntimeError`, and deletion shuts down the devbox.
- **Vercel:** dcode creates `python3.13` with a 30-minute lifetime or retrieves an ID, waits for `running`, and stops a newly created sandbox when readiness fails. Explicit workspace `VERCEL_TOKEN`, `VERCEL_PROJECT_ID`, and `VERCEL_TEAM_ID` values must be complete and must not mix workspace and inherited server fields. `VercelSandbox` wraps the SDK object, uses its `sandbox_id`, rejects a negative default timeout, and treats `0` as unlimited. It launches detached `bash -lc` commands, best-effort kills timed-out commands, preserves an exit code if post-completion log retrieval fails, and limits combined output to 100,000 bytes.

## Partner packages and release independence

`libs/partners/` packages are separately versioned distributions rather than implementation folders of `deepagents-code`: each owns its environment, `pyproject.toml`, `Makefile`, and tests. The release manifest includes independent versions for Daytona, Modal, Runloop, Vercel, and QuickJS, while `libs/code/pyproject.toml` keeps their local development sources editable and exposes sandbox packages as optional extras.

Adding a sandbox-backed partner is therefore a repository-level change: in addition to the adapter, maintain CI and label routing, release configuration and manifest entries, Harbor sandbox choices and credential checks, integration-test secret gating, release-note mapping, and the credential inventory. Consult `libs/partners/AGENTS.md` before adding one.

| Package | Extension boundary | Operational distinction |
| --- | --- | --- |
| `langchain-daytona` | `DaytonaSandbox` | Remote sandbox sessions and batch transfer APIs. |
| `langchain-modal` | `ModalSandbox` | Remote `bash -c` execution and file handles. |
| `langchain-runloop` | `RunloopSandbox`, `RunloopProvider` | Devbox adapter plus blueprint-aware lifecycle provider. |
| `langchain-vercel-sandbox` | `VercelSandbox` | Detached command lifecycle and Vercel file APIs. |
| `langchain-quickjs` | `CodeInterpreterMiddleware` | In-process JavaScript REPL and explicit capability bridges, not a remote shell backend. |

## QuickJS: capability isolation, not a provider sandbox

`langchain-quickjs` installs `CodeInterpreterMiddleware`, exposing a persistent JavaScript `eval` tool backed by embedded QuickJS. In default `mode="thread"`, state persists across calls and turns for a LangGraph `thread_id`; `turn` retains state only for a turn and `call` starts a fresh REPL per evaluation. Every thread gets its own worker/runtime/context, preventing globals from crossing conversations. Thread-mode snapshots may be HMAC-signed with `snapshot_signing_key`; unsigned or invalidly signed snapshots are discarded before restoration.

The guest has no ambient filesystem, network, `fetch`, `require`, `process`, or real-clock authority. Authority enters only through optional `tools.<name>` programmatic tool calls or the top-level `task(...)` subagent bridge, so this is capability isolation—not OS isolation. A bridged tool has the authority it is given.

The defaults are a 64 MiB runtime memory limit, 5-second VM execution timeout, 256 PTC calls per evaluation, and 4,000-character result and console blocks. The timeout excludes time waiting for Python host calls, so it is not a wall-clock bound; `max_ptc_calls=None` enables unbounded host-call loops and is unsuitable for untrusted prompts. PTC and `task(...)` bypass the normal `ToolNode` path, so `interrupt_on` and HITL approval are not applied per bridged invocation. Gate `eval`, add approval in subagents, or disable bridges where each operation must be approved.

## Verification locations and scope

The Daytona, Modal, Runloop, and Vercel partner integration suites extend `SandboxIntegrationTests` against real provider environments and clean them through class-scoped fixtures. Modal refuses a run without its token ID and secret, and Runloop refuses one without `RUNLOOP_API_KEY`. These suites verify adapter compatibility, not provider isolation.

dcode's provider integration tests exercise creation and byte transfer with reusable class-scoped real-provider sandboxes; they are skipped in the release pipeline and retain explicitly skipped unsupported error paths. The Daytona operations suite reuses one sandbox to exercise `BaseSandbox` write, read, edit, list, search, and glob behavior. Keep the unit tests in `libs/code/tests/unit_tests/test_sandbox_*.py` for registry precedence, configuration, lifecycle cleanup, readiness, and credential fail-closed behavior; reserve provider SDK semantics for the partner suites. See [Testing guide](../testing/testing-guide.md).
