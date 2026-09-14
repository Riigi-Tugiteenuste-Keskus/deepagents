---
type: testing guide
title: Testing Guide
description: Guide maintainers to package-local deterministic tests, integration boundaries, performance benchmarks, and real-model evaluations. Select focused coverage that protects observable contracts and escalate only when the boundary requires it.
tags: [testing, pytest, ci, validation, benchmarks, evaluations]
verified:
  - by: openwiki/0.4.2
    at: 2026-09-14T08:06:17.208Z
sources:
  - id: openwiki-source-9a1c436646ef8c4f6dde787a
    resource: repo://.github/RELEASING.md
  - id: openwiki-source-4d9cccca7700db7220ec055e
    resource: repo://.github/workflows/_test.yml
  - id: openwiki-source-164e2da859b5277df81c7d94
    resource: repo://.github/workflows/ci.yml
  - id: openwiki-source-18f01ea5159b63661c1c8b1c
    resource: repo://libs/acp/Makefile
  - id: openwiki-source-bb78950c8b36b7b9f6746e96
    resource: repo://libs/acp/pyproject.toml
  - id: openwiki-source-8288b43b279d5cf7aaf1505d
    resource: repo://libs/acp/tests/test_agent.py
  - id: openwiki-source-006b62af9993da1b48c11de8
    resource: repo://libs/code/Makefile
  - id: openwiki-source-7ba50bd13eb62341a2061ef9
    resource: repo://libs/code/pyproject.toml
  - id: openwiki-source-5dc287d30945406e0821cb29
    resource: repo://libs/code/tests/integration_tests/test_acp_mode.py
  - id: openwiki-source-0f308f1610986e2f3ed6d53c
    resource: repo://libs/deepagents/Makefile
  - id: openwiki-source-478a579b56d29c6928ec2320
    resource: repo://libs/deepagents/pyproject.toml
  - id: openwiki-source-224407caf6cd8bd5d8fe7833
    resource: repo://libs/deepagents/tests/unit_tests/conftest.py
  - id: openwiki-source-fb60ee46c55b974b8341651c
    resource: repo://libs/DEVELOPMENT.md
  - id: openwiki-source-b57141bb692e5ccd2249f996
    resource: repo://libs/evals/deepagents_evals/cli.py
  - id: openwiki-source-dd120a1be03e34bad3c59b22
    resource: repo://libs/evals/deepagents_harbor/langgraph_project/langgraph_agent.py
  - id: openwiki-source-be7f6aa28551fac7310db803
    resource: repo://libs/evals/Makefile
  - id: openwiki-source-f2bb883b9cbec377de535c00
    resource: repo://libs/evals/pyproject.toml
  - id: openwiki-source-444185e93422c817e5e81a83
    resource: repo://libs/evals/tests/evals/conftest.py
  - id: openwiki-source-dd030d5b39e772817a7c25f1
    resource: repo://libs/evals/tests/evals/pytest_reporter.py
  - id: openwiki-source-ba53b2ab73965694b2510a58
    resource: repo://libs/talon/Makefile
  - id: openwiki-source-686a5e2ba1fe4ce0f98b9bf2
    resource: repo://libs/talon/pyproject.toml
  - id: openwiki-source-7aca178f00238f277438cf18
    resource: repo://libs/talon/tests/conftest.py
  - id: openwiki-source-d8eca7d18614ffc90856e204
    resource: repo://libs/talon/tests/integration_tests/test_core_flows.py
generated: { by: "openwiki/0.4.2", at: "2026-09-14T08:06:17.208Z" }
---

# Testing Guide

Work in the package that owns the changed behavior. Packages under `libs/` have separate environments, `pyproject.toml` files, and Makefile targets. Use the closest existing test to discover the local convention, run it first with `TEST_FILE`, and assert an externally observable result—not incidental calls or implementation order. See [development operations](../operations/development.md) for setup and the [source map](../architecture/source-map.md) for package ownership.

## Choose the boundary before choosing the command

| Changed surface | Deterministic starting point | Escalate when |
| --- | --- | --- |
| Deep Agents SDK | `libs/deepagents/tests/unit_tests/` | An optional dependency, provider, or network behavior is the contract; use `tests/integration_tests/`. |
| dcode CLI | `libs/code/tests/unit_tests/` | Process startup, subprocess I/O, ACP transport, a sandbox, or a provider is the behavior; use `tests/integration_tests/`. |
| ACP | Flat `libs/acp/tests/` | Interoperability with a real external peer—not protocol behavior with a client double—is required. |
| Talon host | `libs/talon/tests/` | The existing `integration_tests/` exercise local host orchestration with doubles; do not treat that name as permission to use a live channel service. |
| Eval harness | `libs/evals/tests/unit_tests/` | The question is model behavior or quality; run the traced real-model suite in `tests/evals/`. |

For SDK code, tests mirror source layout: `deepagents/middleware/foo.py` belongs at `tests/unit_tests/middleware/test_foo.py`. ACP and Talon have package-local layouts, so follow their neighboring tests instead of imposing the SDK convention.

```mermaid
flowchart TD
    Change["Change observable behavior"] --> Boundary{"What boundary establishes the contract"}
    Boundary -->|"In process"| Unit["Focused package test"]
    Unit --> Normal["Normal socket-blocked target"]
    Boundary -->|"Executable or provider"| Integration["Integration test"]
    Boundary -->|"Model quality"| EvalRun["Traced real-model eval"]
    Boundary -->|"Sandbox host"| Harbor["Harbor runtime run"]
    Integration --> Contract["Verify process or service contract"]
    EvalRun --> Report["Read experiment and aggregate report"]
    Harbor --> Sandbox["Selected sandbox environment"]
```

This decision flow separates deterministic correctness from executable or service contracts, stochastic model evaluation, and sandbox-host experiments.

## Package-local targets and focused selection

Run commands from the owning `libs/<package>` directory. `TEST_FILE` is a Makefile variable, so it can select one file or an appropriate subtree:

```bash
cd libs/deepagents
make test TEST_FILE=tests/unit_tests/middleware/test_foo.py
make integration_test

cd ../code
make test TEST_FILE=tests/unit_tests/test_agent.py
make integration_test

cd ../acp && make test TEST_FILE=tests/test_agent.py
cd ../talon && make test TEST_FILE=tests/test_data_lifecycle.py
cd ../evals && make test TEST_FILE=tests/unit_tests/
```

Deep Agents and dcode normally select `tests/unit_tests/`, run xdist, disable benchmarks, and block non-Unix sockets. Their integration targets select `tests/integration_tests/`, do not apply the socket block, and use a 30-second timeout. ACP instead has a flat `tests/` tree and runs it under a socket block with a 10-second timeout. Talon runs its WhatsApp bridge Node tests before its socket-blocked Python tree, also with a 10-second timeout.

The eval package’s normal `make test` is likewise socket-blocked, but it selects only `tests/unit_tests`. Thus a passing ordinary target means deterministic harness and library coverage; it says nothing about a live model. Socket blocking is a guard against accidental service calls, not a substitute for deterministic inputs: use controlled fakes, temporary files, and fixed clocks where the behavioral seam needs them.

### Async and warning invariants

All five package pytest configurations set `asyncio_mode = "auto"`. dcode additionally enables strict marker/configuration handling, a 30-second default timeout, and function-scoped async fixture loops. New tests should conform to these constraints rather than weaken them.

Every package begins pytest `filterwarnings` with `"error"`; subsequent entries are the reviewed allowlist. An unexpected warning fails a test, may fail collection when raised on import, or may abort pytest configuration. Fix an actionable warning first. When an unavoidable warning is truly test-specific, scope it with `@pytest.mark.filterwarnings`; do not casually broaden package configuration.

A pull request can temporarily apply the `bypass-warnings-check` label, which makes the reusable test workflow pass `-W default`. The workflow reads labels live and fails closed if lookup fails; push and merge-group runs always retain warnings-as-errors. Treat this as triage, not an acceptance criterion.

## Test seams: preserve the invariant being tested

A focused regression test should name the behavior that failed and control the state that could mask it.

- Deep Agents resets deprecation-warning deduplication and the cached video-dependency probe before every unit test, then initializes built-in profile registries once per session. These fixtures make warning and dependency-probe assertions independent of xdist scheduling and prior cache state. Add comparable reset or bootstrap behavior when introducing process-global caches, lazy registries, or patched dependency detection.
- ACP’s `FakeACPClient` records session updates and permission requests, letting tests assert protocol output and approval/rejection behavior without a live ACP client.
- Talon’s `RecordingChannel` records sent output and lifecycle calls and refuses injected input before a handler is registered. Its integration flows combine an in-memory channel with a scripted agent, making routing, startup ordering, and responses observable without a channel service.
- Use dcode’s integration tree when the executable boundary matters. Its ACP smoke test launches `deepagents --acp --no-mcp`, connects over stdin/stdout, initializes ACP, creates a session, and terminates the child in cleanup. A unit test of imported code cannot prove that contract.

This is the practical distinction between deterministic integration and networked testing: an integration test can span local components or a subprocess while still controlling dependencies. Introduce credentials and a real remote service only when that remote interaction is the behavior under regression.

## Benchmarks are not correctness tests

Deep Agents keeps benchmark tests in `tests/benchmarks/`; dcode selects benchmark-marked tests from `tests`. Normal tests disable benchmarks. Both packages provide the dedicated targets below:

```bash
make benchmark      # pytest benchmark marker
make bench          # benchmark marker under CodSpeed
make bench-memory   # memory_benchmark marker under CodSpeed
```

Keep measurements out of ordinary correctness coverage. From `libs/`, `make bench-all` runs `bench` for Deep Agents and dcode; QuickJS has its own benchmark targets but is not part of that fan-out.

## Real-model evaluations and Harbor

`libs/evals/tests/evals` is deliberately distinct from deterministic pytest coverage. Its collection requires tracing to be enabled and an explicit `--model`; the Makefile `evals` target requires `MODEL`. The `deepagents-evals` CLI wraps a single run, repeated trials, aggregation, radar charts, catalog/model-group maintenance, and discovery. `run` and `trials` can take their model from `--model` or `DEEPAGENTS_EVALS_MODEL`.

```bash
cd libs/evals
export LANGSMITH_TRACING=true
export LANGSMITH_API_KEY=...
export DEEPAGENTS_EVALS_MODEL=<model-id>

deepagents-evals list categories
deepagents-evals run
deepagents-evals trials --trials 3

# Makefile alternatives
make evals MODEL=<model-id>
make evals-trials MODEL=<model-id> TRIALS=3
```

Category and tier options validate requested values against the marks on collected tests; category exclusion wins if a category is both included and excluded. The reporter records overall and per-category outcomes, failure details, durations, experiment links, and efficiency data. For trials and aggregation, trust the generated summary rather than each pytest return code: the reporter can rewrite a session exit status after recording reports, while the CLI fails when `counts.failed.mean` is nonzero. See [running evals](../workflows/run-evals.md) for the operational workflow.

Harbor targets are sandbox runtime experiments, not ordinary package integration tests. `stage-harbor-local-deps` copies the checked-out Deep Agents, dcode, ACP, and QuickJS sources into local dependencies before launching a selected Docker, Modal, Daytona, Runloop, or LangSmith runtime. The Harbor LangGraph agent removes provider and LangSmith credentials during shell operations. Preserve that scrubbed environment boundary when modifying the agent-to-sandbox handoff.

## Cross-package and release validation

A package can consume the SDK through an editable local dependency. CI therefore fans an SDK change out to Deep Agents, dcode, ACP, Talon, evals, and partner-package jobs; dcode changes also select Talon. On pull requests, matching filters run; pushes to `main` run the package jobs unconditionally. The unit matrix exercises Deep Agents and ACP on Python 3.11–3.14, with an extra Deep Agents Windows 3.13 job; dcode and Talon on 3.12–3.14; and evals on 3.12–3.13.

For shared dependency or lockfile changes, run the repository-level checks:

```bash
make -C libs lock-check
make -C libs lint
```

If a dcode change depends on new SDK functionality, update the exact `deepagents==` pin in `libs/code/pyproject.toml` in the same pull request. That pin expresses dcode’s minimum required SDK version, so testing only the producer is insufficient.

## Change-validation checklist

1. Identify the observable behavior, failure mode, and boundary; inspect a neighboring focused test.
2. Run that narrow test with `TEST_FILE`, then the owning package’s normal target.
3. Keep ordinary coverage deterministic: isolate filesystem and environment state, reset global caches, and use recording doubles to assert output and lifecycle ordering.
4. Escalate precisely: integration tests for executable/provider contracts, real-model evals for quality, Harbor for sandbox-host behavior, and benchmarks for performance only.
5. For SDK, dcode, workflow, dependency, or release changes, test affected consumers and run the appropriate fan-out checks.
6. Resolve warnings before merge; never regard a warnings bypass as final validation.
