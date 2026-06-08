# Playbook — Cost and Latency

> Cost and latency are different problems with overlapping levers. This playbook walks the levers in the order that pays back fastest.

## Step 0 — Establish the baseline

You can't optimize what you don't measure.

- [ ] `agent.llm.cost.usd` reconciles to provider invoice within 2%.
- [ ] `agent.run.duration` p50 / p95 / p99 visible in the dashboard.
- [ ] Cost-per-successful-run on a panel.
- [ ] Latency split by step (planner / LLM / tool / retrieval) visible.

Without these, every change below is a guess.

## Cost levers, in payback order

### 1. Prompt caching (50–90% input tokens)

If your provider supports prompt caching (Anthropic, OpenAI, others), this is the single biggest lever.

- Move static content to the start of the prompt: system instructions, tool descriptions, few-shot examples.
- Mark cacheable boundaries explicitly per the provider's API.
- Track `agent.llm.tokens.cached` as a share of `agent.llm.tokens.input` — watch this number; aim for >70% for steady-state agents.
- A cache invalidation (system prompt change) costs as much as the first uncached run; minimize them.

A common surprise: a 4000-token system prompt that's not cached costs the same on every run. Cached, it costs ~10% as much. Multiply by daily volume.

### 2. Smaller model on easy classes (30–70%)

Most traffic is easy. Don't pay for a flagship model on FAQ-shaped queries.

- Add an intent classifier (see [`multi-agent-routing.md`](multi-agent-routing.md)).
- Route easy classes to a cheaper / faster model.
- Reserve the big model for ambiguous, multi-step, or high-stakes cases.

### 3. Eliminate redundant retrievals (10–30%)

Audit your retrieval calls per run. Common waste:

- Retrieval that runs even when the planner won't use it.
- Multiple retrievals for the same query within a session.
- Retrieving large chunks the model only uses 5% of.

Cache by `query_hash + index + k`. Time-bound the cache by domain — minutes for fast-moving data, days for documentation.

### 4. Conversation history compression (10–30%)

For multi-turn agents, history grows. Without bounds, every turn pays for the full conversation.

- **Sliding window** — keep last N turns verbatim, summarize older.
- **Summary block** — a compact running summary at the top.
- **Lossy entity extraction** — keep facts (`user prefers metric units`); drop chitchat.

### 5. Drop dead tools (5–15%)

Every tool you advertise consumes tokens — even if the agent never picks it.

- Audit `agent.tool.calls.total{tool.name}` weekly.
- Tools picked 0 times in 30 days are candidates for removal or per-route advertisement.
- Tool descriptions can be 100+ tokens each; ten unused tools is real money.

### 6. Few-shot pruning (5–20%)

Few-shot examples are tempting to add and rarely audited.

- Test the prompt with 3 examples vs 8 vs 0.
- Sometimes 3 well-chosen beats 8 mediocre.
- Always re-run eval before pruning.

### 7. Output caps (5–15%)

When the agent doesn't need to be verbose, force it not to be.

- `max_tokens` on output.
- "Reply in ≤ 3 sentences" in the prompt.
- Structured output (JSON) reduces filler text.

## Latency levers, in payback order

### 1. Streaming (no cost, dramatic perceived improvement)

The user's perceived latency is *time-to-first-token*, not *time-to-completion*. For chat interfaces:

- Stream from the LLM end-to-end.
- Render tokens as they arrive.
- Latency feels 80% better even when total time is unchanged.

### 2. Parallel sub-agents / tools (large)

Two independent retrievals shouldn't run sequentially. Two parallel sub-agents finish in `max(t1, t2)` instead of `t1 + t2`.

- Audit your workflow for serial-by-default code.
- Wrap independent steps in concurrent execution.
- Be careful with shared state — concurrency adds bugs.

### 3. Smaller / faster model (large where applicable)

Fastest model that still meets quality wins. The differences are bigger than they used to be — frontier-tier and small-tier latencies can differ 5×.

- Benchmark on *your* eval suite, not generic leaderboards.
- Quality matters more than the leaderboard rank.

### 4. Output reduction (medium)

Less to generate = faster. Same lever as cost #7.

### 5. Pre-warming and co-location (small to medium)

For latency-sensitive paths:

- Co-locate the agent runtime with the LLM provider region.
- Keep connections warm; avoid cold-start penalties on serverless.
- Pre-fetch likely retrievals on session start.

### 6. Cache retrieval (medium for repeat queries)

A cached retrieval is ~0ms. Same as cost lever #3 — the latency benefit is a bonus.

### 7. Reduce planner iterations (medium)

A planner that loops 6 times averages 3× the latency of one that loops 2. Cap planner iterations and watch for off-by-one bugs in completion detection.

## A measured cycle

```mermaid
flowchart LR
    Base[Baseline] --> Pick[Pick lever<br/>biggest gap × cheapest fix]
    Pick --> Change[One change]
    Change --> Eval[Eval delta<br/>cost · latency · quality]
    Eval --> Decide{Wins on target<br/>and no quality regression?}
    Decide -->|yes| Stage[Stage A/B]
    Decide -->|no| Pick
    Stage --> Roll[Gradual rollout]
    Roll --> Watch[Watch dashboards 7 days]
    Watch --> Adopt[Adopt or rollback]
    classDef k fill:#0e1116,stroke:#3b82f6,color:#fff,rx:6,ry:6;
    class Base,Pick,Change,Eval,Decide,Stage,Roll,Watch,Adopt k
```

The trap: cost and latency wins almost always show up immediately on your dashboards, and quality regressions can take days. Watch for at least a week before adopting.

## Cost ceiling per run — the safety lever

Independent of optimization: every agent should have a hard ceiling.

- Per-run cost cap (e.g., $0.50). Above this, abort and return a degraded response.
- Per-tenant daily cap. Above this, escalate or throttle.
- Per-agent.id rate limit. Catches runaway-loop bugs before they're discovered on the bill.

These are not optimization levers — they're survival mechanisms.

## Anti-patterns

- **Single-lever obsession.** Three weeks tuning the prompt while caching would have saved 70% in a day.
- **No reconciliation.** Your derived `cost.usd` drifts from the invoice; nobody notices until budget review.
- **Optimizing offline metrics, not user experience.** Faster total time but worse first-token = worse user experience.
- **Skipping post-rollout watch.** Quality regressions show up after the cost wins.

## Further reading

- [Optimization](../optimization/) — pillar overview.
- [Metrics Catalog](../../observe/metrics-catalog.md) — token / cost / latency metric definitions.
- [Reliability](../../operate/reliability/) — cost ceilings as reliability primitives.
