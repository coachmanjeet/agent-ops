# Reliability Scorecard

A quarterly self-assessment of the Operate pillar. Five dimensions, scored 0–4 each. Total out of 20. Trend matters more than absolute.

## At a glance

```mermaid
flowchart LR
    SLO[SLO discipline<br/>0–4] --> Total((Total<br/>0–20))
    Inc[Incident maturity<br/>0–4] --> Total
    Resi[Resilience<br/>0–4] --> Total
    Sec[Security & guardrails<br/>0–4] --> Total
    Aud[Audit & governance<br/>0–4] --> Total
    classDef k fill:#0e1116,stroke:#3b82f6,color:#fff,rx:6,ry:6;
    class SLO,Inc,Resi,Sec,Aud,Total k
```

## 1. SLO discipline (0–4)

| Score | What it looks like |
|---|---|
| 0 | No SLOs. |
| 1 | Availability SLO with manual review. |
| 2 | Availability + latency SLOs, both with burn-rate alerts. |
| 3 | Availability + latency + quality + cost SLOs, each with burn-rate alerts. |
| 4 | Same, plus per-tenant SLOs and tier-based commitments. |

## 2. Incident maturity (0–4)

| Score | What it looks like |
|---|---|
| 0 | No on-call. Incidents handled ad hoc. |
| 1 | On-call exists. No severity matrix. |
| 2 | Severity matrix; runbooks for top 3 failure modes. |
| 3 | All paging alerts have runbooks; postmortems within 1 week; action items tracked. |
| 4 | Same, plus quarterly chaos exercises and a public status page. |

## 3. Resilience (0–4)

| Score | What it looks like |
|---|---|
| 0 | Single LLM provider; no fallback; no retries. |
| 1 | Retries with backoff exist. |
| 2 | Fallback model configured; fallback tools defined for top dependencies. |
| 3 | Circuit breakers per dependency; bulkheads per tenant. |
| 4 | Quarterly chaos exercises validate every above pattern under failure. |

## 4. Security & guardrails (0–4)

| Score | What it looks like |
|---|---|
| 0 | No input or output guardrails. |
| 1 | Basic guardrails (regex / classifier) in place. |
| 2 | Layered guardrails (regex + classifier + LLM-judge); audit log per decision. |
| 3 | Per-route, per-tier guardrails; quarterly red-team review. |
| 4 | Same, plus drift detection on guardrails themselves and continuous adversarial sampling. |

## 5. Audit & governance (0–4)

| Score | What it looks like |
|---|---|
| 0 | No audit log of agent actions. |
| 1 | Audit log exists for mutating actions. |
| 2 | Prompt + tool + model registries with owners and versions. |
| 3 | Change audit log; named approvers per change class; vendor due-diligence files. |
| 4 | Compliance reports automated; external audit annually with no material findings. |

## Total scoring

| Score | Stage |
|---|---|
| 0–4 | Stage 1 — pre-production posture |
| 5–9 | Stage 2 — operating, fragile |
| 10–14 | Stage 3 — operating reliably |
| 15–17 | Stage 4 — operating maturely |
| 18–20 | Stage 5 — best-in-class |

## How to use

- Run quarterly. Track the trend.
- Tie the lowest-scoring dimension to next quarter's reliability goal.
- Be honest. A score that flatters is worse than a score that hurts.
- Pair with the [Optimization Scorecard](../improve/optimization-scorecard.md) and the [Observability Maturity Model](../observe/maturity-model.md). All three together describe operational health.

## Common patterns at each score

- **Stuck at 4–6:** instrumentation in place but discipline missing. Build the rituals (weekly review, on-call rotation, postmortem cadence).
- **Stuck at 8–10:** runbooks exist but never get tested. Run a chaos exercise.
- **Stuck at 12–13:** per-tenant work is the next investment.
- **Stuck at 15–17:** the marginal investment shifts to compliance posture and external trust signals.

## What this scorecard does *not* measure

- Total spend.
- Headcount.
- Number of agents.
- Specific vendor choices.

A small team running one agent at score 17 is in a far better operational position than a large team running ten agents at score 6.

## Further reading

- [Production Readiness Checklist](production-readiness-checklist.md) — the launch gate.
- [Observability Maturity Model](../observe/maturity-model.md) — Observe pillar's scorecard.
- [Optimization Scorecard](../improve/optimization-scorecard.md) — Improve pillar's scorecard.
