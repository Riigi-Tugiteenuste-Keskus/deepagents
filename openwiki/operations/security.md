---
type: security operations guide
title: Security Boundaries and Operational Cautions
description: Source-backed operating guidance for Deep Agents tool authority, dcode local services and MCP credentials, GitHub Action data handling, and Talon channel, configuration, and observability limits.
tags: [security, operations, trust-boundaries, filesystem, mcp, github-actions, talon, observability]
verified:
  - by: openwiki/0.4.2
    at: 2026-09-14T08:06:17.208Z
sources:
  - id: openwiki-source-f7f572080b2b693f31e0aca3
    resource: repo://ACTION.md
  - id: openwiki-source-96d0addee4aedab20d360121
    resource: repo://action.yml
  - id: openwiki-source-074ce96a8baea27a6c43328b
    resource: repo://libs/code/deepagents_code/client/launch/server.py
  - id: openwiki-source-a97cce048cd7efd394ae7dca
    resource: repo://libs/code/deepagents_code/mcp_auth.py
  - id: openwiki-source-216ca680d81dc35eb4d3e76e
    resource: repo://libs/code/deepagents_code/mcp_config.py
  - id: openwiki-source-030d8bd153a9c3ea2a99cb7d
    resource: repo://libs/code/deepagents_code/workspace.py
  - id: openwiki-source-1d73b3e2b56b5f0d27273379
    resource: repo://libs/code/README.md
  - id: openwiki-source-fed4b84a38685f37e58018c5
    resource: repo://libs/deepagents/deepagents/middleware/filesystem.py
  - id: openwiki-source-31e40ff79779f51cafd03f01
    resource: repo://libs/talon/deepagents_talon/mcp_auth.py
  - id: openwiki-source-111101dcd1462ff54277b1fc
    resource: repo://libs/talon/deepagents_talon/mcp_config.py
  - id: openwiki-source-5c7840a55ecf6660d9f718f2
    resource: repo://libs/talon/deepagents_talon/observability.py
  - id: openwiki-source-665a21e2fbd09a89d3f13ac0
    resource: repo://libs/talon/deepagents_talon/runtime.py
  - id: openwiki-source-fdd0c2c3830b8e9a88502a57
    resource: repo://libs/talon/README.md
  - id: openwiki-source-23775c3de52f3ab95a13cb8b
    resource: repo://README.md
generated: { by: "openwiki/0.4.2", at: "2026-09-14T08:06:17.208Z" }
---

# Security Boundaries and Operational Cautions

## Start with the authority model

Deep Agents follows a **trust the LLM** model: an agent can do whatever its exposed tools allow. Enforce limits at the tool and execution-sandbox layer rather than expecting the model to self-police. This makes model input, tool arguments, and tool results—including content obtained from MCP servers or the web—operationally untrusted inputs.

A tool policy is not automatically a host-security boundary. The deployment owner must decide which tools to expose, select an execution backend with the desired OS/container/VM isolation, and protect the credentials, state, and logs reachable by that process. See also [permissions and HITL](../concepts/permissions-hitl.md), [tools and filesystem](../concepts/tools-filesystem.md), [MCP](../integrations/mcp.md), [the GitHub Action](../integrations/github-action.md), and [Talon](../integrations/talon.md).

```mermaid
flowchart TD
    Prompt["Untrusted prompt or tool result"] --> Model["Model chooses a tool call"]
    Model --> Policy["Exposed tools and approval policy"]
    Policy -->|"approved or not gated"| Dispatch["Tool dispatch"]
    Policy -->|"denied"| Halt["No dispatched action"]
    Dispatch --> Backend["Filesystem or execution backend"]
    Backend --> Host["Host resources"]
    Backend --> Sandbox["Selected sandbox resources"]
    Dispatch --> Result["Tool result returns to model context"]
```

This is the authority path, not a claim that prompts, approvals, or tool results are safe. The backend and operating environment determine the containment available after dispatch.

## Filesystem policy and execution

`FilesystemPermission` accepts ordered absolute-path rules for filesystem operations. A matching `allow`, `deny`, or `interrupt` rule respectively permits the call, returns a permission error, or pauses it for `HumanInTheLoopMiddleware`; patterns containing `..` or `~` are rejected. The first matching rule wins.

FilesystemPermission rules control filesystem-tool reads and writes but are not a shell or host confidentiality boundary; execute-tool permissions are not implemented for execution-capable backends. In particular, do not treat an allow/deny list as protection against a command that the selected backend is allowed to execute. Put secrets beyond the process's reach or use actual OS/sandbox isolation when confidentiality is required.

## dcode: local process, workspace, and MCP material

### Local server and thread binding

By default, dcode trusts the directory in which it is run and reads project artifacts before approval. Run untrusted repositories only with an appropriately isolated execution environment.

The local dcode server uses an ephemeral loopback address and `LANGGRAPH_AUTH_TYPE=noop`. dcode's local server binds loopback with noop authentication, so loopback binding and host-process isolation—not server authentication—protect its HTTP interface. Treat other processes on a shared machine as relevant to that boundary.

For a server-hosted thread, workspace binding is a consistency mechanism rather than a substitute for filesystem access control: dcode workspace binding canonicalizes an existing absolute directory and persists a thread's workspace and policy fingerprint transactionally; a conflicting workspace or policy is refused, and runtime context must match the stored binding. This prevents a client from silently repointing an already-bound thread, but it does not prevent a party that controls the host filesystem or binding database from changing those resources.

### MCP interpolation and OAuth token storage

Use environment references rather than literal secret values in MCP configuration where possible. dcode resolves braced environment references in MCP command, URL, arguments, environment, and headers, rejecting malformed references and failing when a required environment value is unset. Expansion supplies values to the resulting MCP connection or command; it is not a secret-isolation control.

`FileTokenStorage` persists MCP OAuth data beneath the selected profile's `mcp-tokens` directory. Server names are constrained for safe filenames; writes serialize in-process mutations, create a `0600` temporary file, atomically replace the destination, and attempt owner-only directory and file modes. The stored JSON includes token data, so operator procedures should treat it as cleartext bearer/refresh credential material. Permission-hardening failures emit warnings; investigate and correct them rather than treating them as a reliable boundary.

The OAuth token model's default representation includes access and refresh tokens. Do not log the token object, interpolate it into errors, or pass an exception that wraps it to exception logging; the module warns that doing so can send tokens to stdout, log files, and error-reporting pipelines.

## GitHub Action: workflow and output boundaries

The root composite action runs dcode non-interactively. It passes provider API-key inputs and `github_token` into the run environment; `github_token` defaults to `${{ github.token }}`. Grant the workflow only the repository permissions and token authority it needs, and pin `langchain-ai/deepagents` to a reviewed commit SHA rather than `main` for production workflows.

The `response` output is captured agent stdout and stderr. It is raw, unfiltered agent output, so do not blindly echo it to logs, job summaries, pull requests, shell commands, or downstream services. The action uses a random heredoc delimiter when writing `$GITHUB_OUTPUT`, specifically to keep output content from forging additional output entries; this protects that output-file framing, not the confidentiality or trustworthiness of the response.

Persistent memory is enabled by default. The cache includes the per-agent home, session database files, and workspace `.deepagents/AGENTS.md`; its default `memory_scope` is `repo`. Select `pr` or `branch`, disable memory, or use separate `agent_name` values when the workflow's intended sharing boundary is narrower. Cache scope is an operational sharing choice, not a confidentiality guarantee.

## Talon: channel authority and mediated MCP edits

Talon is an experimental alpha runtime that explicitly lacks production-grade complete HITL, channel administrator controls, sandbox execution isolation, and multi-tenant boundaries; channel access is operator-level authority. Its default backend is `LocalShellBackend` with `virtual_mode=False`. Talon constructs a child environment with a fixed safe `PATH`, excludes inherited environment by default, and filters known secret, tracing, and environment-hijack keys. This is an exposure-reduction mitigation, **not** execution isolation: the local shell still has the authority of its OS process.

### WhatsApp exposure

Talon's WhatsApp channel defaults to 'self' exposure for the paired account; 'allowlist' can restrict triggering chats or mentions, while 'open' permits arbitrary senders only after the explicit DEEPAGENTS_TALON_WHATSAPP_OPEN_ACK acknowledgement and gives them the operator's model, channel, MCP, and local-host authority. Prefer `self` or a deliberately small allowlist, and do not treat the loopback-only Python-to-Node bridge as a reason to expose the agent to untrusted senders.

### MCP secret placement and redaction limitations

`MCPConfigStore` offers the mediated `get_mcp_configuration` and `update_mcp_server` tools on POSIX. Reads return a redacted view while retaining exact `${ENV_VAR}` references; updates use a process-keyed HMAC revision, lock and atomically rewrite the selected regular non-symlink file, and schedule reload only after a successful write. A stale revision returns a conflict. The mediated update path normally requires approval, and an auto-approved edit that reuses `<redacted>` values may change only tool-filter fields rather than redirecting a retained secret.

Talon explicitly classifies MCP configuration redaction and placement warnings as non-confidentiality controls because its default local shell can access readable absolute paths outside the mediated configuration tools. Moving configuration outside the workspace only removes the relative-path route; it does **not** prevent a same-process shell from reading an accessible absolute path. This is why placement warnings are mitigations, not isolation guarantees. Keep literal credentials out of the configuration and place their values in a location that the agent process cannot read if secrecy is required; `${ENV_VAR}` references are intentionally not expanded by the configuration-view tool.

Talon stores MCP OAuth credentials as cleartext tokens with owner-only file-system hardening and atomic writes, while warning that this hardening does not protect them from the default shell backend. Do not represent mode bits, redaction, approval, revision checks, or an MCP config path outside the workspace as a secrecy boundary against that shell.

## Observability and retained data

Talon can enable LangSmith tracing only when both `LANGSMITH_TRACING` is truthy and `LANGSMITH_API_KEY` is present. For each enabled agent run it supplies assistant ID, conversation ID, and request metadata to the tracing context. Enabling this is an external-data-disclosure decision: review the metadata and the external service's handling before use.

`DEEPAGENTS_TALON_AGENT_ACTIVITY_LOGGING=true` enables local INFO activity events. Tool input and output previews are bounded to 1,000 characters and redact values under recognized secret-like keys and selected string patterns. This is a log-exposure mitigation, **not** a guarantee that sensitive application data is absent; restrict local log access accordingly.

Talon conversation archives retain text, tool-call arguments, and message revisions without automatic expiry. Resetting a chat does not remove cron jobs, memory files, downloaded media, traces, or backups. Define retention, access, backup, and deletion procedures before using Talon with sensitive data.

## Operator checklist

1. Begin with the execution boundary: minimize exposed tools and use an OS identity or sandbox suited to the repository and channel trust level.
2. On dcode, do not run untrusted projects on a host where loopback peers or the local profile and token files are outside the intended trust boundary.
3. Put MCP secrets in protected credential storage or an environment source unavailable to the agent process; inspect and remediate token-permission warnings.
4. In GitHub Actions, use least-privilege workflow permissions, a reviewed action SHA, narrow memory scope, and treat agent output as untrusted data.
5. For Talon, prefer `self` or a small allowlist. Treat every permitted channel participant as able to invoke operator-level capability unless independent deployment isolation proves otherwise.
6. Enable tracing and activity logs only after reviewing what they send or retain. Test rotation, revocation, cache cleanup, and deletion procedures as part of incident response.
