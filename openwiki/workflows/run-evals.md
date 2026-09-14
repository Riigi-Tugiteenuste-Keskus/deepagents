---
type: evaluation workflow
title: Run Evaluations and Interpret Results
description: Run and interpret deterministic checks, real-model behavioral evaluations, repeated trials, Harbor sandbox benchmarks, and the unified cross-model battery for Deep Agents.
tags: [evaluations, testing, langsmith, harbor, benchmarking]
verified:
  - by: openwiki/0.4.2
    at: 2026-09-14T08:06:17.208Z
sources:
  - id: openwiki-source-0153e073a6645f3118ca08c4
    resource: repo://libs/evals/AGENTS.md
  - id: openwiki-source-c0799cb44ce695871e7f3bf6
    resource: repo://libs/evals/CONTRIBUTING.md
  - id: openwiki-source-3eec076d0f32988b5a894fca
    resource: repo://libs/evals/deepagents_clbench/README.md
  - id: openwiki-source-69332556d96250f0f7276dd2
    resource: repo://libs/evals/deepagents_evals/categories.json
  - id: openwiki-source-b57141bb692e5ccd2249f996
    resource: repo://libs/evals/deepagents_evals/cli.py
  - id: openwiki-source-5854948cfe9e7edf6943e1ea
    resource: repo://libs/evals/deepagents_harbor/__init__.py
  - id: openwiki-source-634cf5b2e797bfa8ac22f91a
    resource: repo://libs/evals/deepagents_harbor/failure.py
  - id: openwiki-source-dd120a1be03e34bad3c59b22
    resource: repo://libs/evals/deepagents_harbor/langgraph_project/langgraph_agent.py
  - id: openwiki-source-6bec48920118df08bae9c302
    resource: repo://libs/evals/deepagents_harbor/langsmith.py
  - id: openwiki-source-02279348940c05e8a156489b
    resource: repo://libs/evals/EVAL_CATALOG.md
  - id: openwiki-source-be7f6aa28551fac7310db803
    resource: repo://libs/evals/Makefile
  - id: openwiki-source-8c6d7f462707fd1efefae7bc
    resource: repo://libs/evals/MODEL_GROUPS.md
  - id: openwiki-source-f2bb883b9cbec377de535c00
    resource: repo://libs/evals/pyproject.toml
  - id: openwiki-source-8565b7f246ed6e34051d8dfe
    resource: repo://libs/evals/README.md
  - id: openwiki-source-f3c8f48b7dd96f2acf2b21a8
    resource: repo://libs/evals/scripts/run_trials.py
  - id: openwiki-source-444185e93422c817e5e81a83
    resource: repo://libs/evals/tests/evals/conftest.py
  - id: openwiki-source-4c40634a8db8c72db8e98001
    resource: repo://libs/evals/tests/evals/utils.py
  - id: openwiki-source-57ffc78483cbb0541044827d
    resource: repo://libs/evals/tests/unit_tests/test_eval_catalog.py
  - id: openwiki-source-7daa825b2b1033e42c95e741
    resource: repo://libs/evals/UNIFIED_EVALS.md
  - id: openwiki-source-9731136dc92d76802b2fc11a
    resource: repo://libs/evals/UNIFIED_SCORECARD.md
generated: { by: "openwiki/0.4.2", at: "2026-09-14T08:06:17.208Z" }
---

# Run Evaluations and Interpret Results

`libs/evals` provides end-to-end behavioral evaluations for the Deep Agents SDK. A pytest eval runs an agent against a real LLM, captures its trajectory—including tool calls, file mutations, and final response—and scores correctness and efficiency. This is a different boundary from deterministic tests, and it has different prerequisites, cost, data, and interpretation rules.

Related guidance: [architecture overview](../architecture/overview.md), [sandbox partners](../integrations/sandbox-partners.md), [development](../operations/development.md), and the [testing guide](../testing/testing-guide.md).

## Choose the evaluation boundary

| Question | Entry point | Scope and result |
| --- | --- | --- |
| Did deterministic harness, catalog, reporter, or adapter mechanics change correctly? | `make test` | Offline unit tests in `tests/unit_tests`; sockets are disabled except Unix sockets. No model call is intended. |
| Did a particular SDK behavior work with a real model? | `deepagents-evals run` or `make evals` | One traced rollout per selected pytest eval. Diagnostic behavioral signal, not a stable model comparison. |
| Is a model-sensitive outcome repeatable? | `deepagents-evals trials` | Repeated real-model rollouts plus distribution statistics. |
| Can the agent complete external sandbox tasks? | Harbor commands | Benchmark task execution and the task verifier's result. |
| How do models compare on a fixed external battery? | `unified_evals.yml` | Cross-model capability comparison under one shared configuration. |

From `libs/evals`, use deterministic checks before buying real-model runs:

```sh
uv sync --all-groups
make test TEST_FILE=tests/unit_tests/
# Focused catalog maintenance check:
make test TEST_FILE=tests/unit_tests/test_eval_catalog.py
```

`make evals` is not a replacement for `make test`: it launches `tests/evals` against a model and LangSmith.

## Behavioral evaluation lifecycle

A typical eval is a `@pytest.mark.langsmith` test that receives a `model` fixture, builds an agent with `create_deep_agent(...)`, then calls `run_agent(...)` with a `TrajectoryScorer`. The runner creates graph inputs from the prompt, optional seeded files, and optional extra state; supplies a thread ID; logs a compact input record and the raw result to LangSmith; converts the mapping result to an `AgentTrajectory`; and applies the scorer.

```mermaid
flowchart TD
    Case["Pytest eval case"] --> Build["Build Deep Agent graph"]
    Build --> Invoke["run_agent"]
    Invoke --> Graph["Invoke with prompt state and thread ID"]
    Graph --> Result["Messages and files result"]
    Result --> Trace["Log inputs and outputs to LangSmith"]
    Result --> Trajectory["Create AgentTrajectory"]
    Trajectory --> Score["Apply TrajectoryScorer"]
    Score --> Correct["success assertions affect test status"]
    Score --> Efficient["expect assertions are diagnostic"]
    Correct --> Report["Reporter metrics and failure report"]
    Efficient --> Report
```

Caption: a real-model eval derives a scored trajectory from a traced graph invocation; correctness determines test status while efficiency informs diagnosis.

### Scoring contract

`TrajectoryScorer` deliberately has two tiers:

- `.success(...)` checks correctness and hard-fails the test. Examples include final-answer text, file state, and LLM judging.
- `.expect(...)` expresses an expected trajectory shape, such as steps or tool calls. Deviations are recorded but never fail the test.

Keep hard gates limited to required outcomes. Soft trajectory expectations allow alternate valid agent strategies while still exposing cost or efficiency regressions.

## Run a real-model eval

The eval collector requires tracing to be enabled and requires `--model`. Configure a valid LangSmith key and the credentials needed by the selected provider before starting; calls, inputs/outputs, and feedback are external data surfaces, and model calls incur provider cost.

```sh
cd libs/evals
uv sync --all-groups
export LANGSMITH_TRACING=true
export LANGSMITH_API_KEY=...
export ANTHROPIC_API_KEY=...

# Discovery does not import the cost-bearing test modules.
deepagents-evals list categories
deepagents-evals list tiers
deepagents-evals list models --group set0
deepagents-evals list evals --category tool_use

# Start narrow.
deepagents-evals run --model anthropic:claude-opus-4-7 \
  --eval-category tool_use --eval-tier baseline --report evals_report.json
```

`deepagents-evals` is the primary operator interface, registered as a console script. Its subcommands are `run`, `trials`, `aggregate`, `radar`, `catalog`, `model-groups`, and `list`. `run` executes `uv run --group test pytest tests/evals` from `libs/evals` and forwards model, category, tier, provider-routing, reasoning, REPL, report, and additional pytest arguments.

`--model` takes precedence over `DEEPAGENTS_EVALS_MODEL`; the environment variable is a default. Category inclusion and exclusion are validated against collected test markers, and exclusion wins if a category appears in both. `--openrouter-provider` requires an `openrouter:` model and is strict unless `--openrouter-allow-fallbacks` is explicitly supplied. `--openai-reasoning-effort` requires an `openai:` model. Most CLI subcommands offer `--json` for automation and `--dry-run` to preview their invocation.

The Makefile remains the CI-compatible short form:

```sh
make evals MODEL=anthropic:claude-opus-4-7
make evals-trials MODEL=openai:gpt-5.5 TRIALS=3 \
  TRIAL_ARGS="--eval-category memory"
```

Both targets fail immediately when their required variables are absent. Use `deepagents-evals <subcommand> --help` for the full interactive interface.

## Catalog, categories, tiers, and model groups

`EVAL_CATALOG.md` is generated by `scripts/generate_eval_catalog.py` from AST-visible eval functions in `tests/evals/`; do not edit it by hand. The deterministic drift test runs the generator with `--check`.

```sh
make eval-catalog
deepagents-evals catalog --check
make test TEST_FILE=tests/unit_tests/test_eval_catalog.py
```

Categories and display labels live in `deepagents_evals/categories.json`. `radar_categories` intentionally leaves out `unit_test` and `langchain/middleware`; the recognized tiers are `baseline` and `hillclimb`. To add a category, declare it and its label, mark affected tests, update `EXPECTED_CATEGORY_MODULES` in `tests/unit_tests/test_category_tagging.py`, regenerate the catalog, and run the deterministic checks.

`deepagents-evals list` avoids importing test modules: it reads categories from JSON, uses fixed tiers, lazily loads eval-tagged models from `.github/scripts/evals/models.py`, and uses the catalog generator's AST walker for evals. That model registry is also the source for curated groups such as `set0`, `set1`, `set2`, `frontier`, `fast`, `open`, and `docs`, plus provider groups. `MODEL_GROUPS.md` is generated from it; use `deepagents-evals model-groups --check` to detect drift.

## Repeat trials and interpret reports

A single rollout is useful for debugging but is not sufficient evidence of a model-sensitive change. Hold model, provider routing, agent configuration, selected tests, and SDK revision fixed, then repeat:

```sh
deepagents-evals trials --model openai:gpt-5.5 --trials 3 \
  --eval-category memory --out-dir trial_runs/memory

# Merge reports from separately-run CI jobs.
deepagents-evals aggregate trial_runs/memory

# Retry each failed node ID once at most.
deepagents-evals trials --model openai:gpt-5.5 --trials 1 \
  --retry-failed trial_runs/memory/trials_summary.json
```

A local `run_trials` invocation is sequential because concurrent in-process LangSmith experiment creation and provider rate limits are unsafe. CI can run independent trials in separate jobs and merge their artifacts with aggregate-only mode.

Each trial writes `evals_report_trial_NNN.json`; the aggregate is `trials_summary.json`. It contains mean, median, sample standard deviation, minimum, and maximum for correctness, solve rate, step/tool-call ratios, duration, pass/fail/skip/total counts, and category scores. A metric's `n` is the number of usable numeric observations: null metrics do not contribute, and non-numeric values are excluded with a warning. Mixed model or SDK versions also warn—do not interpret such an aggregate as a clean regression comparison.

Read correctness as the fraction passing hard success assertions. Treat `step_ratio` and `tool_call_ratio` as diagnostic efficiency metrics rather than pass gates. Compare a candidate delta with trial spread: when the standard deviation is comparable to the delta, collect more trials or report uncertainty rather than a regression. Preserve report files, LangSmith experiment links, versions, and configuration with any conclusion.

`--retry-failed` reads `failures[].test_name` from per-trial reports under the supplied directory or summary directory and deduplicates node IDs. Importantly, the pytest reporter rewrites session exit status to zero even when eval cases fail; trial and aggregate automation must use `trials_summary.json` `counts.failed.mean`, not `pytest_returncode`, as the failure signal.

| Exit code | Meaning |
| --- | --- |
| `0` | Successful command or aggregate with no recorded eval failures. |
| `1` | Eval failures, including a nonzero aggregated failed mean; also a failed radar command. |
| `2` | Configuration, usage, registry-load, or generated-file drift error. |
| `3` | No usable reports, including no parseable prior reports for retry. |

## Harbor sandbox benchmarks

Harbor is a separate execution boundary: it runs the Deep Agent in benchmark-owned sandboxes and evaluates task results. `deepagents_harbor` owns the Deep Agents-side Harbor integration, including LangSmith dataset, experiment, and feedback plumbing and failure classification. Its `langgraph_project/langgraph.json` defines the packages installed in the sandbox and exports the `bare`, `dcode`, and `tau3` agent graphs.

Harbor runs have both model-provider cost and sandbox-provider cost. They may send credentials to the agent or verifier environment, execute task commands in an external sandbox, and publish traces/feedback to LangSmith. Use sandbox credentials and dataset access appropriate to the selected backend; do not treat these runs as offline tests.

```sh
cd libs/evals
make stage-harbor-local-deps
make run-hello-world MODEL=anthropic:claude-opus-4-8
make run-terminal-bench-docker MODEL=anthropic:claude-opus-4-8
```

`stage-harbor-local-deps` copies the checked-out Deep Agents, deepagents-code, ACP, and QuickJS packages into `.local_deps` for sandbox installation. The Makefile offers Terminal Bench targets for Docker, Modal, Daytona, Runloop, and LangSmith backends. Concurrency `-n` is sandbox trial concurrency, not task count.

The Harbor LangGraph agent removes provider and LangSmith credential variables while shell operations execute, then restores them. Keep this boundary intact so task commands cannot inherit secrets.

Do not read every Harbor failure as a model regression. `FailureCategory` separates `CAPABILITY` from `INFRA_OOM` (exit 137), `INFRA_TIMEOUT` (exit 124), and `INFRA_SANDBOX`; unclassifiable cases are `UNKNOWN`. Rerun or repair infrastructure failures before comparing behavior.

`deepagents_clbench` is a distinct integration: it is the version-controlled Deep Agents system payload for continual-learning-bench, but must be deployed to a clbench checkout because clbench scans its own `src/systems` tree.

## Unified cross-model battery and scorecards

The dispatchable `unified_evals.yml` workflow runs one or more `provider:model` specifications through a fixed external battery, applying identical tasks, harness, and scoring to make a cross-model comparison. Its axes are:

| Axis | Benchmark | Agent runtime |
| --- | --- | --- |
| Autonomous | `harbor-index/harbor-index` | `bare` or `dcode` |
| Conversation | `tau3-subset` | `tau3` |
| Context | `context-retrieval-evals` | `bare` or `dcode` |
| Research | `drbench-evals` | `bare` or `dcode` |

Conversation is bound to `tau3` because that runtime hosts the simulated user and multi-turn protocol. The remaining axes can use the neutral `create_deep_agent` graph (`bare`) or the dcode product agent. The default categories are autonomous, conversation, and research; context is opt-in. The workflow produces a leaderboard and emits a radar chart when at least three axes run.

Dispatch it with GitHub Actions. `models` is required; select categories, rollout count, concurrency, shards, sandbox environment, agent implementation, and an optional task filter deliberately. The workflow input is `agent_impls` (plural).

```bash
gh workflow run unified_evals.yml \
  -f models="anthropic:claude-opus-4-8,openai:gpt-5.2" \
  -f categories="autonomous,conversation,research" \
  -f agent_impls="bare" \
  -f rollouts="3"
```

The normal score is pass@K: the fraction of tasks passing at least once in K rollouts. `avg@K` is passing trials divided by expected trials, so missing rollouts count as failures. Graded research uses continuous reward and reports avg@K because pass@K is structurally zero. Scores are comparable only when task/profile selection, agent implementation, rollout count, provider routing, judge, and sandbox configuration are held fixed. In particular, changing a judge requires re-baselining rather than treating the change as a model delta.

`UNIFIED_SCORECARD.md` records published full and frozen lite-profile results by model and category. It is a result record, not a general claim that a model will reproduce those figures under different model versions, agent settings, judges, sandbox environments, or incomplete runs.

## Safe extension and evidence loop

1. Define the observable behavior and first add or run focused deterministic coverage for harness or adapter mechanics.
2. Add a narrow real-model eval with category and tier markers, hard correctness assertions, and diagnostic-only efficiency expectations.
3. Regenerate `EVAL_CATALOG.md`; if taxonomy changes, update categories and tagging coverage too.
4. Run the focused eval with tracing. Inspect the trajectory and reporter output; then run repeated trials before asserting a model-sensitive delta.
5. For Harbor or unified work, stage the intended dependencies, explicitly configure provider, verifier/judge, sandbox, and task dataset, and classify infrastructure failures first.
6. Retain the reports and configuration that establish scope. Broaden from focused behavior to category or unified comparisons only after the focused signal is healthy.
