# Dashboards

> A dashboard is a question, made visual. The wrong dashboard is worse than no dashboard — it teaches the team to look at the wrong thing.

## The four dashboards every agent platform needs

Don't start with twenty dashboards. Start with four. Add more only when an actual question can't be answered.

### 1. Agent Health (the on-call dashboard)

The single page someone opens when paged. Optimized for "is something broken right now?"

**Top row — service-level signals:**

- Run rate (last 1h, with 24h-ago overlay)
- Error rate %, p95 latency — both with SLO line drawn
- Active alerts list

**Middle row — per-step latency:**

- Stacked area: planner, LLM, tool, retrieval, guardrail latency contribution to total
- p95 latency split per step

**Bottom row — failure breakdown:**

- Errors by class (timeout, guardrail-block, tool-failure, model-error)
- Top 10 failing tools by error rate
- Top 5 failing prompt versions

A useful constraint: this dashboard fits on one screen.

### 2. Cost & Tokens

What ran, how much it cost, who paid for it.

- Total spend, last 24h / 7d / 30d
- Spend per agent.id (sorted descending)
- Spend per tenant (if multi-tenant)
- Spend per model — track migration progress
- Tokens by direction (input / output / cached) — cached should be growing as a share
- Cost per successful run — the truest unit-economics metric
- A single "today vs forecast" gauge

### 3. Quality

The product manager's dashboard — and the agent author's.

- Online quality signal mix (thumbs up / down / neutral / no signal)
- Resolution rate (where applicable)
- Escalation rate (where applicable)
- LLM-as-judge score distribution, daily
- Eval suite pass rate vs production traces, weekly
- Top 20 trace IDs with `thumbs_down` (links back to trace store)

### 4. Drift

Slow-changing risks. Read once a week, not in an incident.

- Average tokens per run, weekly trend
- Average tool calls per run, weekly trend
- Distribution of `llm.finish_reason` over time (rising `length` = prompt or context-window drift)
- New error classes appearing in the last 7 days
- Quality score trend by agent.version (regression alarm)
- RAG retrieval miss rate, weekly trend

## Shape: a layout that works

```mermaid
flowchart TB
    subgraph Health[Agent Health · on-call]
        H1[Run rate · Error % · p95]
        H2[Per-step latency stacks]
        H3[Top failing tools / prompts]
    end
    subgraph Cost[Cost & Tokens]
        C1[Spend trends]
        C2[By agent / tenant / model]
        C3[Cost per successful run]
    end
    subgraph Quality[Quality]
        Q1[Signal mix · resolution · escalation]
        Q2[LLM-judge score distribution]
        Q3[Eval pass rate]
    end
    subgraph Drift[Drift · weekly review]
        D1[Tokens / tool-calls per run]
        D2[Finish reason distribution]
        D3[Quality by version]
    end
```

## Reference panels

A handful of panels that deserve to be everywhere.

### Latency contribution stack

A stacked area chart of p95 latency, broken down by span type. Tells you whether a spike is the model, a tool, or retrieval — without anyone clicking through to a trace.

### Cost-per-success

`sum(rate(agent.llm.cost.usd[5m])) / sum(rate(agent.runs.total{status="ok"}[5m]))`

Drives unit economics. Pin to the cost dashboard.

### Quality by version

A small-multiples chart, one panel per recent `agent.version`, showing thumbs-up rate over time. Surfaces regressions before any single panel does.

### Cache-hit ratio

`sum(rate(agent.llm.tokens.cached[5m])) / sum(rate(agent.llm.tokens.input[5m]))`

If you're using prompt caching, this is the single most important cost lever. Track it.

## Building dashboards people actually use

- **Name them clearly.** "Agent Health (on-call)" beats "Agent Dashboard 3."
- **Pin to the team channel.** A dashboard nobody bookmarks isn't read.
- **Annotate releases.** Every deployment of a prompt or model should drop a vertical line on the chart.
- **Link to traces.** Every panel should have a "show traces in this window" link.
- **Trim ruthlessly.** A dashboard with 30 panels is a dashboard with 0 panels.

## Tools

- [`grafana/`](../../platform/grafana/) — the most flexible open-source dashboard layer. Pairs with Tempo, Loki, Prometheus.
- [`datadog/`](../../platform/datadog/) — strong out-of-the-box LLM observability dashboards.
- [`langfuse/`](../../platform/langfuse/), [`langsmith/`](../../platform/langsmith/), [`arize-phoenix/`](../../platform/arize-phoenix/) — agent-native dashboards built into the trace store.

## Anti-patterns

- **Dashboard sprawl.** A new dashboard per project, never deleted. Curate.
- **Single time-range tyranny.** Most dashboards are tuned for one window (last 1h). Provide a saved 7d/30d variant for trend reviews.
- **No baseline.** A spike means nothing without a baseline. Always include a 24h-ago or 7d-ago overlay.
- **Vanity metrics.** "Total tokens served" is a vanity metric. Cost per successful run is a real metric.

## Further reading

- [Metrics](../metrics/) — what you're charting.
- [Monitoring & Alerting](../monitoring-and-alerting/) — turning panels into alerts.
- [Analytics](../analytics/) — going deeper than dashboards.
