# Metrics

> Metrics are the heartbeat of the system. They're cheap to emit, fast to aggregate, and what alerts fire on.

## Three classic frames, adapted for agents

You'll see three traditional metric frames in SRE literature. All three apply to agents — with adaptations.

### RED (Request, Errors, Duration)

For request-driven services. For agents, it becomes:

| Letter | Traditional | Agent adaptation |
|---|---|---|
| **R** — Rate | Requests / second | Agent runs / second |
| **E** — Errors | HTTP 5xx ratio | **Failure rate** — runs ending in error, hard timeout, or guardrail-block |
| **D** — Duration | p50, p95, p99 latency | p50, p95, p99 **end-to-end** latency, plus per-step (planner, LLM, tool, retrieval) |

### USE (Utilization, Saturation, Errors)

For resource-bound systems. For agents, the resources are non-traditional:

| Letter | Agent resource |
|---|---|
| **U** — Utilization | LLM tokens / minute against your provider quota; tool API quota; vector index QPS |
| **S** — Saturation | Queue depth in front of LLM calls; rate-limit retry backoff time |
| **E** — Errors | Provider throttling, vector-DB timeouts, tool 5xx rates |

### Quality (Agent-specific, doesn't fit traditional frames)

The signals that say *the agent did its job well*. Not in RED or USE. See the [Metrics Catalog](../metrics-catalog.md) — section "Quality" for the full list.

## The starter set: 10 metrics every agent should emit

If you're starting from scratch, instrument these first. Names follow OTel-style dot conventions.

| # | Metric | Type | Use it to answer |
|---|---|---|---|
| 1 | `agent.runs.total` | counter | Is traffic moving as expected? |
| 2 | `agent.runs.failed` | counter | What's the failure rate? |
| 3 | `agent.run.duration` | histogram | How long do runs take? (p50/p95/p99) |
| 4 | `agent.llm.calls.total` | counter | How many LLM calls per run? Drift indicator. |
| 5 | `agent.llm.tokens.input` | counter | Input token spend. |
| 6 | `agent.llm.tokens.output` | counter | Output token spend. |
| 7 | `agent.llm.cost.usd` | counter | Dollar cost. |
| 8 | `agent.tool.calls.total` | counter, by tool | Which tools are hot? |
| 9 | `agent.tool.errors.total` | counter, by tool | Which tools are unreliable? |
| 10 | `agent.quality.signal` | counter, by verdict | Online quality (thumbs_up / thumbs_down / escalated / resolved) |

> The full catalog of 40+ metrics — including drift, RAG quality, guardrail action, sub-agent depth, and per-tenant cost — is in [`../metrics-catalog.md`](../metrics-catalog.md).

## Labels (cardinality is the silent killer)

Metrics live and die by their label set.

**High-value labels (always emit):**

- `agent.id` — bounded by deployed agents
- `agent.version` — bounded by releases
- `environment` — `prod` / `staging` / `dev`
- `tenant.id` — bounded by paying customers (if multi-tenant)
- `model` — bounded by deployed models
- `tool.name` — bounded by registered tools

**High-cost labels (avoid or sample):**

- `user.id` — unbounded; use a histogram of "users with >N errors" instead
- `prompt.id` — fine if you have a prompt registry; bad if it's a hash of raw text
- `session.id` — unbounded; use only on short-TTL exemplars
- `error.message` — group into error classes; never emit the raw string

A useful rule: every metric with cardinality > 1000 should be questioned, > 10000 should be redesigned.

## Histograms vs gauges vs counters

For agent metrics, default like this:

| Pattern | Type | Why |
|---|---|---|
| Run latency, LLM call latency | **Histogram** with p50/p95/p99 | Distributions matter — averages hide tails |
| Token counts, cost | **Counter** (and `rate()` it) | Monotonically increasing; aggregate at query time |
| Concurrent active runs | **Gauge** | Snapshot of in-flight state |
| Quality verdicts | **Counter**, by verdict | Aggregate to compute rate |
| Queue depth (in front of LLM provider) | **Gauge** | Snapshot of saturation |

## Sampling and aggregation

Metrics are pre-aggregated — that's the point. But the agent's runtime can still drown a metrics backend if every single span emits a histogram observation.

- Aggregate **inside** the agent process before pushing. The OTel SDK does this for you when configured correctly.
- For **per-run** values that you want as exemplars (specific trace IDs attached to high-percentile observations), use OTel exemplars — most modern backends support them.
- For derived metrics (e.g., success rate), prefer pre-computing at the agent. Don't compute in the dashboard query.

## Computing dollar cost

Token counts come for free from most LLM providers. Dollars don't.

A practical pattern:

1. Maintain a **price table** keyed by `(model_id, dimension)` — input, output, cached, image, audio.
2. Update it on every provider price change. Bake the table into a small library used by every agent.
3. The agent emits raw token counts. A streaming pipeline (or the OTel collector) joins on the price table and emits `agent.llm.cost.usd` as a derived counter.
4. **Validate** — once a month, reconcile your derived cost against the provider's actual invoice. Drift > 2% is a bug.

## Anti-patterns

- **Computing rate in the dashboard.** Slow queries, expensive backends. Emit the rate or use `rate()`/`irate()` over a counter.
- **A label per error message.** Cardinality explosion. Group errors into named classes.
- **Average latency only.** Averages hide tail latency. Histograms always.
- **No `agent.version` label.** You can't compare a regression across releases.
- **Cost as a separate dashboard.** Cost belongs next to latency on the same panel.

## Further reading

- [Metrics Catalog](../metrics-catalog.md) — the full 40+ metric reference.
- [Dashboards](../dashboards/) — putting these metrics in front of people.
- [Monitoring & Alerting](../monitoring-and-alerting/) — alert design.
- [Telemetry Schema](../telemetry-schema.md) — canonical names and units.
