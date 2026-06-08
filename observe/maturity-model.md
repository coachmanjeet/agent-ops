# Observability Maturity Model

A five-stage ladder for the Observe pillar of AgentOps. Use it to score your team honestly, identify the cheapest next step, and have a shared vocabulary with leadership.

## At a glance

```mermaid
flowchart LR
    L1[1 · Ad-hoc] --> L2[2 · Reactive] --> L3[3 · Proactive] --> L4[4 · Quality-aware] --> L5[5 · Optimized]
    classDef l fill:#0e1116,stroke:#3b82f6,color:#fff,rx:6,ry:6;
    class L1,L2,L3,L4,L5 l
```

| Stage | One-line description | Time to next stage |
|---|---|---|
| 1 — Ad-hoc | Logs exist somewhere; nobody reads them. | 1–2 weeks |
| 2 — Reactive | We can debug an incident *after* a customer reports it. | 4–6 weeks |
| 3 — Proactive | We page ourselves before a customer notices. | 6–8 weeks |
| 4 — Quality-aware | We measure agent quality online, not just availability. | 2–3 months |
| 5 — Optimized | Telemetry feeds optimization automatically; we tune cost and quality SLOs. | Ongoing |

## Stage 1 — Ad-hoc

**Hallmarks:**
- `print` statements and unstructured logs.
- No correlation between user request and what the agent did.
- Cost discovered monthly via the provider invoice.
- Debugging by screen-sharing.

**Risks:** every incident takes hours to root-cause. Cost surprises arrive on the credit card statement. You can't tell if the agent is getting better or worse.

**Cheapest next step:** wire OpenTelemetry into the agent runtime; emit one root span per request with the schema in [`telemetry-schema.md`](telemetry-schema.md).

## Stage 2 — Reactive

**Hallmarks:**
- Structured logs with trace IDs.
- A trace store (Langfuse, LangSmith, Phoenix, or vendor) catches end-to-end traces.
- Per-call tokens and cost are emitted.
- Engineers can find a specific trace and walk it step-by-step.

**Risks:** still customer-driven. Quality is unmeasured. No SLOs.

**Cheapest next step:** define one availability SLO and one latency SLO. Wire one burn-rate alert. Build the **Agent Health** dashboard from [`dashboards/`](dashboards/).

## Stage 3 — Proactive

**Hallmarks:**
- SLOs for availability and latency, with burn-rate alerts that page on-call.
- The Agent Health and Cost dashboards are live and bookmarked.
- Per-tool error rates are tracked.
- Cost per successful run is on the dashboard.
- A documented runbook exists for the top three failure modes.

**Risks:** quality is still invisible. The agent could be technically "up" while giving wrong answers.

**Cheapest next step:** capture one online quality signal (thumbs, resolution flag, or LLM-as-judge) per session. Build the **Quality** dashboard. Begin weekly drift review.

## Stage 4 — Quality-aware

**Hallmarks:**
- Online quality signal flows into the warehouse and the trace store.
- Quality dashboard shows trend by `agent.version`.
- Eval suite runs on production traces (sampled) on every release.
- Drift dashboard reviewed weekly.
- Cost SLOs (cost-per-success, daily-tenant-cap) exist alongside latency SLOs.

**Risks:** improvement is still manual. Insights live in PRs and slacks, not in feedback loops.

**Cheapest next step:** wire production failures and `thumbs_down` traces into the eval suite as new test cases. See [`../improve/continuous-learning/`](../improve/continuous-learning/).

## Stage 5 — Optimized

**Hallmarks:**
- Telemetry feeds an optimization engine — prompt tweaks, model routing, retrieval tuning — closing the loop continuously.
- Cost SLOs are per-tier; quality SLOs are per-tenant.
- Privacy and audit are SDK-enforced, not retroactive.
- Drift triggers automatic re-evaluation, not just human review.
- Dashboards have *fewer* panels than at Stage 3 — the team trusts the loop.

**This is a moving target.** As the field matures, the bar moves up. The hallmark of a Stage 5 team is not perfection — it's the discipline of removing dashboards that don't earn their place and tightening SLOs that have grown stale.

## Self-scoring

For each row, mark **0 / 1 / 2** (no / partial / fully).

```text
□ Every agent run produces a trace with the canonical schema
□ Every span carries agent.id, agent.version, tenant.id, run.id
□ Tokens (in/out/cached) and cost.usd are emitted per LLM call
□ Structured logs include trace_id and span_id
□ Conversation logs are referenced (not inlined) and access-controlled
□ At least one availability SLO and burn-rate alert exists
□ At least one latency SLO and burn-rate alert exists
□ Cost-per-successful-run is on the dashboard
□ Online quality signal is captured per session
□ Quality trend by agent.version is on the dashboard
□ Eval suite runs on production traces on every release
□ Drift dashboard is reviewed at least weekly
□ Cost SLO (cost-per-success or per-tenant cap) exists with an alert
□ Production failures auto-feed the eval suite
□ Sampled high-cost / error / thumbs-down traces are 100% retained
```

| Score | Stage |
|---|---|
| 0–4 | Stage 1 — Ad-hoc |
| 5–9 | Stage 2 — Reactive |
| 10–18 | Stage 3 — Proactive |
| 19–25 | Stage 4 — Quality-aware |
| 26–30 | Stage 5 — Optimized |

Score every quarter. The number is less important than the trend.
