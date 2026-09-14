# Files

- [dcode Product Architecture](code-agent.md)
- [Middleware Stack and Extension Ordering](middleware-stack.md) - How create_deep_agent assembles, filters, and extends ordered middleware stacks for the main agent and distinct subagent forms. Covers ordering, profile exclusions, state boundaries, context repair and compaction, and safe replacement points.
- [Monorepo Architecture Overview](overview.md) - System-level map of the independently versioned Deep Agents packages, their public entry points, dependency directions, and boundaries between the SDK, dcode, ACP, Talon, evals, and partner integrations.
- [dcode Runtime Behavior and Failure Handling](runtime-behavior.md) - Request routing, workspace and thread lifecycle, streaming and interruption semantics, error boundaries, and shutdown behavior for the dcode LangGraph runtime.
- [SDK Construction and Execution](sdk-construction-execution.md) - Trace how create_deep_agent resolves configuration into a LangChain-compiled LangGraph agent, and how middleware, state, delegation, and streaming shape execution.
- [Source Map and Change Routing](source-map.md) - Route a Deep Agents behavior change to its owning package, public surface, implementation seam, focused tests, and release boundary. Use this responsibility map to find the correct change owner rather than as a directory inventory.
