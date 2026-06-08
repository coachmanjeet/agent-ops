# Agent Metrics Catalog

A reference catalog of named metrics for AgentOps. Names follow OTel-style dot conventions. Pick the subset that matters for your agent; emit them consistently.

The 10-metric **starter set** is bolded.

## Throughput & Errors

| Metric | Type | Unit | Labels | Definition |
|---|---|---|---|---|
| **`agent.runs.total`** | counter | runs | `agent.id`, `version`, `env`, `tenant`, `outcome` | Every agent run completed (success or failure) |
| **`agent.runs.failed`** | counter | runs | `agent.id`, `version`, `error.class` | Runs ending in unrecovered error or timeout |
| `agent.runs.in_flight` | gauge | runs | `agent.id` | Currently executing runs |
| `agent.runs.timeout` | counter | runs | `agent.id` | Runs that hit the hard timeout |
| `agent.runs.blocked` | counter | runs | `agent.id`, `policy.id` | Runs blocked by a guardrail |

## Latency

| Metric | Type | Unit | Labels | Definition |
|---|---|---|---|---|
| **`agent.run.duration`** | histogram | ms | `agent.id`, `version`, `outcome` | End-to-end run duration |
| `agent.plan.duration` | histogram | ms | `agent.id` | Time spent in `agent.plan` spans, summed per run |
| `agent.llm.duration` | histogram | ms | `agent.id`, `model` | Time spent in `llm.completion` spans, per call |
| `agent.tool.duration` | histogram | ms | `agent.id`, `tool.name` | Time per tool call |
| `agent.retrieval.duration` | histogram | ms | `agent.id`, `retrieval.index` | Time per retrieval |
| `agent.response.first_token_ms` | histogram | ms | `agent.id` | Time-to-first-token (streaming) |

## LLM / Tokens / Cost

| Metric | Type | Unit | Labels | Definition |
|---|---|---|---|---|
| **`agent.llm.calls.total`** | counter | calls | `agent.id`, `model`, `provider` | LLM calls made |
| `agent.llm.calls.failed` | counter | calls | `agent.id`, `model`, `error.class` | LLM calls that errored or were rate-limited |
| **`agent.llm.tokens.input`** | counter | tokens | `agent.id`, `model` | Input tokens consumed |
| **`agent.llm.tokens.output`** | counter | tokens | `agent.id`, `model` | Output tokens generated |
| `agent.llm.tokens.cached` | counter | tokens | `agent.id`, `model` | Input tokens served from prompt cache |
| **`agent.llm.cost.usd`** | counter | USD | `agent.id`, `model`, `tenant` | Computed cost |
| `agent.llm.finish_reason` | counter | events | `agent.id`, `reason` | Distribution of finish_reason |

## Tools

| Metric | Type | Unit | Labels | Definition |
|---|---|---|---|---|
| **`agent.tool.calls.total`** | counter | calls | `agent.id`, `tool.name` | Tool invocations |
| **`agent.tool.errors.total`** | counter | errors | `agent.id`, `tool.name`, `error.class` | Tool errors and timeouts |
| `agent.tool.latency` | histogram | ms | `agent.id`, `tool.name` | Tool call duration |
| `agent.tool.retry.total` | counter | retries | `agent.id`, `tool.name` | Retries attempted |

## Retrieval / RAG

| Metric | Type | Unit | Labels | Definition |
|---|---|---|---|---|
| `agent.retrieval.queries.total` | counter | queries | `agent.id`, `index` | Retrieval lookups |
| `agent.retrieval.miss.total` | counter | queries | `agent.id`, `index` | Lookups returning zero hits |
| `agent.retrieval.hit_count` | histogram | docs | `agent.id`, `index` | Documents returned per query |
| `agent.retrieval.rerank.applied` | counter | events | `agent.id` | Re-rank invocations |
| `agent.retrieval.cache.hit` | counter | events | `agent.id`, `index` | Retrieval-cache hits |

## Quality (online)

| Metric | Type | Unit | Labels | Definition |
|---|---|---|---|---|
| **`agent.quality.signal`** | counter | events | `agent.id`, `version`, `signal`, `source` | Online quality signal — `thumbs_up`/`down`/`resolved`/`escalated`/`abandoned`; `source` ∈ `user`, `llm_judge`, `outcome` |
| `agent.quality.score` | histogram | score (0–1) | `agent.id`, `version`, `judge` | Numeric quality score (LLM-judge or evaluator) |
| `agent.eval.production_pass_rate` | gauge | ratio (0–1) | `agent.id`, `version`, `suite` | Production-trace eval pass rate |

## Sub-agents / Workflow shape

| Metric | Type | Unit | Labels | Definition |
|---|---|---|---|---|
| `agent.subagent.calls.total` | counter | calls | `agent.id`, `subagent.id` | Sub-agent invocations |
| `agent.subagent.depth.max` | histogram | depth | `agent.id` | Maximum sub-agent depth observed per run |
| `agent.workflow.steps` | histogram | steps | `agent.id` | Steps per run (planner iterations) |

## Guardrails / Safety

| Metric | Type | Unit | Labels | Definition |
|---|---|---|---|---|
| `agent.guardrail.checks.total` | counter | checks | `agent.id`, `policy.id`, `stage` | Guardrail evaluations |
| `agent.guardrail.blocked.total` | counter | events | `agent.id`, `policy.id` | Blocks |
| `agent.guardrail.rewrites.total` | counter | events | `agent.id`, `policy.id` | Rewrites |
| `agent.guardrail.flagged.total` | counter | events | `agent.id`, `policy.id` | Soft flags |

## Saturation / External dependencies

| Metric | Type | Unit | Labels | Definition |
|---|---|---|---|---|
| `agent.llm.queue.depth` | gauge | requests | `provider`, `model` | In-flight LLM calls |
| `agent.llm.rate_limit.backoff_ms` | histogram | ms | `provider`, `model` | Backoff time after a 429 |
| `agent.dependency.error_rate` | gauge | ratio | `dependency` | Rolling error rate of an external dependency |

## Drift indicators (computed from above; surface in dashboards/eval)

| Indicator | Source metrics | Why it matters |
|---|---|---|
| Tokens-per-run trend | `tokens.input + tokens.output` ÷ `runs.total` | Rising = prompt drift, history bloat, retrieval growth |
| Tool-calls-per-run trend | `tool.calls.total` ÷ `runs.total` | Rising = planner inefficiency, looping |
| Sub-agent-depth distribution | `subagent.depth.max` histogram | Right-tail growth = unbounded fan-out |
| Cache-hit ratio | `tokens.cached` ÷ `tokens.input` | Falling = cache invalidation; expensive |
| Cost-per-success | `cost.usd` ÷ (`runs.total - runs.failed`) | Unit economics |
| Quality-by-version delta | `quality.signal{up}` per `version` | Regression detector |

## Naming and unit rules

- **All durations** in milliseconds, suffix `.duration` or `.latency`.
- **All sizes** in tokens or bytes, never both at once for the same metric.
- **All money** in `USD`, even if you bill in another currency — convert downstream.
- **All ratios** as a 0–1 gauge with `.ratio` suffix, not as a percentage.
- **All counters** are monotonic — emit `.total` suffix to be explicit.
- **All histograms** suffix `.duration`, `.latency`, `.count`, or `.score`.

## When to add a new metric

Ask three questions before adding one:

1. **Is there a question this answers that no existing metric does?** If no, don't add it.
2. **Is the cardinality bounded?** If labels can grow without limit, redesign or use a histogram instead.
3. **Will somebody alert or chart on it?** If neither, skip — it's noise.

A small, used catalog beats a big, ignored one.
