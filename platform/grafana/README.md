# Grafana

> The open-source dashboard layer. Grafana itself is vendor-neutral — pair it with Prometheus / Mimir for metrics, Loki for logs, Tempo for traces, and (optionally) any agent-native trace store side-by-side.

## 1. Overview

Grafana is the dashboarding tool of choice in OSS observability stacks. For agents, the value is unification: same dashboard surfaces metrics from Prometheus, traces from Tempo, logs from Loki, and (with custom data sources) data from agent-specific stores.

Strengths:
- Vendor-neutral; runs on any backend.
- Rich panel library; mature alerting; on-call rotation product.
- Open source; SaaS option (Grafana Cloud) available.

Limits:
- You bring the data — Grafana doesn't ingest, it visualizes.
- Less LLM-specific tooling than agent-native trace stores; pair with one.

## 2. Architecture

```mermaid
flowchart LR
    Agent[Agent] -->|OTel| Coll[OTel Collector]
    Coll --> Prom[Prometheus / Mimir]
    Coll --> Loki[Loki]
    Coll --> Tempo[Tempo]
    Coll --> AS[Agent-native trace store<br/>Langfuse / Phoenix / LangSmith]
    Prom --> Grafana[Grafana]
    Loki --> Grafana
    Tempo --> Grafana
    AS -.optional data source.-> Grafana
    Grafana --> Alert[Alerting + OnCall]
    classDef k fill:#0e1116,stroke:#3b82f6,color:#fff,rx:6,ry:6;
    class Coll,Prom,Loki,Tempo,AS,Grafana,Alert k
```

## 3. Setup

1. Provision Grafana (Docker, Helm chart, or Grafana Cloud).
2. Provision Prometheus / Mimir, Loki, Tempo (or vendor equivalents).
3. Add data sources in Grafana for each backend.
4. Build the four core dashboards from [`../../observe/dashboards/`](../../observe/dashboards/) — Health, Cost, Quality, Drift.
5. Configure Alerting rules and notification channels (PagerDuty, Slack, OnCall).
6. (Optional) Add the agent-native trace store as a custom data source to surface trace links inline.

## 4. Instrumentation

Grafana doesn't instrument; its data sources do. The agent emits OTel; the collector routes; the backends ingest. Grafana queries.

Useful conventions:
- Standard label set across all metrics: `agent_id`, `agent_version`, `environment`, `tenant_id`, `model`, `tool_name`.
- Trace-to-logs correlation enabled — clicking a span jumps to logs with the same `trace_id`.
- Trace-to-metrics correlation enabled — exemplars on histograms link to specific traces.

## 5. Dashboards

Grafana excels at the dashboard layer. Replicate the four core dashboards in [`../../observe/dashboards/`](../../observe/dashboards/):

- **Agent Health** — Prometheus rate/error/duration panels + Tempo trace-search panel.
- **Cost** — Prometheus token / cost panels.
- **Quality** — Prometheus quality-signal counter + Tempo links to specific traces.
- **Drift** — Prometheus weekly trend panels.

For agent-native context (trace tree visualization, prompt versions), pair with Langfuse / Phoenix / LangSmith — Grafana's tracing UI is good but agent-native UIs are better for LLM-shaped traces.

## 6. Best Practices

- **One stack, many tenants.** Use Grafana folder + permission model rather than running multiple Grafana instances.
- **Annotate releases.** Use Grafana annotations to mark every prompt / model deploy on key dashboards.
- **Burn-rate alerts in Grafana Alerting.** Match the SLO design from [`../../observe/monitoring-and-alerting/`](../../observe/monitoring-and-alerting/).
- **Pin the on-call dashboard** as the default landing for the on-call's user.
- **Provision dashboards as code.** JSON / YAML in git, deployed via Grafana provisioning. Hand-built dashboards rot.

## 7. Production Considerations

- **Scale**: Grafana itself is light; the heavy lifting is in the backends.
- **Cost**: OSS Grafana is free; backends cost real money. Grafana Cloud is per-active-user + ingest.
- **Multi-tenant**: Folder + Team + Org model. For strict isolation, consider Grafana Enterprise or per-tenant deployments.
- **Compliance**: SOC 2 (Cloud); self-host gives you full control.
- **Lock-in**: low. Dashboards are JSON; portable.

## Common pitfalls

- **Hand-built dashboards.** Provision via code.
- **No trace-to-logs / trace-to-metrics linking.** Configure these — the cross-store navigation is the killer feature.
- **Ignoring Grafana Alerting; using vendor-specific alerts.** Centralize on Grafana when possible.
- **Grafana as the only tool.** Pair with an agent-native trace store for prompt / dataset / eval workflows.

## Further reading

- [Dashboards](../../observe/dashboards/), [Monitoring & Alerting](../../observe/monitoring-and-alerting/).
- Grafana docs: `grafana.com/docs`.
