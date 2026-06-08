# CrewAI

> An open-source framework for orchestrating role-based multi-agent crews. The framework matters here because its trace shape and operational concerns are distinct from single-agent systems.

## 1. Overview

CrewAI lets you define multiple agents with roles, tasks, and tools, and orchestrate them as a "crew." It's not an observability product — but operating CrewAI in production has specific patterns.

What's distinctive:
- Role-based agent definitions (researcher, writer, reviewer).
- Sequential, hierarchical, or autonomous task orchestration.
- Per-agent tool access controls.

What you must add for production:
- Tracing — wire OTel to capture the full crew run as one trace.
- Cost ceilings per crew run.
- Loop detection across agents.
- Audit log of crew decisions.

## 2. Architecture (with observability layered on)

```mermaid
flowchart TB
    User[User request] --> Crew[Crew orchestrator]
    Crew --> A1[Agent: Researcher]
    Crew --> A2[Agent: Writer]
    Crew --> A3[Agent: Reviewer]
    A1 -->|tool calls| T1[Tools]
    A2 --> T2[Tools]
    A3 --> T3[Tools]
    A1 -.OTel.-> Trace[(Trace store)]
    A2 -.OTel.-> Trace
    A3 -.OTel.-> Trace
    Crew -.OTel.-> Trace
    classDef k fill:#0e1116,stroke:#3b82f6,color:#fff,rx:6,ry:6;
    class Crew,A1,A2,A3,Trace k
```

The crew is the trace root. Each agent is a sub-trace linked via OTel context propagation.

## 3. Setup

1. Standard CrewAI install (`pip install crewai`).
2. Add OTel instrumentation — either via OpenInference's CrewAI integration or manually wrap the crew execution.
3. Pick a trace store ([Langfuse](../langfuse/), [Phoenix](../arize-phoenix/), [LangSmith](../langsmith/), Datadog).
4. Add cost-ceiling and timeout wrappers to crew runs.
5. Wire feedback collection at the crew level.

## 4. Instrumentation

Critical attributes on the crew root span:

- `agent.id` = `<crew name>`
- `crew.composition` = list of role names
- `crew.process` = `sequential` / `hierarchical` / `autonomous`

Per-agent sub-spans:

- `subagent.id` = role name
- `subagent.depth` = position in the crew
- All standard agent span attributes

## 5. Dashboards

Build dashboards that surface crew-specific concerns:

- Latency per role (which role is the bottleneck?).
- Tool-call distribution per role.
- Inter-role handoff failures.
- Sub-agent depth (catches recursion bugs).
- Cost per crew run, broken down by role.

## 6. Best Practices

- **Bound the crew.** Hard caps on total agent calls, total tool calls, total cost — applied at the crew, not the individual agent.
- **Idempotent inter-agent handoffs.** When agent A sends data to agent B, ensure retries don't duplicate work.
- **Structured handoffs.** JSON / typed payloads between agents, not free-text — easier to debug, trace, and validate.
- **Role-scoped tool access.** Researchers can search; writers can't. Enforce via tool registry per role.
- **Reducer / aggregator step explicit.** Don't let the last agent be implicit; have a named reducer that consolidates.

## 7. Production Considerations

- **Scale**: CrewAI is Python-side orchestration; scaling = scaling Python workers. CPU + LLM quota are usually the limits.
- **Cost**: multi-agent crews multiply token spend. Per-crew cost ceilings are critical.
- **Multi-tenant**: tenant context must propagate through every role's tool calls — easy to drop in handoff serialization.
- **Compliance**: same data flows through every role; redaction and policy must apply uniformly.
- **Lock-in**: low. The framework is OSS; agents and tools are portable.

## Common pitfalls

- **No crew-level cost cap.** Single bad query → 5 agents × 20 tool calls × $$$.
- **Trace context lost between agents.** Confirm OTel propagation across the crew's internal handoffs.
- **Free-text handoffs.** Each agent rephrases; final answer drifts.
- **Sequential crews where parallel would do.** Latency hit.
- **Recursion without guards.** Agent A asks agent B asks agent A.

## Further reading

- [Multi-Agent Routing](../../improve/playbooks/multi-agent-routing.md).
- [Multi-Agent Example](../../examples/multi-agent/).
- CrewAI docs: `docs.crewai.com`.
