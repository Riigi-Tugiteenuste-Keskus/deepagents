---
type: security and approval concept
title: Permissions and Human-in-the-Loop Controls
description: Explains Deep Agents filesystem permission enforcement and interrupt routing, dcode approval modes, and Talon's persisted tool-approval and channel authorization flows. It distinguishes selective approval from sandboxing and documents fail-closed behavior for scheduled and background work.
tags: [permissions, human-in-the-loop, security, filesystem, approvals, interrupts, talon, dcode]
verified:
  - by: openwiki/0.4.2
    at: 2026-09-14T08:06:17.208Z
sources:
  - id: openwiki-source-05106e66a949150d557266a2
    resource: repo://libs/code/deepagents_code/agent.py
  - id: openwiki-source-a9143c1c174362216a1cfa2c
    resource: repo://libs/code/deepagents_code/approval_mode.py
  - id: openwiki-source-64a0639fa3c785e1f9bedf80
    resource: repo://libs/code/deepagents_code/ask_user.py
  - id: openwiki-source-18abc7e59899514f067032b2
    resource: repo://libs/code/deepagents_code/auto_mode.py
  - id: openwiki-source-0fc0e47059e4d07e23e50be2
    resource: repo://libs/deepagents/deepagents/graph.py
  - id: openwiki-source-0fb4155c19dd248acd3ffe4f
    resource: repo://libs/deepagents/deepagents/middleware/_fs_interrupt.py
  - id: openwiki-source-fed4b84a38685f37e58018c5
    resource: repo://libs/deepagents/deepagents/middleware/filesystem.py
  - id: openwiki-source-bf922bb2704cfd50154e92e5
    resource: repo://libs/deepagents/README.md
  - id: openwiki-source-f1280171b9d75cd28add0ec3
    resource: repo://libs/deepagents/THREAT_MODEL.md
  - id: openwiki-source-8763dd662d69eb266f3bcaf0
    resource: repo://libs/talon/deepagents_talon/authorization.py
  - id: openwiki-source-6801a88de6305bc8cbdd259f
    resource: repo://libs/talon/deepagents_talon/host.py
  - id: openwiki-source-665a21e2fbd09a89d3f13ac0
    resource: repo://libs/talon/deepagents_talon/runtime.py
  - id: openwiki-source-267468fe937003d4716fe6c2
    resource: repo://libs/talon/deepagents_talon/tool_approvals.py
  - id: openwiki-source-a69daa62c9a3eb9a49f09bf9
    resource: repo://libs/talon/tests/test_host.py
generated: { by: "openwiki/0.4.2", at: "2026-09-14T08:06:17.208Z" }
---

# Permissions and Human-in-the-Loop Controls

Permissions, interrupts, and authorization answer different questions. A tool can remain visible to the model while its call is rejected at execution; an interrupt can ask a person to decide before a configured call proceeds; neither replaces containment provided by the backend or sandbox. See [backends](/openwiki/concepts/backends.md), [filesystem tools](/openwiki/concepts/tools-filesystem.md), [Talon](/openwiki/integrations/talon.md), and [security](/openwiki/operations/security.md).

## Security boundary

Deep Agents follows a **trust-the-LLM** model: the agent can do what its installed tools allow. Put security boundaries in tool implementations, the filesystem backend, process isolation, credentials, and network policy—not in instructions asking the model to self-police. HITL is opt-in selective routing around configured tools. `StateBackend` does not expose shell execution; `LocalShellBackend` is an explicit, more powerful opt-in.

| Question | Control | Enforcement location |
| --- | --- | --- |
| May the model propose a call? | Installed tool schemas | Agent construction |
| May this filesystem effect occur? | `FilesystemPermission` | Filesystem tool before backend access |
| Must a person decide before a configured call? | `HumanInTheLoopMiddleware` and `interrupt_on` | Graph routing before tool execution |
| Which Talon tools are gated for this invocation? | `ApprovalSnapshot.interrupt_on` | Talon's graph construction |
| Who may resolve a Talon channel prompt? | Pending approval binding | `TalonHost` |

A filesystem denial is enforcement, not schema hiding: the model can receive the resulting error and adapt. Bulk read result filters similarly remove denied entries rather than concealing the existence of the tool.

## SDK filesystem permissions

`FilesystemPermission` is an ordered rule containing read and/or write `operations`, absolute glob `paths`, and an `allow`, `deny`, or `interrupt` mode.

| Mode | Result |
| --- | --- |
| `allow` | The matching operation proceeds; this is also the no-match default. |
| `deny` | The tool returns a permission-denied error without doing the operation. |
| `interrupt` | Graph assembly arranges a human approval interruption for a matching call. |

Patterns must start with `/`; `..` is forbidden after slash normalization; and `~` is rejected as unsupported. Permission lookup skips rules for other operations and uses **first match wins**, so place narrow exceptions before broad rules.

Filesystem tools validate the path and check permission before calling the backend. `FilesystemMiddleware` enforces denials and filters bulk results, but does not itself pause a call. The separate interrupt bridge means an approval cannot override denial: an approved or edited call re-enters the tool and receives its normal pre-execution check.

### Bulk access and delete are conservative

`ls`, `glob`, and `grep` may return many paths. Their result filters drop entries whose individual read permission is `deny`; `interrupt` entries pass through because approval is evaluated before the tool runs.

Delete needs stronger handling because a target can be a directory. If the target may have descendants, any deny-write pattern that could overlap the target or its subtree blocks the delete regardless of rule order. Missing listing support or ambiguity is treated as potentially recursive. Only a backend-confirmed leaf uses ordinary first-match resolution, while patterns provably limited to a separate sibling need not block it.

## Permission-derived HITL

`_build_interrupt_on_from_permissions` turns interrupt-mode rules into the `interrupt_on` mapping consumed by `HumanInTheLoopMiddleware`; it returns an empty mapping when no rule requests interruption. Each affected filesystem tool receives an `InterruptOnConfig` that allows `approve`, `edit`, `reject`, and `respond`, plus a per-call predicate.

`create_deep_agent` merges this derived map with caller-supplied `interrupt_on` for the main agent and general-purpose subagent. It adds one `HumanInTheLoopMiddleware` only when the main merged map is non-empty, while passing the original rules separately to `FilesystemMiddleware`.

- **Exact-path tools**—`read_file`, `write_file`, and `edit_file`—interrupt only if normal first-match evaluation produces `interrupt`; an earlier `deny` does not prompt.
- **Bulk tools**—`ls`, `glob`, `grep`, and `delete`—interrupt if their search subtree can overlap an interrupt-rule anchor. A missing path interrupts conservatively, and current-directory aliases normalized to `/.` are treated as `/`.
- For `glob`, the predicate separately gates its `pattern`: an absolute pattern can change the root, and a relative pattern containing `..` is not safely localizable.

```mermaid
flowchart TD
    Call["Filesystem tool call"] --> Gate{"Permission resolves to deny"}
    Gate -->|Yes| Denied["Return permission error"]
    Gate -->|No| Interrupt{"Interrupt predicate fires"}
    Interrupt -->|No| Run["Run tool against backend"]
    Interrupt -->|Yes| Pause["Pause for human decision"]
    Pause --> Choice{"Decision"}
    Choice -->|approve or edit| Recheck["Recheck permission in tool"]
    Choice -->|reject or respond| Skip["Skip tool execution"]
    Recheck --> Run
    Run --> Filter["Filter denied bulk entries"]
```

Caption: Filesystem denial is tool enforcement; path-scoped HITL is graph routing before it.

## dcode approval modes

dcode's per-session `ApprovalMode` has three policies: `manual` pauses every gated call, `auto` permits only the Auto review path for an eligible graph, and `yolo` bypasses this approval gate. Invalid values coerce to `manual`. The Shift+Tab sequence is Manual → Auto → YOLO → Manual when both alternatives are eligible; unavailable Auto or a disabled YOLO switcher is omitted, and exiting YOLO always returns to Manual.

The live mode is stored per thread in the LangGraph Store namespace `("deepagents_code", "approval_mode")`, with a SHA-256 thread-ID key. Missing Store access, invalid keys, malformed records, and read failures resolve to `None`, which callers treat as Manual. `AsyncApprovalHITLMiddleware` rereads that live mode after the model response and supplies stock HITL with a transient, process-local `_RoutingDecision`; it is not checkpointed and cannot be fabricated through graph input. Synchronous operation warns and falls back to Manual.

`_add_interrupt_on` registers side-effecting or external-access tools—shell execution, writes/edits/deletes, web tools, task delegation, async-subagent controls, and MCP tools that are not coherently read-only—with approve/reject configurations. The shared predicate honors a trusted hook decision, bypasses in YOLO, permits Auto only on an eligible graph, and otherwise interrupts.

Auto is not a general allowlist. `AutoModeHITLMiddleware` combines deterministic policy and classifier review: classifier-allowed calls continue; policy-denied or classifier-unavailable calls become error messages; and `require_human` calls escalate for review. `ask_user` is also distinct from tool approval: it pauses within its own tool to gather answers. Only a complete, bounded string-answer response tied to trusted thread, turn, and tool-call identities gets an `AskUserAuthorizationReceipt`; cancellation, coercion, malformed data, and answer-count mismatch do not authorize later Auto behavior.

## Talon approvals: exact-name policy, not a sandbox

Talon is experimental. At startup, `DeepAgentRuntime` reads an `ApprovalSnapshot` from a `ToolApprovalStore` and uses its enabled exact tool names to construct `interrupt_on` entries that offer only approve/reject. Unspecified names do **not** prompt. The default policy enables prompts for `update_tool_approvals`, `delete_conversations`, `update_mcp_server`, and `start_async_task`.

The policy is a bounded JSON mapping of exact, non-wildcard names to booleans. The store refuses malformed, oversized, non-regular, and symlink files; its revision is the SHA-256 of the file bytes. Updates validate the complete batch and use the expected revision under a lock, reporting conflict rather than overwriting a concurrent change. A saved policy is an invocation boundary: tools expose active and persisted revisions separately, and a successful change is available on the next invocation. An `update_tool_approvals` call additionally requires both a live invocation snapshot and the runtime's `APPROVAL_OPERATOR` marker.

This policy gates only tool names explicitly set to `true`. Setting a name to `false` disables the prompt; it is not authorization. It does not constrain an un-gated tool, its implementation, the local shell backend, credentials, external services, or a compromised channel identity. Configure backend isolation and tool availability independently, and do not treat an approval prompt as proof that a call is safe.

### Interrupt to channel decision

When the graph returns `__interrupt__`, the runtime collects the interrupt ID and action requests, asks the request's `ToolApprovalHandler`, and builds a LangGraph `Command(resume=...)` with an approve or reject decision per action. It continues this loop for at most 50 approval rounds. Missing interrupt IDs are skipped, but an interrupt batch with no resumable IDs fails rather than proceeding. The invocation keeps its graph reference while waiting, so a concurrent graph replacement does not alter that pending resume.

For channel turns, `TalonHost` provides the handler. It retains one pending future keyed by the agent conversation, sends the operator a prompt naming calls and showing their argument preview, then accepts text (`approve`/`deny` or thumbs variants) or a reaction. Text replies are accepted only from the initiating sender when an identity is available; malformed text re-prompts. Reactions must also match the channel provider, conversation, prompt message ID, and sender. Mismatches are ignored. Audit events use stable references by default; `DEEPAGENTS_TALON_APPROVAL_LOG_RAW_IDS=true` opts into raw identifiers.

```mermaid
sequenceDiagram
    participant Channel
    participant Host as TalonHost
    participant Runtime as DeepAgentRuntime
    participant Graph
    Channel->>Host: inbound turn
    Host->>Runtime: AgentRequest with approval handler
    Runtime->>Graph: async invoke
    Graph-->>Runtime: approval interrupt
    Runtime->>Host: ToolApprovalRequest
    Host->>Channel: prompt with actions
    Channel->>Host: validated approve or reject
    Host-->>Runtime: decision
    Runtime->>Graph: Command resume payload
```

Caption: Talon translates a configured graph interrupt into a decision from the originating channel and then resumes that graph.

### Scheduled, background, and authorization flows

Talon fails closed when it cannot obtain an interactive approval: requests with `trigger == "cron"`, requests marked `background_delivery`, and calls without an approval handler receive a reject decision and the gated tool is skipped. The runtime also sets `APPROVAL_OPERATOR` only for a request carrying the strict boolean operator marker that is neither cron nor background delivery. Scheduled background follow-ups deliberately receive neither approval nor authorization handlers, avoiding a prompt bound to an unanswerable scheduled thread.

MCP OAuth authorization is a separate host-mediated flow, outside model context. Runtime code binds an optional authorization handler to a request. The host sends an authorization URL or device code to the initiating channel, and awaits a callback URL only while its `AuthorizationBinding` matches the active invocation and has not expired. The provider, channel conversation, and initiating sender must match; other senders or channels cannot finish the flow. Completion or failure clears the binding, and stopping the conversation cancels pending authorization.

## Operational checklist and focused tests

- Use literal-leading protected anchors such as `/secrets/**`. An unanchored interrupt pattern can conservatively prompt nearly all bulk calls.
- Test direct and bulk paths, including omitted paths, `.`, absolute glob patterns, and `..` in a relative glob pattern. Test directory deletion separately from a confirmed leaf.
- Treat `interrupt_on` and Talon `tools.json` as selective approval configuration, never as a replacement for sandboxing, tool minimization, or credential isolation.
- For Talon, review the exact enabled names, protect the policy file, arrange stable channel sender/message identities, and expect cron/background/no-handler execution to reject gated calls.
- Exercise the SDK permission tests for precedence, bulk bypass resistance, and recursive delete overlap; Talon's runtime tests for resume and cron rejection; host tests for reply/reaction identity checks; and tool-approval tests for policy-file validation, CAS, and operator authorization.
