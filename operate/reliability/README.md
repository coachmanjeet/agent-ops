# Reliability

> Reliability engineering for agents is SRE with three new dimensions — semantic correctness, cost, and non-determinism.

## SLOs for agents

A useful agent SLO covers four classes:

| Class | Metric | Example SLO |
|---|---|---|
| Availability | runs that complete without unrecovered error | 99% over 30 days |
| Latency | end-to-end run duration | p95 < 8s over 30 days |
| Quality | online quality signal | ≥ 90% non-negative over 30 days |
| Cost | cost per successful run | ≤ $0.05 over 30 days |

Multi-tenant: tier the SLOs. Premium tenants get tighter targets; free tier gets looser ones. A single global SLO hides regressions for big customers.

## Error budgets

The error budget is what's left after the SLO. For 99% availability over 30 days, the budget is 1% — about 7.2 hours.

Error budgets create a healthy tension:

- Burn budget fast → slow down, harden the system.
- Budget consistently unused → ship faster; you've over-invested in reliability.

Track the burn rate, not just the failures. Alert on burn rate (see [`../../observe/monitoring-and-alerting/`](../../observe/monitoring-and-alerting/)).

## Dependency contracts

Every external dependency has a contract — implicit or explicit. Make them explicit.

```mermaid
flowchart LR
    Agent[Agent] -->|"sla_p95: 800ms<br/>error_budget: 0.5%<br/>idempotent: yes"| Tool[Tool / API]
    Agent -->|"sla_p95: 2s<br/>error_budget: 1%<br/>fallback: gpt-4o-mini"| LLM[LLM Provider]
    Agent -->|"sla_p95: 200ms<br/>error_budget: 0.1%"| Vec[Vector DB]
    classDef k fill:#0e1116,stroke:#3b82f6,color:#fff,rx:6,ry:6;
    class Agent,Tool,LLM,Vec k
```

For each dependency, document:
- **SLA** (p95 latency, error rate)
- **Idempotency** (yes / conditional / no)
- **Fallback** (degraded path, cached, alternate provider)
- **Owner** (who do we page when it breaks?)
- **Vendor escalation** (how to file a sev-1 with the vendor)

## Agent-specific reliability patterns

### Cost ceilings as reliability

A traditional service can be slow but never expensive. An agent can be both. Treat cost like CPU:

- Per-run hard cap. Above this, abort.
- Per-tenant per-day cap. Above this, throttle or escalate.
- Per-`agent.id` rate cap. Catches runaway loops.

These are not optimization features. They are survival mechanisms. Ship them on day one.

### Hard timeouts everywhere

Every span must close. Default policies:

- Per-LLM-call timeout: 30s (streaming) or 60s (non-streaming).
- Per-tool-call timeout: tool's documented SLA × 3.
- Per-run timeout: usually 60–120s for chat, longer for autonomous workflows.

Hard timeout = abort, emit `status_code=timeout`, return graceful degradation to the user.

### Loop detection

A planner that loops on its own confusion costs money and time. Detect:

- Same `tool.call` with same `arguments_hash` more than 3 times in one run → abort.
- Planner iterations exceed a hard cap → abort.
- Sub-agent depth exceeds the documented maximum → abort.

Aborts emit specific error classes for dashboard tracking.

### Idempotency keys for mutations

Any tool that mutates an external system needs an idempotency key derived from the run. Without it, retries cause double-charges, double-creates, and double-emails.

### Bulkheads

Don't let one tenant's bad agent impact others. Per-tenant connection pools, per-tenant queues, per-tenant cost ceilings. Bulkheads keep one bad request from cascading.

## Designing for non-determinism

Traditional retries assume the same input produces the same output. Agents often don't — even at temperature 0.

- **Retry policy must consider the *cost* of retry**, not just the latency.
- **Idempotency keys persist across retries.**
- **A failed run + a successful retry should still be logged** — the original failure has signal value.
- **Deterministic seeds** where the provider supports them — useful for debugging, not for correctness.

## Capacity planning

Three resources you must capacity-plan:

| Resource | Driven by | Plan against |
|---|---|---|
| LLM tokens / minute | provider quota | peak QPS × tokens-per-run × 2× headroom |
| Tool API rate limits | dependency SLA | peak tool-calls-per-second |
| Vector DB QPS | retrievals-per-run × QPS | peak QPS × retrievals × 2× headroom |

A 10× traffic spike from a single popular feature can saturate any of these. Pre-scale or auto-scale, not in panic.

## Reliability as a feature

Reliability is a product feature for premium tiers and enterprise customers. Sell it:

- Document SLAs publicly.
- Provide a status page.
- Provide tenant-scoped dashboards (with their own data only).
- Provide an audit-log API.

## Anti-patterns

- **Treating cost as a billing concern.** It's a reliability concern. Cap it.
- **Retry without idempotency.** Causes double-spend.
- **No timeout.** Hung spans pile up forever.
- **One global SLO.** Hides per-tenant regressions.
- **No fallback for vendor outages.** Single-provider LLM dependency = single point of failure.
- **Synthetic monitors only.** They miss real failure modes; pair with real-traffic SLOs.

## Further reading

- [Resilience](../resilience/) — the patterns themselves: retry, fallback, circuit breaker.
- [Production Readiness Checklist](../production-readiness-checklist.md).
- [Reliability Scorecard](../reliability-scorecard.md).
- [Monitoring & Alerting](../../observe/monitoring-and-alerting/) — burn-rate alerts.
