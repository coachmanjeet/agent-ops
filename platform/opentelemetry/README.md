# OpenTelemetry

> The collection standard for traces, logs, and metrics. **Use it regardless of where you store data.** Every other observability tool in this section integrates with OTel; choosing OTel means never having to migrate the agent code when you change backends.

## 1. Overview

OpenTelemetry is a CNCF project providing vendor-neutral SDKs, APIs, and a collector for telemetry data. For agent systems, it has three things going for it:

- **Universal**: every major trace store, metric store, and log store ingests OTel.
- **Stable contract**: the OTel data model is more stable than any vendor's proprietary one.
- **Agent semantic conventions are emerging**: the GenAI semantic-convention working group is converging on standard span / attribute names for LLM calls and agent operations.

What it isn't:
- A trace store. Use Langfuse, Phoenix, LangSmith, Datadog APM, or Tempo behind it.
- A dashboarding tool. Use Grafana or Datadog or vendor UI.
- A magic schema enforcer — discipline still required (see [`../../observe/telemetry-schema.md`](../../observe/telemetry-schema.md)).

## 2. Architecture

```mermaid
flowchart LR
    Agent[Agent runtime] -->|OTel SDK| AppSpans[Spans · Logs · Metrics]
    AppSpans -->|OTLP| Collector[OTel Collector]
    Collector -->|trace exporter| Trace[Langfuse / Phoenix / Tempo / DD]
    Collector -->|log exporter| Log[Loki / Datadog / Splunk]
    Collector -->|metric exporter| Metric[Prometheus / Datadog / Mimir]
    Collector -->|sampling + redaction| Trace
    classDef k fill:#0e1116,stroke:#3b82f6,color:#fff,rx:6,ry:6;
    class Agent,AppSpans,Collector,Trace,Log,Metric k
```

Two patterns:

- **Direct from SDK** — agents emit OTLP straight to a collector. Fastest setup; couples the agent to network availability.
- **Sidecar / agent collector** — agents emit to a local collector; the collector batches, samples, and exports. Recommended at scale; isolates the agent from collector backpressure.

## 3. Setup

At a glance:

1. Pick a language SDK (`opentelemetry-python`, `opentelemetry-js`, `opentelemetry-java`, etc.).
2. Configure the OTLP exporter pointing at a collector endpoint.
3. Set resource attributes — `service.name`, `deployment.environment`.
4. Wire automatic instrumentation for any HTTP / DB libs your agent uses.
5. Add manual spans for agent-specific operations (`agent.plan`, `tool.call`, `llm.completion`, etc.).
6. Run the OTel Collector with the appropriate exporters configured.

## 4. Instrumentation

For agents specifically, wire your SDK to emit the spans defined in [`../../observe/telemetry-schema.md`](../../observe/telemetry-schema.md). Conceptual mapping:

- One `agent.request` span per user-facing run, as the trace root.
- Children: `agent.plan`, `llm.completion`, `tool.call`, `retrieval`, `agent.subagent`, `guardrail.check`, `agent.response`.
- Attribute keys follow OTel conventions and dot-naming.
- Use OTel **baggage** to propagate `agent.session.id`, `agent.tenant.id`, etc. across processes.

Agent semantic conventions in flux: the OTel GenAI semconv project is standardizing names like `gen_ai.request.model`, `gen_ai.usage.input_tokens`. Track its current state and align your schema with it where stable.

## 5. Dashboards

OTel itself doesn't provide dashboards. The exporters do:

- Trace store → its UI (Langfuse, Phoenix, Tempo / Grafana, etc.).
- Metric store → Grafana / Datadog dashboards.
- Log store → Loki / Datadog / Splunk dashboards.

The point of OTel is that **swapping any of these dashboards is a config change**, not a re-instrumentation.

## 6. Best Practices

- **Always use the Collector.** Even at small scale. It gives you one place for sampling, redaction, batching, and routing.
- **Tail-based sampling at the Collector.** Sample errors / high-cost / high-latency at 100%. Sample successes at 1–10%.
- **Resource attributes everywhere.** `service.name`, `service.version`, `deployment.environment` per agent. They power most filtering downstream.
- **Don't put PII on spans.** OTel has no native PII redactor; use a collector-side processor (e.g., the `redaction` processor) plus SDK-level redaction.
- **Cap span attributes.** OTel doesn't enforce a per-span attribute limit by default. Your collector should.
- **Use `Resource` for static info, `Span attribute` for per-call info.** Common newcomer mistake.

## 7. Production Considerations

- **Scale**: the OTel Collector scales horizontally; place collectors close to agents.
- **Cost**: storage cost lives in the downstream backend. OTel itself adds CPU / network — measurable but small at typical agent QPS.
- **Multi-tenant**: tag every span with `tenant.id`. Use a collector-side processor to route per-tenant if you need per-tenant storage.
- **Compliance**: collector-side redaction processor; segregated exporters per data class (operational vs. conversation logs).
- **Lock-in**: practically zero. The whole point.

## Common pitfalls

- **Auto-instrumentation alone.** It captures HTTP and DB calls but knows nothing about LLM calls or tool calls. You still need manual spans for the agent-specific work.
- **Drift between teams' attribute names.** Enforce schema at SDK and Collector.
- **No batching.** Per-span exports overwhelm the network. Use the BatchSpanProcessor.
- **Logs without trace context.** OTel logs SDK supports `trace_id` / `span_id` injection — turn it on.

## Further reading

- [Tracing](../../observe/tracing/) — agent-specific spans.
- [Telemetry Schema](../../observe/telemetry-schema.md) — canonical attributes.
- [Logging](../../observe/logging/) — what belongs in logs vs spans.
- OTel docs: `opentelemetry.io`, GenAI semconv WG.
