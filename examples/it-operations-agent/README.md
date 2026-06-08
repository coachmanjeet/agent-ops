# Example — IT Operations Agent

An agent that diagnoses and (optionally) remediates infrastructure issues. The poster child for "high-stakes; needs strong governance."

## Problem statement

Engineers and SREs use the agent to debug production issues. Inputs: symptoms, logs, dashboards. Outputs: hypotheses, runbook references, sometimes mitigation actions (restart pod, fail over, roll back). The blast radius of a wrong action can be enormous.

## System diagram

```mermaid
flowchart LR
    Op[Operator] --> Class[Intent classifier]
    Class -->|diagnose| Diag[Diagnostic agent]
    Class -->|act| Act[Action agent]
    Diag --> Tools1[Read-only tools<br/>logs · metrics · trace search]
    Act --> Approve[Approval gate<br/>2-person rule for high-stakes]
    Approve --> Tools2[Mutating tools<br/>restart · failover · rollback]
    Tools2 --> Audit[Audit log + Slack post]
    classDef k fill:#0e1116,stroke:#3b82f6,color:#fff,rx:6,ry:6;
    class Class,Diag,Act,Tools1,Approve,Tools2,Audit k
```

## Telemetry plan

Standard plus ops-specific:

- `ops.action.class` — `diagnose` / `act`.
- `ops.action.scope` — what the action affects (host, cluster, region).
- `ops.action.mutating` — boolean.
- `ops.action.approver_id` — for mutations.
- `ops.action.runbook_ref` — runbook the agent followed.
- `incident.id` — links to the incident (if any).

## Monitoring & alerting plan

SLOs:
- Availability: matches the SRE tier.
- **Action correctness**: ≥ 99% — wrong actions cause incidents.
- Diagnosis-to-action time: tracked but not strictly SLO'd; varies by complexity.

Alerts:
- Any mutating action: log-only alert (every action gets surfaced for awareness).
- Failed mutations rate > 0.1%.
- Approval bypass attempts.
- Agent activity outside business hours (paranoia setting; tune per org).

Dashboards add:
- Per-action-type frequency.
- Per-action-type success / rollback rate.
- Approval latency.
- Incident-correlation: did the agent help or hurt?

## Optimization strategy

This domain optimizes correctness over speed.

1. **Diagnose-only first.** Most agent value comes from faster triage; mutation comes later.
2. **Runbook adherence.** The agent should follow documented runbooks step-by-step; every deviation is a flag.
3. **Per-environment scopes.** The agent in dev can do more than in prod.
4. **Per-action approval policy.** Reads need none; restarts need 1 approver; failovers need 2.
5. **Better diagnostic context.** More logs / traces / metrics in context = better hypotheses.

## Reliability strategy

Mandatory:
- **Approval gate on every mutating action.** No exceptions for "small" actions.
- **2-person rule** for high-stakes actions (failover, schema changes, mass restarts).
- **Audit log** with full context — query, agent reasoning, action chosen, approver, outcome.
- **Dry-run mode** — every action can be tested in non-mutating mode first.
- **Rollback affordance** — every action has a documented rollback.
- **Scope locks** — agent in prod cannot operate on dev, and vice versa, by environment-bound credentials.
- **Time-of-day caution** — escalate any unusual action outside expected hours.

Recommended:
- **Chaos-test the agent itself** — does it propose dangerous actions on contrived inputs?
- **Adversarial eval suite** — tries to make the agent take a destructive action it shouldn't.
- **Runbook coverage metric** — what fraction of actions came from a documented runbook?
- **Pair with traditional automation.** The agent suggests; pre-approved automation runs.

## Compliance surface area

- Change management: every action is a change record.
- SOC 2 control inheritance: actions taken on behalf of operators must be auditable.
- Regulatory environments (financial services, healthcare): may forbid agent-initiated mutations entirely.

## Reference platforms

- [`opentelemetry/`](../../platform/opentelemetry/) — instrumentation.
- [`langgraph/`](../../platform/langgraph/) for graph-shaped diagnostic flows.
- Internal observability stacks already on Datadog / Grafana / vendor tools — reuse.

## Common pitfalls

- "AI deployed it autonomously" headlines.
- No 2-person rule for high-stakes actions.
- Audit log that's queryable only by engineers (not by compliance).
- Free-text actions instead of named runbook steps.
- Agent privileged identity that's broader than any human's identity.
