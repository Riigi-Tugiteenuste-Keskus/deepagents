---
type: configuration-model
title: dcode Configuration Layering
description: How dcode resolves ranked configuration sources, maintains coherent file-snapshot generations, protects managed policy and project dotenv trust boundaries, and constructs workspace-scoped server runtimes.
tags: [configuration, config-layering, resolver, precedence, reload, deepagents-code, dcode]
verified:
  - by: openwiki/0.4.2
    at: 2026-09-14T08:06:17.208Z
sources:
  - id: openwiki-source-6f5b1b7a043ee1d414708793
    resource: repo://libs/code/ARCHITECTURE.md
  - id: openwiki-source-1728494bdd59604ce9b5f65b
    resource: repo://libs/code/deepagents_code/_server_config.py
  - id: openwiki-source-b9ef532d79a0667acf40e58b
    resource: repo://libs/code/deepagents_code/client/launch/server_manager.py
  - id: openwiki-source-2fb89d2b59c886d0cb3ee3ea
    resource: repo://libs/code/deepagents_code/config_manifest.py
  - id: openwiki-source-7f6b98925b5f1ba065df3a04
    resource: repo://libs/code/deepagents_code/config.py
  - id: openwiki-source-5094ef2441b72710a0b2056c
    resource: repo://libs/code/deepagents_code/configuration/provider.py
  - id: openwiki-source-dfdee0a6f0ea427a4490f98a
    resource: repo://libs/code/deepagents_code/configuration/providers.py
  - id: openwiki-source-52d96f61bc4737f02a18cf79
    resource: repo://libs/code/deepagents_code/configuration/resolver.py
  - id: openwiki-source-2d5bc2a1a6685429db181b39
    resource: repo://libs/code/deepagents_code/configuration/service.py
  - id: openwiki-source-80ad1e0223472d67f28c7919
    resource: repo://libs/code/deepagents_code/configuration/writer.py
  - id: openwiki-source-2e03fee957625ca21a1c21af
    resource: repo://libs/code/deepagents_code/main.py
  - id: openwiki-source-4a7b6def251b42596a410ebc
    resource: repo://libs/code/deepagents_code/model_config.py
  - id: openwiki-source-a9eb680bb6bdae179f52a3ac
    resource: repo://libs/code/deepagents_code/server_graph.py
  - id: openwiki-source-030d8bd153a9c3ea2a99cb7d
    resource: repo://libs/code/deepagents_code/workspace.py
  - id: openwiki-source-2843d86bbaef4173c77ca3e1
    resource: repo://libs/code/tests/unit_tests/test_config.py
  - id: openwiki-source-4df2bda291da47157bed7cbb
    resource: repo://libs/code/tests/unit_tests/test_reload.py
  - id: openwiki-source-8e461a7175a926dda469db44
    resource: repo://libs/code/tests/unit_tests/test_server_config.py
  - id: openwiki-source-877b53371bf970f1b38a1809
    resource: repo://libs/code/tests/unit_tests/test_workspace.py
generated: { by: "openwiki/0.4.2", at: "2026-09-14T08:06:17.208Z" }
---

# dcode Configuration Layering

Deep Agents Code (`dcode`) resolves typed settings through ranked providers rather than treating every flag, environment variable, and file as equally trusted. The normal resolver serves one coherent file generation—even when it is stale—rather than mixing a partially applied edit into different reads. Managed policy is the trust root: an unusable replacement must not remove a restriction and allow a weaker source to win.

For model-specific settings, see [profiles and models](/openwiki/concepts/profiles-models.md). For the session lifecycle, see [run a dcode session](/openwiki/workflows/run-dcode-session.md); for persisted thread state, see [state persistence](/openwiki/concepts/state-persistence.md).

## Sources, scope, and precedence

The system combines user-owned preferences and credentials, invocation choices, runtime continuity state, administrator-managed policy, and workspace-specific inputs. The shared `config.toml` tier is user configuration; repository-local `.env`, MCP, extension, and sandbox inputs are handled at separate project/workspace trust boundaries, not as a generic project TOML tier. The generic resolver knows numeric ranks, provider health, and `Found`, `Unset`, or `Invalid` results. Providers own domain coercion and source labels.

For replacement settings, a lower rank wins:

```mermaid
flowchart TD
    Managed["Managed policy rank 200"] --> Cli["CLI arguments rank 300"]
    Cli --> Retained["Retained reload values rank 350 when installed"]
    Retained --> Environment["Environment rank 400"]
    Environment --> User["User config.toml rank 500"]
    User --> Default["Manifest defaults rank 1000"]
```

The standard replacement-precedence chain, including the conditional in-memory reload-retention tier.

Managed policy outranks CLI, retained runtime values, environment, and the writable user file. `resolver_from_snapshots()` requires keyword-only `managed=` and `user=` arguments: because the snapshots have the same type, positional arguments could otherwise place writable user data at the managed rank. Provider ranks must be unique. Options choose `replace`, `union`, or `deep_merge`; accumulation keeps valid contributions, which is important for deny-list restrictions and sibling TOML table leaves. For a replacement option, a found durable value masks lower non-durable values; this does not let a lower durable user setting mask a higher environment value.

The parsed command line becomes a `CliProvider` snapshot of the `argparse` namespace. It may be installed before file reads so help and command-group fast paths remain cheap. A different CLI provider is rejected: one process has one argv and hence one CLI tier. An ad-hoc resolver built from snapshots has no CLI tier unless its caller supplies the installed provider.

## Shared generations and reload

`get_config_resolver()` owns the normal process-wide resolver cache, keyed by the default user-config path and managed-policy path. On a cache miss it reads the user TOML snapshot and builds managed, CLI when installed, environment, user, and default providers. Reads made through that resolver therefore see one file generation. Configuration files are not watched: an external edit does not affect ordinary readers until the generation advances.

There are three intentionally different read models:

- **Shared generation.** Managed and user `TomlFileProvider` instances retain parsed snapshots. Use this for ordinary settings reads.
- **Direct snapshot.** A caller can parse a supplied file/table when it needs that exact candidate or precedence unavailable in the shared chain. This is a caller-level exception, not a setting-by-setting live-cache choice; supplying only one table can pair it with a separately read other tier.
- **Active environment.** `EnvProvider` reads `active_environment()` for every resolution and is non-durable. Outside construction this is live `os.environ`; `use_environment()` instead binds an immutable, context-local mapping for a construction scope.

A default-path in-app write refreshes the shared resolver, as does `/reload`; writing another path does not. The reload path obtains the managed candidate before taking the resolver lock, then replaces the managed provider with an already-refreshed provider. This avoids remote I/O while resolver readers are blocked and avoids a split state in which the user tier advances beyond managed policy.

```mermaid
flowchart TD
    Start["Reload or default config write"] --> Fetch["Fetch managed candidate before resolver lock"]
    Fetch --> Gate{"Candidate enforceable"}
    Gate -->|"no"| Block["Keep previous policy and block reload"]
    Gate -->|"yes"| Replace["Install managed replacement"]
    Replace --> UserCheck{"User TOML usable"}
    UserCheck -->|"yes"| Publish["Publish refreshed shared generation"]
    UserCheck -->|"no"| RetainUser["Retain prior user snapshot and report notice"]
```

The refresh path preserves a coherent managed and user generation while reporting rejected candidates.

`TomlFileProvider` retains its last usable snapshot when a reload candidate is missing, unreadable, or malformed, while recording the current on-disk failure for diagnostics. Consequently, a malformed user `config.toml` keeps earlier values effective and `/reload` reports `Kept previous config.toml:`. On a first failed read there is no usable snapshot to retain, so the setting falls through. Managed policy adds an enforceability gate: invalid enforced declarations, malformed known sections, and inconsistent managed model ceilings cannot replace served policy. A managed failure blocks runtime reload with a `Kept previous settings:` notice rather than dropping restrictions.

`_ReloadOverrideProvider` is narrower than a normal source. At rank 350 it retains only accepted reloadable resolver values that the refreshed resolver cannot reproduce; it is non-durable and atomically replaces its mapping. It is continuity state, not persisted configuration. A reload preview parses a fresh user candidate to show the edit under review, but deliberately does not refresh the process's managed-policy generation.

## Dotenv and repository trust boundaries

Dotenv is derived from an explicit baseline environment. Existing shell values win; the nearest enabled project `.env` and global profile `.env` fill only absent values. Each file interpolates against the baseline rather than a preceding dotenv layer, so a repository value cannot steer interpolation in the trusted global file. On Windows, dotenv keys are normalized consistently with case-insensitive environment lookup.

`resolve_read_project_dotenv()` controls whether the project `.env` loads. It resolves the toggle as managed policy, process environment, trusted global dotenv, user `config.toml`, then default. It parses locally because this occurs before project dotenv enters the environment and because the shared resolver cannot express the trusted-global-dotenv tier; dotenv bootstrap must not establish the process resolver generation as a side effect. If the global dotenv cannot be read, project dotenv is withheld unless trusted shell input explicitly enables it.

A repository-controlled project `.env` cannot inject user-level MCP allow/deny lists, the Auto classifier model or timeout, forked-subagent behavior, `LANGGRAPH_DEFAULT_RECURSION_LIMIT`, or `TERM_PROGRAM`. Shell exports and the user's global dotenv remain eligible. This prevents a cloned repository from weakening authorization for its own MCP servers or tool-call review. Environment helpers that use `resolve_env_var()` prefer `DEEPAGENTS_CODE_{NAME}` over `{NAME}`; an explicitly empty prefixed value suppresses the canonical variable. The `_env_vars.py` registry requires named constants for direct `DEEPAGENTS_CODE_*` reads, while dynamic credential overrides apply only at call sites using that helper.

## Server handoff and workspace resolution

The interactive client launches `langgraph dev` in another process, so it cannot share in-memory resolver state. `ServerConfig` is the typed process boundary: the launcher derives it from CLI settings, normalizes relative filesystem paths using the captured project context, and serializes fields as `DEEPAGENTS_CODE_SERVER_*`. A `None` is represented by clearing the variable, not an empty string. The server reconstructs the dataclass; malformed JSON and malformed filesystem-tool allowlists fail closed, and an explicit list must be non-empty and include `read_file`.

```mermaid
sequenceDiagram
    participant Client
    participant Server as langgraph dev server
    participant Store as Workspace binding store
    participant Graph as Server graph
    Client->>Server: ServerConfig via prefixed environment
    Client->>Store: Persist workspace claim and fingerprint
    Server->>Graph: Reconstruct ServerConfig
    Graph->>Store: Require thread workspace binding
    Store-->>Graph: Bound resource policy
    Graph->>Graph: Resolve workspace policy and validate drift
    Graph->>Graph: Snapshot dotenv and credentials
    Graph->>Graph: Build or reuse workspace runtime
```

The subprocess handoff, durable binding, and execution-time validation are distinct controls.

A workspace binding canonicalizes an untrusted `cwd`: it must be an existing absolute directory without traversal, and the resolved project root is included in a deterministic workspace identity. It persists the identity, resource key, policy fingerprint, and canonical JSON policy in SQLite by thread ID. Binding is atomic and idempotent for the same effective workspace; a different workspace or changed fingerprint conflicts. The durable payload contains non-secret workspace policy rather than model credentials or prompt material. Older binding rows are migrated only after preserving workspace identity and recorded session policy.

The policy is deliberately partitioned. The client may claim session/invocation controls such as tool enables, `auto_approve`, filesystem and shell allowlists, sandbox identity, and recursion limit; the server must resolve project-scoped `mcp_config_path`, `sandbox_setup`, extension paths, and project trust decisions for the actual workspace. It never accepts those project execution grants from the client. On each execution, `make_graph()` requires a thread ID and workspace context, verifies it against the persisted binding, resolves current project policy, and rejects project-policy drift or a server-config fingerprint change before selecting a runtime.

Workspace runtimes are keyed by the binding resource key in a 32-entry LRU cache. A configured sandbox is process-wide, so the first workspace claims it and a second workspace is refused. Before graph assembly, `_make_graphs()` performs dotenv discovery and `CredentialsSnapshot` creation in a worker thread, freezes the mapping, and enters `use_environment(workspace_env)`. Resolver reads and credential-dependent construction consequently use the workspace snapshot rather than mutable server `os.environ`; construction of another workspace does not contaminate it.

## Safe change checklist

1. Put source-specific coercion in a provider or manifest domain, not in the generic rank engine.
2. Choose rank and merge strategy deliberately. Preserve managed precedence and keyword-only managed/user snapshot construction.
3. Use `get_config_resolver()` for ordinary reads. If a direct snapshot is necessary, document its generation and whether it carries the installed CLI provider.
4. Preserve last-usable snapshot behavior and test failed managed refreshes so weaker settings cannot become effective.
5. Treat project `.env` and project execution configuration as untrusted until the appropriate user/server trust decision is applied.
6. When adding a server-facing setting, update the shared `ServerConfig` serialization contract, classify it as session-claimable or server-resolved project policy, and include resource-affecting data in drift validation.

Focused coverage includes `test_config.py` for immutable per-workspace dotenv snapshots, interpolation and denied project keys; `test_workspace.py` for atomic binding, substitutions, policy drift, no-secret persistence, and migration; `test_server_config.py` for policy-field partitioning; and reload/resolution tests for previews, retained TOML snapshots, and managed-policy failures.
