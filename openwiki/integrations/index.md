# Files

- [ACP Editor Integration](acp.md) - Run a reusable Deep Agents graph or dcode's coding agent from an ACP-capable editor over stdio. Covers graph-factory boundaries, session lifecycle and persistence, streamed update translation, permissions, and dcode ACP mode.
- [GitHub Action Integration](github-action.md) - Run a bounded, non-interactive dcode task from a GitHub Actions job. Covers the composite action inputs, credential and workspace boundaries, memory cache lifecycle, tool integrations, and headless approval behavior.
- [MCP Integration](mcp.md) - How dcode and Talon discover, validate, authorize, expose, refresh, and manage Model Context Protocol servers. Explains their distinct configuration, trust, credential, and runtime-lifetime boundaries.
- [Sandbox and Partner Integrations](sandbox-partners.md) - How dcode selects and owns sandbox providers, how partner adapters implement the deepagents shell and filesystem boundary, and how QuickJS differs from remote execution.
- [Talon Runtime Host](talon.md) - Talon is an experimental single-assistant asyncio host that connects a Deep Agents runtime to channels, durable history, cron jobs, and background subagents. This page explains its lifecycle, turn replacement, approvals, persistence, and operational limits.
