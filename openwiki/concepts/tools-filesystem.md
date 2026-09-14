---
type: concept
title: Tools and Filesystem Access
description: How Deep Agents assembles model-visible tools, exposes backend filesystem and shell capabilities, offloads large results, and keeps visibility distinct from per-call authorization.
tags: [tools, filesystem, execution, middleware, backends, permissions, mcp]
verified:
  - by: openwiki/0.4.2
    at: 2026-09-14T08:06:17.208Z
sources:
  - id: openwiki-source-44654f7b6bdd46e6f9dd122c
    resource: repo://libs/code/deepagents_code/_constants.py
  - id: openwiki-source-05106e66a949150d557266a2
    resource: repo://libs/code/deepagents_code/agent.py
  - id: openwiki-source-a12868876b60484607797187
    resource: repo://libs/code/deepagents_code/file_ops.py
  - id: openwiki-source-f6d553e7afdf54acac36e7d3
    resource: repo://libs/code/deepagents_code/mcp_tools.py
  - id: openwiki-source-3300d75e0c132882e2e3b4ce
    resource: repo://libs/code/deepagents_code/tool_catalog.py
  - id: openwiki-source-757c2a7976ead67a5fbe1e5c
    resource: repo://libs/code/deepagents_code/tui/widgets/messages.py
  - id: openwiki-source-e7c7a0d6e6f2fa82362f1c56
    resource: repo://libs/deepagents/deepagents/_tools.py
  - id: openwiki-source-f84c83d6fab6028c94be90bc
    resource: repo://libs/deepagents/deepagents/backends/local_shell.py
  - id: openwiki-source-e3efb5f3e4a9e8517eb6d8f5
    resource: repo://libs/deepagents/deepagents/backends/protocol.py
  - id: openwiki-source-0fc0e47059e4d07e23e50be2
    resource: repo://libs/deepagents/deepagents/graph.py
  - id: openwiki-source-0fb4155c19dd248acd3ffe4f
    resource: repo://libs/deepagents/deepagents/middleware/_fs_interrupt.py
  - id: openwiki-source-9841bc6daf811e4615c54a88
    resource: repo://libs/deepagents/deepagents/middleware/_message_eviction.py
  - id: openwiki-source-8b1aaf77fc0430fd00711a73
    resource: repo://libs/deepagents/deepagents/middleware/_tool_exclusion.py
  - id: openwiki-source-fed4b84a38685f37e58018c5
    resource: repo://libs/deepagents/deepagents/middleware/filesystem.py
  - id: openwiki-source-739ca0771331dc9b5a7d7fbc
    resource: repo://libs/deepagents/tests/unit_tests/test_file_system_tools.py
generated: { by: "openwiki/0.4.2", at: "2026-09-14T08:06:17.208Z" }
---

# Tools and Filesystem Access

A tool's presence is not an authorization decision. Deep Agents separates **tool assembly and visibility** (what schemas are bound to the model), **backend capability** (what the resolved backend can do), and **authorization outcomes** (deny or human interruption for an individual call). Thus, a visible tool may still be rejected at its call boundary, denied by a filesystem rule, or paused for review.

```mermaid
flowchart TD
  Builtins["Middleware built-ins"] --> Candidates["Candidate tool registry"]
  Caller["Caller and dcode tools"] --> Candidates
  MCP["Loaded MCP tools"] --> Candidates
  Candidates --> Capability["Backend capability filter"]
  Capability --> Exclusion["Profile exclusions"]
  Exclusion --> Visible["Model-visible tools"]
  Visible --> Call["Model tool call"]
  Call --> Guard["Permission or approval"]
  Guard --> Backend["Backend operation"]
```

This flow shows that model visibility, backend capability, and authorization are separate control points.

## Tool assembly and visibility

`create_deep_agent` builds a middleware stack containing filesystem tools and, when configured, subagent delegation tools; caller-supplied `tools=` join that construction. The normal core ordering puts `FilesystemMiddleware` ahead of subagent, summarization, and patching middleware, while caller middleware is inserted before the profile and caching tail. In dcode, extension ownership is resolved before `create_deep_agent`: an extension replaces colliding supplied tools or middleware, contributes its own units, and installs runtime middleware. A configured tool name should therefore have one intended owner.

Profiles can rewrite descriptions and suppress names. Description overrides copy and rewrite dict tools and `BaseTool` instances without mutating caller-owned objects; ordinary callables are retained unchanged. When a profile has `excluded_tools`, graph assembly appends `_ToolExclusionMiddleware` after custom middleware. It removes excluded names from both synchronous and asynchronous model requests, then rejects a matching emitted call with `Error: <name> is not available.` The second check is needed because the executor still has registered tools and dispatches by emitted name. This is consistency between advertised and dispatchable tools, not an authorization boundary.

### dcode catalog and MCP tools

`dcode tools list` and the interactive `/tools` command inspect an agent compiled with an offline placeholder chat model, then read its bound tool node. This avoids credentials and model-network calls and makes displayed names and descriptions follow the real bound surface. The catalog passes the filesystem allowlist through. Since filesystem middleware does not instantiate an omitted tool, enumeration should already be limited; a defensive leak check logs an error and returns the unfiltered list if that invariant fails.

MCP is another tool source. dcode wraps each remote tool as an asynchronous `StructuredTool` backed by `MCPSessionManager`: the wrapper normalizes arguments, calls the original remote name through its server session, and records server and original-name provenance. Optional prefixing sanitizes server and tool names for provider constraints, caps names at 64 characters, and appends a deterministic SHA-256-derived suffix when a name changes or is too long. Discovery is bounded and concurrent, but returns server information in configuration order and the combined available tools sorted by name; unavailable servers contribute status, not tools.

## Filesystem middleware and backend contract

`FilesystemMiddleware` owns model-facing filesystem tools. It accepts an initialized `BackendProtocol` instance and otherwise creates ephemeral `StateBackend` storage; a backend factory is rejected. The backend owns storage and filesystem operations, while middleware validates tool inputs, applies its policy, formats `ToolMessage` output, adjusts request tool visibility, and manages context eviction. `CompositeBackend` routes file operations by longest matching path prefix, with unmatched paths served by its default backend.

The fixed filesystem vocabulary is `ls`, `read_file`, `write_file`, `edit_file`, `delete`, `glob`, `grep`, and `execute`.

| Tool | Role |
| --- | --- |
| `ls` | List directory entries. |
| `read_file` | Read a paginated file window. |
| `write_file` | Create or replace a file. |
| `edit_file` | Perform exact string replacements in an existing file. |
| `delete` | Recursively delete a file, directory, or backend key prefix when supported. |
| `glob` | Find matching regular files. |
| `grep` | Search literal text. |
| `execute` | Run a command only when the backend provides shell execution. |

Backends return structured results rather than preformatted text. `ReadResult` validates pagination metadata when constructed: window fields occur together, bounds are forward and within `total_lines`, and `next_offset` resumes immediately after the returned window. The middleware—not the backend—adds line-number formatting. `GrepResult` and `GlobResult` may contain valid partial matches with `truncated=True`; truncation is not a hard failure and does not prove no further matches exist.

### Allowlist and capability lifecycle

`FilesystemMiddleware(tools=...)` is a visibility allowlist, not an authorization policy. `None` and `"all"` enable all tool factories; an explicit list constructs only listed factories, so an omitted name never reaches the dispatchable node. An explicit list must contain `read_file`, or construction raises `ValueError`.

Before every synchronous or asynchronous model call, `_filter_unsupported_tools_and_apply_prompt` removes filesystem tools the resolved backend cannot serve. `execute` requires `SandboxBackendProtocol`; `delete` requires a backend implementation rather than the protocol default. The same pass reconciles `grep` and `execute` descriptions to the active set and, when execution is active, appends virtual-to-host route guidance. An allowlist cannot manufacture an absent backend capability. If `execute` reaches its implementation without capability, it returns an execution-not-available error.

`grep` performs literal substring search, not regex. `grep_max_count` defaults to 1000 total matches, may be overridden per call with `max_count`, and can be disabled with `None`. The asynchronous protocol wrapper applies a wait timeout and the requested total cap even when an older backend lacks a `max_count` parameter. Its description recommends `rg` through `execute` for genuine regex only when execution is active.

## Artifact reads and context limits

Filesystem middleware offloads oversized text tool results to `<artifacts_root>/large_tool_results/<sanitized-tool-call-id>` and replaces their text with a head-and-tail preview and a `read_file` instruction. For a non-composite backend, this prefix starts at `/`; `CompositeBackend.artifacts_root` selects a different root. If writing the offload fails, the original message is retained. Text is measured and stored while non-text message blocks are preserved in the replacement, so the model can recover the full text through paginated `read_file` without losing multimodal context.

The middleware excludes `ls`, `glob`, `grep`, `read_file`, `edit_file`, `write_file`, and `delete` from generic result eviction because those tools already truncate their own output or return compact confirmations. Some `BaseSandbox` implementations can instead capture execution output at its source, but only when `execute` and `read_file` resolve to the same sandbox filesystem; otherwise normal execution and generic eviction apply. Large human messages use a related lifecycle: the full message stays in state while the model request receives a tagged preview and filesystem reference.

## Shell execution and path routing

`LocalShellBackend` implements `SandboxBackendProtocol`, but its name is not a security guarantee. It calls `subprocess.run(..., shell=True)` directly on the host with the user's permissions. `virtual_mode` maps **filesystem-tool paths** beneath `root_dir`; it does not restrict shell commands. This backend is therefore not a sandbox or a filesystem-security boundary. Its source recommends dedicated trusted development environments and HITL rather than production, multi-tenant, or untrusted-input use.

Its default command timeout is 120 seconds and output cap is 100,000 bytes. Commands use `root_dir` as their working directory, combine stdout and stderr, record nonzero exits, and mark capped output as truncated. Middleware separately rejects a requested timeout over positive `max_execute_timeout`, which defaults to one hour. A command which ran receives `ToolMessage.status="success"` even with a nonzero exit; consumers must inspect `ToolMessage.artifact.exit_code` rather than `status` to detect command failure. Validation and unsupported-backend errors instead use error status and have no execution artifact.

In a `CompositeBackend`, `execute` runs on the default backend's shell. File-tool paths may be virtual routes, so the middleware supplies model guidance rather than rewriting commands. A local-shell default can map a routed `FilesystemBackend` prefix to a host path; routes on remote or sandbox defaults and store-backed routes have no such mapping and must be accessed through file tools.

## Permissions and HITL are separate from visibility

`FilesystemPermission` rules are enforced inside filesystem tool implementations, not by removing tool schemas. Rules use wcmatch operation-and-path matching and return the first matching `allow`, `deny`, or `interrupt` outcome. A deny yields an error; list and search tools also filter denied paths from their results.

Exact-path tools—`read_file`, `write_file`, and `edit_file`—test their one target. Bulk tools—`ls`, `glob`, `grep`, and `delete`—must interrupt when their search subtree could overlap an anchored protected prefix. A pathless bulk request such as `grep(path=None)` conservatively fires for any relevant interrupt rule. `glob` also checks patterns that can redirect the search outside the supplied path. Graph assembly translates interrupt-mode permission rules into per-call predicates for `HumanInTheLoopMiddleware`; it offers approve, edit, reject, and respond decisions. For exact paths, an earlier deny wins, so a denied call does not turn into an approval request.

Permission patterns must start with `/` and cannot contain `..` or `~`. Permissions with an execution-capable backend are rejected unless every rule path is scoped to routes: tool-level filesystem permissions do not govern arbitrary `execute` commands. This is deliberately a limitation, preventing path rules from being mistaken for shell isolation.

## dcode file-operation presentation

The dcode UI tracks `read_file`, `write_file`, `edit_file`, and `delete` calls to present operation metrics and diffs. For writes, edits, and deletes it attempts to capture the prior content and, after a successful write or edit, reads the resulting content back. If either image is unavailable, the display records a specific outcome rather than presenting a fabricated diff; an unreadable post-image takes precedence because the resulting file state is unverified. Changes only in line terminators are also identified as having no line-level diff.

dcode suppresses diff/content rendering for a filename-based set of common credential names, `.env` variants, and private-key or keystore suffixes. This is a best-effort display safeguard, not access control or content inspection: a secret in an unrecognized filename can still render. An unparsable filename is treated as sensitive to fail closed at that rendering gate.

## Focused tests and operational guidance

State-backend integration tests demonstrate that parallel `write_file` calls merge independent file updates, ordinary edits replace one or all matching occurrences, and invalid edit or traversal inputs become `ToolMessage` errors rather than crashing the graph. Parallel `edit_file` calls to the same file are deliberately `xfail`: reducers and backends can race, so callers should avoid parallel edits to a shared target until serialization or explicit rejection is implemented.

When troubleshooting, identify the layer first:

1. **Absent from model choices:** inspect the filesystem `tools=` list, installed middleware, profile exclusions, extension collisions, and MCP server status.
2. **`execute` or `delete` absent:** inspect backend capability; an allowlist cannot create an implementation.
3. **Visible but rejected or paused:** distinguish profile exclusion, backend error, filesystem denial, and HITL interruption; each has a different owner.
4. **Search seems incomplete:** inspect `truncated`, then narrow the path or pattern.
5. **An offloaded result is needed:** follow its file reference with paginated `read_file`.
6. **Shell cannot see a file-tool path:** inspect composite route guidance; use file tools for mounts without a host mapping.

## Related pages

- [Backends](backends.md) — backend implementations, routing, and sandbox capability.
- [Context management](context-management.md) — message eviction and context lifecycle.
- [Permissions & HITL](permissions-hitl.md) — approval policy and interrupts.
- [Security](../operations/security.md) — operational security guidance.
- [Build a Deep Agent](../workflows/build-a-deep-agent.md) — agent construction and customization.
