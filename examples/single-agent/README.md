# Example — Single-Agent System

A single agent with tools and optional retrieval. The simplest production shape; start here when designing a new agent.

## Problem statement

A user-facing assistant answers questions and takes a small set of actions on the user's behalf. Examples: an internal documentation assistant, a developer-tooling agent, a simple customer-facing chat.

Constraints:
- Latency-sensitive: chat-shaped UX expects sub-2s first-token.
- Cost-sensitive: high QPS at low margin.
- Trust-sensitive: agent's actions affect user state.

## System diagram

```mermaid
flowchart LR
    User[User] --> Guard1[Input guardrail]
    Guard1 --> Loop[Agent loop<br/>plan · LLM · tool · plan ...]
    Loop --> Tool1[Tool: lookup]
    Loop --> Tool2[Tool: action]
    Loop --> Retr[Optional retrieval]
    Loop --> Guard2[Output guardrail]
    Guard2 --> Resp[Response]
    Loop -.OTel.-> Trace[(Trace store)]
    Loop -.metrics.-> Met[(Metrics)]
    classDef k fill:#0e1116,stroke:#3b82f6,color:#fff,rx:6,ry:6;
    class Guard1,Loop,Tool1,Tool2,Retr,Guard2,Trace,Met k
```

## Telemetry plan

Spans (per [`../../observe/telemetry-schema.md`](../../observe/telemetry-schema.md)):
- `agent.request` (root)
- `guardrail.check` (input + output)
- `agent.plan` per planner step
- `llm.completion` per model call
- `tool.call` per tool invocation
- `retrieval` if RAG is used
- `agent.response`

Run-level attributes: `agent.id`, `agent.version`, `agent.session.id`, `agent.user.id`, `agent.tenant.id`.

Metrics (starter set from [`../../observe/metrics-catalog.md`](../../observe/metrics-catalog.md)):
- Throughput / errors: `agent.runs.total`, `agent.runs.failed`.
- Latency: `agent.run.duration`, `agent.response.first_token_ms`.
- Cost: `agent.llm.tokens.input/output/cached`, `agent.llm.cost.usd`.
- Tools: `agent.tool.calls.total`, `agent.tool.errors.total`.
- Quality: `agent.quality.signal`.

Capture conversation logs by reference (not inline) with redaction.

## Monitoring & alerting plan

SLOs:
- Availability: 99% over 30 days.
- Latency: p95 `agent.run.duration` < 5s.
- Latency: p95 `agent.response.first_token_ms` < 1s.
- Quality: ≥ 90% non-negative quality signal over 30 days.
- Cost: cost-per-successful-run ≤ $0.02 (set per your unit economics).

Alerts:
- Burn-rate alert on availability and latency SLOs.
- Threshold alert on per-run cost > $0.50 (catches runaway).
- Per-tool error-rate alert > 1% sustained for 10 minutes.
- Quality regression alert: thumbs_up rate -5pp vs 7d baseline.

Dashboards: Agent Health, Cost, Quality (see [`../../observe/dashboards/`](../../observe/dashboards/)).

## Optimization strategy

Order of leverage:
1. **Prompt caching.** Move all static content to the start of the prompt; aim for >70% cache hit ratio.
2. **Streaming.** Time-to-first-token is the user's perceived latency.
3. **Smaller model on easy classes** if traffic shape supports an intent classifier.
4. **Tool description sharpening** if logs show wrong-tool selection.
5. **RAG re-ranker** if retrieval is a quality bottleneck.

See [`../../improve/playbooks/`](../../improve/playbooks/).

## Reliability strategy

Mandatory:
- Hard timeout per run (default 30s).
- Per-run cost ceiling (default $0.50).
- Idempotency keys on every mutating tool.
- Retry with exponential backoff + jitter on transient tool / LLM errors.
- Fallback model configured (e.g., Anthropic if primary is OpenAI).
- Loop detection: same tool + args > 3 times → abort.
- Input + output guardrails with audit log.

Recommended:
- Circuit breaker per dependency.
- Bulkhead per tenant if multi-tenant.

## Reference platforms

- [`opentelemetry/`](../../platform/opentelemetry/) for instrumentation.
- [`langfuse/`](../../platform/langfuse/) or [`langsmith/`](../../platform/langsmith/) or [`arize-phoenix/`](../../platform/arize-phoenix/) for traces.
- [`grafana/`](../../platform/grafana/) or [`datadog/`](../../platform/datadog/) for dashboards / alerts.

## Common pitfalls

- No streaming → users perceive a fast agent as slow.
- No cost ceiling → one runaway costs $$.
- Output guardrails too aggressive → over-blocking, user trust erodes.
- Single LLM provider → one vendor outage = full outage.
