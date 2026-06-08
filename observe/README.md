# Observe

> **You can't improve or operate what you can't see.** The Observe pillar is the data layer of AgentOps — the traces, logs, metrics, dashboards, and analytics that turn an opaque agent into a system you can reason about.

## Why this pillar comes first

Every other pillar — improvement, reliability, governance — depends on the signal Observe produces. A team that skips observability and tries to "operate" agents ends up debugging by reading screenshots in Slack at 2 AM. Don't be that team.

A useful test: pick a request from yesterday at random. Can you, in under a minute, see *every* model call, *every* tool call, *every* retrieval, the cost in tokens and dollars, the latency of each step, and the final outcome? If not, this pillar is your starting point.

## Sub-topics

| Sub-topic | What's in it |
|---|---|
| [`tracing/`](tracing/) | Spans, agent-specific span types, multi-agent traces, OTel semantic conventions |
| [`logging/`](logging/) | Structured logs, conversation logs, redaction, retention |
| [`metrics/`](metrics/) | RED and USE for agents, the metrics catalog, sampling |
| [`dashboards/`](dashboards/) | Reference dashboards: agent health, cost, quality, drift |
| [`monitoring-and-alerting/`](monitoring-and-alerting/) | SLO design, alert routing, on-call ergonomics |
| [`analytics/`](analytics/) | Cost, latency, token, quality analytics — slicing, cohorting, trending |

## Standalone deliverables

- [Observability Maturity Model](maturity-model.md) — five-stage ladder from ad-hoc to optimized.
- [Recommended Telemetry Schema](telemetry-schema.md) — OTel-aligned field set for agent runs.
- [Agent Metrics Catalog](metrics-catalog.md) — 40+ named metrics with formulas and units.
- [Production Monitoring Checklist](monitoring-checklist.md) — what must be in place before launch.

## What good looks like

```mermaid
flowchart LR
    Agent[Agent Run] --> OTel[OpenTelemetry SDK]
    OTel --> Traces[Trace Backend]
    OTel --> Logs[Log Backend]
    OTel --> Metrics[Metrics Backend]
    Traces --> Dash[Dashboards]
    Logs --> Dash
    Metrics --> Dash
    Dash --> Alerts[Alerting]
    Dash --> People[On-call · PM · Author]
    Traces --> Eval[Eval & Annotation]
    classDef store fill:#0e1116,stroke:#3b82f6,color:#fff,rx:6,ry:6;
    class Traces,Logs,Metrics,Dash,Alerts,Eval store
```

A mature Observe layer has these properties:

1. **Single emission, many destinations.** The agent emits OTel once; the platform routes to traces, logs, and metrics stores.
2. **Trace-first.** A trace ID stitches together every span, log, and metric for one agent run. You can pivot from any of them.
3. **Cost is a span attribute.** Tokens and dollars are first-class — not an afterthought tucked in a billing dashboard.
4. **Quality is observable.** Online quality signals (thumbs, resolution, LLM-judge) flow through the same pipeline, attached to the trace.
5. **Sampling is smart.** Errors and high-cost runs are 100% sampled. Successful low-cost runs are sampled at 1–10%.
6. **Privacy is enforced at emit, not retroactively.** Redaction is a property of the SDK, not a downstream cleanup job.

## What bad looks like

- **Print-statement debugging.** `print(response)` in a serverless function whose logs roll over every six hours.
- **No correlation ID.** You see a slow LLM call and a slow tool call, but you can't tell whether they belong to the same request.
- **Tokens in vendor billing only.** You learn the cost a month later, by user/team, with no per-trace attribution.
- **Quality measured only offline.** You run an eval suite weekly. Production drift goes undetected for days.
- **Alerts on nothing or everything.** Either no SLO at all, or fifty alerts a day that no one reads.

## Maturity at a glance

```mermaid
flowchart LR
    L1[1 · Ad-hoc<br/>print logs] --> L2[2 · Reactive<br/>basic traces]
    L2 --> L3[3 · Proactive<br/>SLOs · alerts]
    L3 --> L4[4 · Quality-aware<br/>online evals · drift]
    L4 --> L5[5 · Optimized<br/>auto-tuning · cost SLOs]
    classDef l fill:#0e1116,stroke:#3b82f6,color:#fff,rx:6,ry:6;
    class L1,L2,L3,L4,L5 l
```

See [`maturity-model.md`](maturity-model.md) for what each stage requires and how to get to the next.

## Recommended platforms

The detailed setup, instrumentation, dashboard, and best-practice notes for each live under [`../platform/`](../platform/):

- [`opentelemetry/`](../platform/opentelemetry/) — the standard. Use it as your collection layer regardless of backend.
- [`langfuse/`](../platform/langfuse/) — open-source agent-native trace store with prompt management and eval.
- [`langsmith/`](../platform/langsmith/) — agent-native, deep LangChain / LangGraph integration.
- [`arize-phoenix/`](../platform/arize-phoenix/) — open-source agent-native traces with strong eval and drift tooling.
- [`agentforce/`](../platform/agentforce/) — Salesforce-native session traces wired to Data Cloud.
- [`grafana/`](../platform/grafana/) — dashboard layer over Prometheus / Loki / Tempo.
- [`datadog/`](../platform/datadog/) — enterprise APM with LLM observability product.

## How to use this pillar

- **Net-new agent.** Read `tracing/` and the [Telemetry Schema](telemetry-schema.md) before you write any agent code. Wire OTel from day one.
- **Existing agent in production.** Read [Monitoring Checklist](monitoring-checklist.md) — fix the gaps in priority order.
- **Want to know how mature you are.** Read the [Maturity Model](maturity-model.md). Score yourself honestly. Pick the next stage's gap.
- **Need to convince leadership.** Show the [Why this pillar comes first](#why-this-pillar-comes-first) section above and the cost stories in [`analytics/`](analytics/).

---

*Next pillar:* [`improve/`](../improve/) — turning the signal you've captured into a better agent.
