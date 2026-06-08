# Optimization Scorecard

A way to measure how well your improvement loop closes — not just the *current* state of the agent, but the *velocity* with which it gets better.

> An agent that's 95% as good and improving 5% per quarter beats a static 99% agent within a year.

## What this scorecard measures

Five dimensions, scored 0–4 each. Total out of 20. Re-run quarterly.

```mermaid
flowchart LR
    Sig[Signal capture<br/>0–4] --> Total((Total<br/>0–20))
    Eval[Eval rigor<br/>0–4] --> Total
    Vel[Improvement velocity<br/>0–4] --> Total
    Safe[Safety rails<br/>0–4] --> Total
    Proof[Outcome proof<br/>0–4] --> Total
    classDef k fill:#0e1116,stroke:#3b82f6,color:#fff,rx:6,ry:6;
    class Sig,Eval,Vel,Safe,Proof,Total k
```

## 1. Signal capture (0–4)

Are you actually getting feedback that closes the loop?

| Score | What it looks like |
|---|---|
| 0 | No online quality signal. |
| 1 | One signal source (thumbs OR judge OR outcome). |
| 2 | Two sources, joined to traces by `run_id`. |
| 3 | Three sources (human + automated + outcome) routinely captured. |
| 4 | Three sources, plus per-tenant breakdown, plus periodic SME annotation cycles. |

## 2. Eval rigor (0–4)

How well does eval predict production?

| Score | What it looks like |
|---|---|
| 0 | No eval suite. |
| 1 | Static eval suite, hand-built once. |
| 2 | Eval suite with ≥ 50 cases; runs on every release. |
| 3 | ≥ 50% of eval cases sourced from production failures; refreshed monthly. |
| 4 | Production traces auto-feed the eval suite weekly; multi-judge calibration; frozen "do not regress" set; eval delta is a hard gate. |

## 3. Improvement velocity (0–4)

How fast does the loop close?

| Score | What it looks like |
|---|---|
| 0 | No prompt / model / routing changes shipped in the last quarter. |
| 1 | < 1 measured improvement per month. |
| 2 | 1–2 measured improvements per month, each with eval delta. |
| 3 | Weekly cadence of measured improvements. |
| 4 | Weekly cadence + auto-suggested changes flowing through approval. |

## 4. Safety rails (0–4)

How safely do you ship change?

| Score | What it looks like |
|---|---|
| 0 | Changes go straight to prod from a developer's branch. |
| 1 | Staging eval before deploys; manual rollouts. |
| 2 | Feature-flag-gated rollout, halt-on-regression alerting. |
| 3 | Gradual rollout (5% → 50% → 100%), automated halt, full audit log. |
| 4 | Same, plus multi-judge eval, plus reward-hacking detector, plus per-tenant rollout. |

## 5. Outcome proof (0–4)

Can you prove the agent is getting better, not just that you're shipping?

| Score | What it looks like |
|---|---|
| 0 | No version-over-version comparison. |
| 1 | Tracks one quality metric over time. |
| 2 | Quality + cost + latency, all by `agent.version`. |
| 3 | Same, plus per-tenant outcome metric (resolution / conversion / completion). |
| 4 | Same, plus a clean before/after story with magnitudes for each major improvement of the last quarter. |

## Total scoring

| Score | Stage |
|---|---|
| 0–4 | Stage 1 — no functioning loop |
| 5–9 | Stage 2 — manual loop |
| 10–14 | Stage 3 — assisted loop |
| 15–17 | Stage 4 — suggestion loop |
| 18–20 | Stage 5 — bounded autonomy |

## Suggested cadence

- Score quarterly.
- Track the trend, not the absolute.
- Tie the lowest-scoring dimension to the next quarter's goal.

## Common patterns at each stage

- **Stuck at 4–6:** signal capture is fine; nobody acts on it. Build the weekly review ritual.
- **Stuck at 8–10:** eval suite is stale and small. Invest in eval-from-production.
- **Stuck at 12–13:** feature-flag rollouts are skipped because "small change." Don't.
- **Stuck at 15–17:** auto-suggester is shipping low-quality proposals — calibrate against human review monthly.

## What this scorecard intentionally does *not* measure

- Absolute agent quality. (It can vary by use case; this scorecard is about your improvement system, not the agent itself.)
- Headcount or org structure.
- Total spend.
- Number of agents.

A team with one agent and a 17-point score is in a better operational position than a team with twenty agents and a 6-point score.

## Further reading

- [Continuous Learning](continuous-learning/) — eval-from-production cadence.
- [Self-Improving Systems](self-improving-systems/) — automation rules.
- [Optimization](optimization/) — what changes count.
- [Observability Maturity Model](../observe/maturity-model.md) — the upstream scorecard.
