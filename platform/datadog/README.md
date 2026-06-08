# Datadog

> Enterprise APM with a dedicated LLM Observability product. The right answer for organizations already on Datadog who want a single pane of glass over agent + non-agent systems.

## 1. Overview

Datadog's LLM Observability product captures LLM and agent traces alongside the rest of your APM, logs, and metrics. The pull is unification: agent telemetry sits next to your microservices' telemetry in the same UI, the same alerts, the same on-call.

Strengths:
- Enterprise-grade scale, multi-region, certifications.
- LLM Observability product with prompt-level traces, cost tracking, eval workflows.
- Tight integration with Datadog's existing APM, infra monitoring, and security products.
- Built-in dashboards for common LLM frameworks.

Limits:
- SaaS only; data leaves your boundary unless you've negotiated specific arrangements.
- Per-trace pricing can be steep at high QPS; sampling discipline matters.
- Vendor lock-in is real once you adopt Datadog-specific dashboards and monitors.

## 2. Architecture

```mermaid
flowchart LR
    Agent[Agent] -->|DD SDK or OTel| DDA[Datadog Agent]
    DDA --> DD[Datadog Cloud]
    DD --> APM[APM]
    DD --> LLM[LLM Observability]
    DD --> Logs[Logs]
    DD --> Metrics[Metrics]
    DD --> Dash[Dashboards · Notebooks]
    DD --> Mon[Monitors · OnCall]
    classDef k fill:#0e1116,stroke:#3b82f6,color:#fff,rx:6,ry:6;
    class DDA,DD,APM,LLM,Logs,Metrics,Dash,Mon k
```

## 3. Setup

1. Datadog account; LLM Observability enabled.
2. Install Datadog Agent on workload hosts (or use serverless integrations).
3. Instrument the agent — Datadog's `ddtrace` SDK or via OTel.
4. Tag traces with `service`, `env`, `version`, plus agent-specific tags (`agent.id`, `prompt.id`).
5. Build dashboards in Datadog or use the built-in LLM Observability views.
6. Configure monitors with burn-rate alerts; route to Datadog OnCall or PagerDuty.

## 4. Instrumentation

- **Datadog SDK** — `ddtrace` auto-instruments common LLM libs (OpenAI, Anthropic, LangChain, LlamaIndex). Drop-in for standard frameworks.
- **OTel** — supported via OTLP ingestion. Recommended if you want vendor portability.
- **Custom spans** — for agent-specific operations (planner, reducer, sub-agent), wrap with `tracer.trace`.

Tag conventions: Datadog uses `tag:value` style; map your canonical schema attributes to DD tags consistently.

## 5. Dashboards

In-product LLM Observability dashboards include:
- LLM call volume, latency, cost.
- Per-model breakdown.
- Quality signal panels.
- Trace explorer with prompt-level detail.

Plus standard Datadog dashboards for the rest of the agent's infrastructure.

## 6. Best Practices

- **Sample tail-based.** Datadog supports head-based sampling natively; for tail-based, use OTel collector in front.
- **Tag every span with `agent.id`, `agent.version`, `tenant.id`.** These are the only filters that matter.
- **Use service-level objectives (SLOs)** as a first-class Datadog object. Burn-rate alerts come from this.
- **Use Datadog OnCall** if you're already on Datadog — keeps everything in one tool. Otherwise PagerDuty integrates cleanly.
- **Annotate deploys.** Datadog has a deploy-tracking feature; use it on every prompt and model rollout.

## 7. Production Considerations

- **Scale**: handles enterprise volume; the question is cost more than capacity.
- **Cost**: per-trace, per-host, per-log-byte. Manage with sampling and retention policies. LLM Observability volume can dominate APM volume — model carefully.
- **Multi-tenant**: org-level boundary. For strict per-customer separation, DD's enterprise features help; some orgs end up with multiple DD orgs.
- **Compliance**: SOC 2, ISO 27001, HIPAA-ready, FedRAMP options. Region-specific data residency available.
- **Lock-in**: high. Migration off Datadog is a project.

## Common pitfalls

- **No sampling.** LLM volumes pile up faster than people expect; expensive surprise.
- **Datadog-specific tags only.** If you mirror to a portable schema (OTel), migration becomes possible.
- **Auto-instrumentation alone.** Captures HTTP/DB, misses agent-specific structure. Add manual spans.
- **Service tag drift.** `service` is the most-queried attribute; standardize across teams.

## Further reading

- [Tracing](../../observe/tracing/), [Monitoring & Alerting](../../observe/monitoring-and-alerting/).
- Datadog docs: `docs.datadoghq.com`.
