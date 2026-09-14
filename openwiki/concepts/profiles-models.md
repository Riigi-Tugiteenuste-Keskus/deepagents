---
type: model configuration concept
title: Models, Profiles, and Retries
description: Explains SDK provider and harness profiles, dcode model construction and runtime overrides, and the retry policy for transient model failures.
tags: [profiles, model-resolution, provider-profiles, harness-profiles, dcode, retries, middleware]
sources:
  - id: openwiki-source-7f6b98925b5f1ba065df3a04
    resource: repo://libs/code/deepagents_code/config.py
  - id: openwiki-source-55d5c39401ac52584ce1f973
    resource: repo://libs/code/deepagents_code/configurable_model.py
  - id: openwiki-source-4a7b6def251b42596a410ebc
    resource: repo://libs/code/deepagents_code/model_config.py
  - id: openwiki-source-c101168dc0286ff6c29ed37f
    resource: repo://libs/code/deepagents_code/model_retry.py
  - id: openwiki-source-50173942904153d619b9ae0d
    resource: repo://libs/deepagents/deepagents/_models.py
  - id: openwiki-source-0fc0e47059e4d07e23e50be2
    resource: repo://libs/deepagents/deepagents/graph.py
  - id: openwiki-source-b27554b5c0e5b26fae2efb38
    resource: repo://libs/deepagents/deepagents/profiles/__init__.py
  - id: openwiki-source-f94d6bc3bb6ebd1565c1732f
    resource: repo://libs/deepagents/deepagents/profiles/_builtin_profiles.py
  - id: openwiki-source-59612eea63cbfafbd628feda
    resource: repo://libs/deepagents/deepagents/profiles/harness/harness_profiles.py
  - id: openwiki-source-1098130d42873f13aba9f5c2
    resource: repo://libs/deepagents/deepagents/profiles/provider/provider_profiles.py
verified:
  - by: openwiki/0.4.2
    at: 2026-09-14T08:06:17.208Z
generated: { by: "openwiki/0.4.2", at: "2026-09-14T08:06:17.208Z" }
---

# Models, Profiles, and Retries

Model behavior is split across three deliberately separate concerns:

1. **Provider profiles** adapt the construction of an SDK model selected by a string specification.
2. **Harness profiles** adapt the Deep Agents runtime after a model is available: prompts, visible tools, middleware, and the default subagent.
3. **dcode** selects a concrete model for a session, applies operator configuration and per-call overrides, then owns retrying its model-node calls.

Thus a provider profile is not session-selection policy, and a harness profile is not a provider-client constructor hook. dcode uses SDK provider profiles while keeping its TOML, CLI, and runtime-context settings outside the SDK profile registries.

## Resolution and boundaries

```mermaid
flowchart TD
    Input["SDK model input"] --> Kind{"String or model instance"}
    Kind -->|"String"| Provider["Provider profile lookup and kwargs"]
    Provider --> Build["init_chat_model"]
    Kind -->|"Instance"| Model["Use model unchanged"]
    Build --> Model
    Model --> Harness["Harness profile lookup"]
    Harness --> Agent["Assemble agent prompt tools and middleware"]
    Dcode["dcode config CLI and context"] --> Create["create_model"]
    Create --> Provider
    Create --> RetryBudget["Stamp retry budget"]
    RetryBudget --> Request["Model request"]
    Context["Runtime context"] --> Override["ConfigurableModelMiddleware"]
    Override --> Create
    Override --> Request
```

Caption: provider profiles participate in string-model construction, harness profiles shape the assembled agent, and dcode can select or replace the request model.

## SDK provider profiles

`resolve_model` accepts `str | BaseChatModel`. A supplied model instance is returned unchanged. For a string, it calls `apply_provider_profile` and supplies the resulting kwargs to `init_chat_model`; constructor tuning therefore does not retrofit an already-built model.

A `ProviderProfile` can provide static `init_kwargs`, a `pre_init` hook, and an `init_kwargs_factory`. `apply_provider_profile` is the construction-facing operation: it finds the profile, runs `pre_init` unless `run_pre_init=False`, calls the factory, and returns a fresh mapping. Its precedence is:

```text
profile init_kwargs < factory output < caller kwargs
```

Caller configuration remains authoritative. No matching profile yields a copy of the caller kwargs; an exception from a hook or factory stops profile application rather than proceeding with a partial result.

### Keys, lookup, and layering

Provider and harness registries use either a provider key or a single-colon `provider:model` key. Lookup checks an exact entry first and, for a valid qualified spec, combines it with the provider-level entry. The model-specific entry has higher priority. Empty keys, multiple colons, and empty qualified halves are rejected as lookup misses before registry access.

Provider registration is additive. Static kwargs merge by key, base `pre_init` runs before the overriding hook, and both factories run at resolution time with later values winning. Register an explicit conflicting value to replace a built-in default; merely adding a registration does not discard existing fields.

Profiles load lazily on first registration or lookup, not on importing `deepagents.profiles`. Built-ins load before entry-point plugins in `deepagents.provider_profiles` and `deepagents.harness_profiles`. Bootstrap serializes concurrent first access, permits re-entry by its own registration thread, rolls registry state back if a built-in fails, and isolates third-party discovery, import, type, and registration failures. Plugin enumeration order is not an override contract.

## Harness profiles: agent adaptation

`create_deep_agent` resolves the model, finds a harness profile, and uses it while assembling the main stack and declarative synchronous subagent stacks. A profile can set `base_system_prompt` and `system_prompt_suffix`, rewrite tool descriptions, exclude tools or middleware, install runtime `extra_middleware`, and adjust the automatic general-purpose subagent. Prompt assembly orders caller text, profile base text, then profile suffix.

For a pre-built model, harness resolution derives a canonical `provider:identifier` when metadata is available. It intentionally does not use a bare identifier as a registry key, preventing a custom model whose identifier happens to equal a provider name from inheriting that provider profile accidentally.

`HarnessProfileConfig` is the serializable subset for YAML or JSON. It converts to a runtime `HarnessProfile` at registration. Runtime-only `extra_middleware` cannot be exported to this format: conversion in that direction fails rather than silently dropping behavior.

### Tool and middleware constraints

`excluded_middleware` filters the assembled stacks by exact class or middleware `.name`. It can affect caller middleware as well as defaults, but protected filesystem and subagent scaffolding cannot be excluded, and entries that do not match a stack fail validation. To omit the `task` tool, disable the automatic general-purpose subagent and supply no synchronous subagents; excluding the subagent middleware is not supported.

`excluded_tools` is applied through `_ToolExclusionMiddleware` after custom and tool-injecting middleware. It consequently removes user-supplied and middleware-added tools and cannot be reversed by a custom `wrap_model_call`. This shapes the model-visible tool set, not an authorization boundary.

## dcode construction and configuration precedence

`create_model` turns an explicit spec, a detected provider for a bare name, or a default into a `ModelResult`. Its allowlist check follows provider inference but precedes stored-credential bridging, profile hooks, and provider imports. A blocked model therefore cannot trigger those side effects.

For an admitted model, dcode checks credentials early for providers that do not use implicit authentication, loads configured constructor settings and stored credential wiring, then applies the SDK provider profile. CLI model params are final:

```text
SDK provider profile defaults < config.toml provider and model params plus credential wiring < --model-params
```

Within `params`, non-table values are provider defaults and a model-named table shallow-merges over them. The effective-request helper also inserts a resolved `base_url` before runtime overrides. dcode may instantiate a configured `class_path` directly; its OAuth-backed Codex integration deliberately bypasses generic `init_chat_model` to install its token provider. Profile overrides from TOML and `--profile-override` modify the resolved model object's capability `profile` metadata, rather than registering an SDK `HarnessProfile`.

Profile hook and factory failures are translated to `ModelConfigError` with guidance to install or update the provider package or pass explicit `--model-params`. This gives the CLI a configuration-error boundary instead of exposing arbitrary plugin exceptions.

## Runtime overrides and resume state

`ConfigurableModelMiddleware` is normally outermost, so every model call sees `runtime.context` before provider-specific middleware. A changed `model` causes `create_model` to construct the replacement; `model_params` shallow-merge into that request's `model_settings` without mutating the shared model. A policy rejection always propagates. Other construction failures retain the current model unless `strict_model_resolution` is enabled.

After a successful parent call, the middleware emits a private checkpoint `Command`. It records the actual resolved model spec and runtime-only `model_params` for resume. Cache endpoint identity and effective cache-related params are stored separately. This separation prevents configured defaults such as headers, temperature, or retry settings from becoming stale session overrides on resume. Failed calls do not create the update, and subagent middleware instances can disable parent-thread persistence.

## Retry policy and streaming lifecycle

`CodeModelRetryMiddleware` owns retries around model-node calls, not completed tools. Its startup budget resolves in this order: `--max-retries`, a provider retry setting, the global retry setting, then five; zero disables retries. `create_model` stamps the resolved budget on each model, allowing a runtime-switched model to supersede middleware's startup fallback. Where dcode knows a provider SDK retry kwarg, it forces that loop off after merging kwargs to avoid multiplying attempts; unknown controls remain active with a warning.

The retry classifier treats a direct `ModelError.is_retryable` verdict as authoritative. Otherwise it accepts selected statuses (408, 409, 429, and 5xx), known SDK transient exceptions, and narrowly selected transport failures. It walks exception-group members and cause/context links when there is no direct result. `GraphBubbleUp` is re-raised as graph control flow.

Each eligible failure waits for a valid `Retry-After` value capped at 60 seconds, or a jittered exponential delay starting at 0.2 seconds, doubling to a 10-second cap. Exhaustion and non-retryable failures are re-raised rather than converted into a model answer.

The middleware emits correlated `model_attempt` lifecycle events and retry events to the request stream writer. It tracks whether visible output began, so a retry event can identify output from a superseded attempt; retry event writer failures are logged without failing the model call.

## Extension and test guidance

- Use `register_provider_profile` for reusable constructor defaults or setup hooks. Use `register_harness_profile` for reusable agent adaptation. Both APIs are beta and registrations layer rather than replace.
- Use `config.toml`, CLI options, allowed-model policy, and retry settings for dcode operator policy. Use runtime context only for one request's model and settings.
- Focus tests at ownership boundaries: profile key validation and merge order; bootstrap/plugin failure isolation; allowlist-before-side-effects and constructor precedence; runtime fallback, strict mode, and checkpoint separation; retry classification, retry-after, graph interrupts, and stream-attempt events. Representative coverage lives in `libs/deepagents/tests/unit_tests/test_harness_profiles.py`, `libs/code/tests/unit_tests/test_configurable_model.py`, and `libs/code/tests/unit_tests/test_model_retry.py`.

## Related pages

- [Middleware stack](/openwiki/architecture/middleware-stack.md)
- [SDK construction and execution](/openwiki/architecture/sdk-construction-execution.md)
- [Configuration layering](/openwiki/concepts/config-layering.md)
- [Run a dcode session](/openwiki/workflows/run-dcode-session.md)
