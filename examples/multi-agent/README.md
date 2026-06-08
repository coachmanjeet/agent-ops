# Example — Multi-Agent System

An orchestrator coordinates multiple specialist agents. The shape pays back when no single agent can do the work — but the operational complexity multiplies.

## Problem statement

A complex request requires distinct skills: research, drafting, review, action. A single agent attempting all four with one prompt becomes long, brittle, and expensive. Specialists with clear scopes are easier to evaluate, optimize, and operate.

## System diagram

```mermaid
flowchart TB
    User[User] --> Orch[Orchestrator]
    Orch --> Researcher[Researcher agent]
    Orch --> Writer[Writer agent]
    Orch --> Reviewer[Reviewer agent]
    Researcher --> RTool[Search / RAG]
    Writer --> WTool[Doc / template tool]
    Reviewer --> RvTool[Policy / rubric tool]
    Orch --> Reducer[Reducer / final answer]
    Reducer --> Resp[Response]
    Orch -.OTel root.-> Trace[(Trace store)]
    Researcher -.sub-trace.-> Trace
    Writer -.sub-trace.-> Trace
    Reviewer -.sub-trace.-> Trace
    classDef k fill:#0e1116,stroke:#3b82f6,color:#fff,rx:6,ry:6;
    class Orch,Researcher,Writer,Reviewer,Reducer k
```

## Telemetry plan

Each specialist is a sub-agent. The orchestrator's run is the trace root; specialists are `agent.subagent` spans linking to it.

Critical attributes:
- `agent.id` = orchestrator name on the root.
- `subagent.id` = role (`researcher`, `writer`, `reviewer`).
- `subagent.parent_plan.step.index` = which orchestrator step delegated this.
- `agent.tenant.id` propagates to every sub-agent.

Per-role metrics:
- Latency by role.
- Cost by role.
- Tool-call distribution by role.

## Monitoring & alerting plan

SLOs (multi-agent specific):
- Availability: 99% (orchestrator-level).
- End-to-end latency: p95 < 30s (typically multi-agent runs are slower).
- Cost-per-run cap: 5–10× a comparable single-agent run.

Alerts:
- Sub-agent depth > 2 (catches recursion bugs).
- Specialist hand-off failure rate > 1%.
- Reducer "cannot reconcile" rate > 5%.
- Per-role cost ceilings.

Dashboards: standard four, plus a multi-agent-specific dashboard:
- Trace tree depth distribution.
- Hand-off latency between roles.
- Reducer disagreement rate.

## Optimization strategy

1. **Parallelize independent specialists.** Researcher and Reviewer often don't depend on each other; running concurrently halves latency.
2. **Smaller model for routine roles.** Researcher and Reviewer often don't need flagship models.
3. **Bound the orchestrator.** Hard cap on orchestrator iterations.
4. **Structured handoffs.** JSON / typed payloads between roles, not free-text.
5. **Reducer as a separate, simple step.** A clean reducer is easier to debug than implicit consensus in the last agent.

See [`../../improve/playbooks/multi-agent-routing.md`](../../improve/playbooks/multi-agent-routing.md).

## Reliability strategy

Mandatory:
- Crew-level cost ceiling (catches multiplicative spend).
- Crew-level hard timeout.
- Sub-agent depth limit (3 is usually enough).
- Loop guard: A → B → A patterns rejected.
- Per-role tool scopes.
- Idempotent hand-offs.

Recommended:
- Bulkhead specialists with their own LLM connection pools.
- Fallback path: if specialist B fails, the orchestrator returns a partial answer rather than failing the whole run.

## Reference platforms

- [`crewai/`](../../platform/crewai/) — role-based crew orchestration.
- [`langgraph/`](../../platform/langgraph/) — graph-based stateful coordination.
- [`opentelemetry/`](../../platform/opentelemetry/) — context propagation across sub-agents (critical here).
- [`langfuse/`](../../platform/langfuse/) / [`langsmith/`](../../platform/langsmith/) — multi-trace visualization.

## Common pitfalls

- Lost trace context between specialists → orphan traces.
- Free-text handoffs → meaning drift across roles.
- No reducer → last specialist's voice dominates incorrectly.
- Sub-agents fan out unboundedly → cost runaway.
- Single global SLO hiding role-level regressions.
