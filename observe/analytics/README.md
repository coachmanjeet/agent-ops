# Analytics

> Dashboards and alerts answer *what's wrong now*. Analytics answers *what's true over time, sliced by the dimensions of the business.*

## Four core analytical questions

Every agent platform should be able to answer these on a moment's notice.

### 1. Cost analytics — where is the money going?

- Cost per **run**, by `agent.id` and `agent.version`.
- Cost per **successful run** (cost ÷ successful runs).
- Cost per **session** (multi-turn).
- Cost per **user** and per **tenant** (for chargeback or pricing decisions).
- Cost split by **token direction**: input / output / cached.
- Cost trend by **model** — track migration to cheaper or faster models.
- **Cache-hit ratio** trend (cached input tokens / total input tokens).

Common surprise: "the support agent costs 4× what we thought" because of long system prompts uncached on every turn. Cache-hit ratio surfaces this in a number.

### 2. Latency analytics — where is the time going?

- p50 / p95 / p99 end-to-end latency, by `agent.id` and `agent.version`.
- **Per-step contribution**: planner, LLM, tool, retrieval, guardrail. Stacked over time.
- **Top slow tools** — `tool.name` × p95 duration.
- **Time-to-first-token** vs **time-to-completion** — for streaming agents the first matters more.
- Latency by **session turn number** — does conversation history balloon prompts and slow things down?

### 3. Quality analytics — is the agent getting better or worse?

- Online quality signal trend (thumbs / resolution / escalation), by `agent.version`.
- LLM-as-judge score distribution, weekly.
- **Failure-mode taxonomy**: which error classes are growing? Which are shrinking?
- **Prompt-version A/B comparison**: when two versions run in parallel, what's the quality delta?
- **Quality by tenant** — global quality can hide a single bad-experience tenant.

### 4. Token & RAG analytics — where is the agent doing extra work?

- Tokens per run, weekly trend (rising = drift).
- Tool calls per run, weekly trend.
- Sub-agent depth distribution.
- RAG retrieval **miss rate** (queries with zero useful documents).
- RAG **document hit distribution** — are 5% of documents serving 95% of queries? (re-rank or prune.)

## Cohorting and slicing

The same metric, sliced different ways, tells different stories. The dimensions you should be able to slice every metric by:

- `agent.id`, `agent.version` — which agent, which release
- `tenant.id`, `user.cohort` — which customer, which user segment
- `prompt.id`, `prompt.version` — which prompt
- `model` — which LLM
- `tool.name` — which tool (for tool-specific analytics)
- `time` — hour, day, week, release window

Rule of thumb: every metric in [`../metrics-catalog.md`](../metrics-catalog.md) should be sliceable by all of the above except `user.cohort` (which is usually a join, not a label).

## Where analytics lives

```mermaid
flowchart LR
    Spans[Trace store] -->|export| DW[Data warehouse<br/>Snowflake · BigQuery · Databricks]
    Logs[Log store] -->|export| DW
    Metrics[Metrics store] -->|export| DW
    Feedback[Feedback store] --> DW
    Eval[Eval results] --> DW
    DW --> BI[BI tool<br/>Looker · Tableau · Hex · Mode]
    DW --> Note[Notebooks]
    DW --> Self[Self-serve catalog]
    classDef st fill:#0e1116,stroke:#3b82f6,color:#fff,rx:6,ry:6;
    class DW,BI st
```

Treat the warehouse as the single source of truth for *answer questions* (BI). Real-time monitoring stays in the metrics store. Trying to do real-time monitoring from a warehouse is slow and expensive; trying to do BI from a metrics store is impossible.

## A modeled-data layer beats raw events

Don't ship raw spans to BI users. Build a small dimensional model:

| Table | Grain | Key columns |
|---|---|---|
| `fact_agent_runs` | One row per agent run | `run_id`, `session_id`, `user_id`, `agent_id`, `agent_version`, `start_ts`, `duration_ms`, `tokens_input`, `tokens_output`, `cost_usd`, `outcome`, `quality_signal` |
| `fact_llm_calls` | One row per LLM call | `call_id`, `run_id`, `model`, `prompt_id`, `tokens_input`, `tokens_output`, `tokens_cached`, `cost_usd`, `latency_ms`, `finish_reason` |
| `fact_tool_calls` | One row per tool call | `call_id`, `run_id`, `tool_name`, `latency_ms`, `outcome`, `error_class` |
| `fact_feedback` | One row per feedback event | `feedback_id`, `run_id`, `session_id`, `signal`, `source`, `ts`, `notes_ref` |
| `dim_agent` | One row per agent.version | `agent_id`, `agent_version`, `released_ts`, `prompt_ids`, `model`, `tools` |
| `dim_tenant` | One row per tenant | `tenant_id`, `tier`, `region`, `signed_up_ts` |

Materialize these incrementally — every analytics question becomes a 20-line SQL query instead of a 200-line span aggregation.

## Useful queries

A small library worth keeping at hand. Pseudocode against the model above.

**Cost per successful run, by version, last 7 days:**
```sql
SELECT agent_version,
       SUM(cost_usd) FILTER (WHERE outcome = 'ok') /
       NULLIF(COUNT(*) FILTER (WHERE outcome = 'ok'), 0) AS cost_per_success
FROM fact_agent_runs
WHERE start_ts >= now() - interval '7 days'
GROUP BY agent_version
ORDER BY agent_version DESC;
```

**Quality by tenant, last 7 days vs trailing 7 days:**
```sql
WITH win AS (
  SELECT tenant_id,
         AVG((quality_signal = 'thumbs_up')::int) AS up_rate,
         CASE WHEN start_ts >= now() - interval '7 days' THEN 'recent' ELSE 'prior' END AS bucket
  FROM fact_agent_runs r
  JOIN fact_feedback USING (run_id)
  WHERE start_ts >= now() - interval '14 days'
  GROUP BY tenant_id, bucket
)
SELECT tenant_id,
       MAX(up_rate) FILTER (WHERE bucket = 'recent') AS up_rate_recent,
       MAX(up_rate) FILTER (WHERE bucket = 'prior')  AS up_rate_prior
FROM win
GROUP BY tenant_id
HAVING MAX(up_rate) FILTER (WHERE bucket = 'recent') < MAX(up_rate) FILTER (WHERE bucket = 'prior') - 0.05;
```

**Top 10 most expensive prompts:**
```sql
SELECT prompt_id, SUM(cost_usd) AS spend
FROM fact_llm_calls
WHERE start_ts >= now() - interval '24 hours'
GROUP BY prompt_id
ORDER BY spend DESC
LIMIT 10;
```

## Anti-patterns

- **BI tools pointed straight at the trace store.** Slow, expensive, fragile. Use a warehouse.
- **Wide flat events.** Build proper fact/dim tables.
- **Untimed dashboards.** Every analytical chart needs a time window selector.
- **Quality measured only offline.** Online quality signal goes in the warehouse, joined to runs.

## Further reading

- [Metrics](../metrics/) — what to emit.
- [Metrics Catalog](../metrics-catalog.md) — the full reference.
- [Continuous Learning](../../improve/continuous-learning/) — analytics → eval → release.
