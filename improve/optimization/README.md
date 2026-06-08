# Optimization

> Optimization is the ongoing work of making the agent better at its job. The dimensions you tune — prompt, workflow, model, retrieval, routing — are independent. Confusing them is how teams stall.

## The five dimensions

```mermaid
mindmap
  root((Optimization))
    Prompt
      System prompt
      Few-shot examples
      Instruction structure
      Output schema
    Workflow
      Step ordering
      Branch design
      Retry / backoff policy
      Sub-agent decomposition
    Model
      Which model
      When to switch
      Routing per request class
      Caching
    Retrieval
      Index choice
      Top-K
      Re-ranking
      Chunking strategy
    Routing
      Tier by intent
      Tier by tenant SLO
      Fallback chains
```

Treat each as its own optimization track. Mixing them in one experiment makes it impossible to attribute the win.

## Choose the right lever for the bottleneck

| Symptom (from the dashboards) | Most likely lever |
|---|---|
| Wrong answers, but tool / retrieval looks fine | **Prompt** |
| Right answer, too slow | **Workflow** (parallelism) or **Model** (smaller / faster) |
| Right answer, too expensive | **Caching**, **Model routing**, **Workflow** (fewer LLM calls) |
| Right facts not in context | **Retrieval** (top-K, re-rank, chunking) |
| Different agent versions wildly different | **Workflow** stability |
| Spike on a specific tenant | **Routing** (tenant-tier prompt or model) |
| Sub-agent fan-out blew up | **Workflow** (caps, structured planner) |

The dashboard tells you which lever. The playbook tells you how. See [`../playbooks/`](../playbooks/).

## The optimization loop, one cycle

```mermaid
flowchart LR
    Hyp[Hypothesis<br/>'cache reduces cost 30%'] --> Eval0[Baseline eval]
    Eval0 --> Change[Change<br/>small · isolated]
    Change --> Eval1[Eval delta]
    Eval1 -->|win, no regression| Stage[Staging A/B]
    Eval1 -->|loss| Discard[Discard or refine]
    Stage --> Prod[Gradual rollout 5% → 50% → 100%]
    Prod --> Decide{Decide}
    Decide -->|win| Adopt[Adopt]
    Decide -->|regression| Roll[Roll back]
    classDef ph fill:#0e1116,stroke:#3b82f6,color:#fff,rx:6,ry:6;
    class Hyp,Eval0,Change,Eval1,Stage,Prod,Decide,Adopt,Roll,Discard ph
```

Each step is non-skippable for non-trivial changes:

- **Hypothesis stated as a measurable.** Not "make it better" — "cut tokens-per-run by 25% with no quality regression."
- **Baseline eval pinned.** The same eval suite, run today, becomes the reference.
- **Change is isolated.** One dimension, one variable.
- **Eval delta computed.** Quality, cost, latency — at minimum.
- **Staging A/B.** Real traffic, not just eval data.
- **Gradual rollout.** Start at 5%; halt on regression.

## Cost optimization — the highest-ROI dimension

Cost optimizations rarely hurt quality and almost always pay back fast.

| Lever | Typical savings | Notes |
|---|---|---|
| **Prompt caching** | 50–90% on input tokens | If supported by the provider; the single biggest lever |
| **Smaller model on easy classes** | 30–70% | Route by intent classifier; use big model on hard cases |
| **Drop redundant retrievals** | 10–30% | Audit per-step retrievals; cache where queries repeat |
| **Compress conversation history** | 10–30% | Summarize older turns; bound context window |
| **Eliminate dead tools** | 5–15% | Tools advertised but rarely picked still consume tokens |
| **Smaller few-shot sets** | 5–20% | Test if the same quality holds with 3 examples instead of 8 |

Run all six audits in your first cost cycle. See [`../playbooks/cost-and-latency.md`](../playbooks/cost-and-latency.md).

## Latency optimization

Latency is the user's experience. Cost is the company's.

| Lever | Effect |
|---|---|
| **Streaming** | First token arrives in 200–500ms instead of 3s; the same total time, but the perceived experience is dramatically better |
| **Parallel sub-agents / tools** | Reduces total when independent steps fan out |
| **Smaller / faster model** | Effective on simple intents |
| **Reduce token output** | Force shorter responses where appropriate |
| **Pre-warm**, **co-locate** | Reduce network and cold-start time |
| **Cache retrieval** | Skip the vector lookup on repeat queries |

## Model routing

A single model is rarely the right answer at scale. Route by:

- **Intent class** — small model for FAQ, big model for ambiguous cases.
- **Tenant tier** — premium tenants get the bigger / faster model.
- **Cost ceiling** — fall back to a cheaper model if the run has already crossed a token threshold.
- **Quality gate** — if a small model's confidence is low, escalate to a bigger one.

A practical pattern: **classifier → router → executor**. Tiny classifier picks intent; router maps intent to a model and prompt; executor runs the call. Costs almost nothing to add; pays for itself fast.

## Workflow optimization

Workflow changes are the most powerful and the most dangerous. Patterns that pay back:

- **Parallel-where-possible.** Independent retrievals or tool calls run concurrently.
- **Bounded planner loops.** A hard cap on planner iterations prevents runaway.
- **Structured outputs everywhere.** JSON schemas instead of free-text parsing.
- **Sub-agent decomposition only when needed.** A single call is cheaper than an orchestrator that spawns three sub-calls.
- **Idempotent tool calls.** Allows safe retry; prevents double-charging downstream systems.

## Prompt optimization

The most over-attempted, often without measurement.

Quick wins:

- **Move repeated instructions to the system prompt** — improves cache hit ratio.
- **Compress task description** — fewer tokens, often clearer.
- **Use structured output formats.** XML / JSON tags reduce parsing errors.
- **Remove conflicting instructions.** "Be detailed" + "be concise" produces inconsistency.
- **Pin few-shots.** Use a fixed, vetted set rather than dynamically retrieved.

The detailed playbook: [`../playbooks/prompt-optimization.md`](../playbooks/prompt-optimization.md).

## Retrieval / RAG optimization

When retrieval is the bottleneck, the order of leverage usually goes:

1. **Re-ranker** — biggest single quality lever.
2. **Top-K tuning** — too low misses relevant; too high adds noise and cost.
3. **Chunking strategy** — overlapping windows, parent-document expansion.
4. **Index hygiene** — remove dead documents, dedupe near-duplicates.
5. **Hybrid search** — BM25 + dense recovers tail-recall.

See [`../playbooks/rag-optimization.md`](../playbooks/rag-optimization.md).

## Anti-patterns

- **Optimization without baseline.** "It feels faster" is not a result.
- **Multi-variable change.** Two prompts, two models, one rollout. Now you can't attribute.
- **Optimizing the judge.** Goodhart's law — when a measure becomes a target, it ceases to be a good measure.
- **Skipping staging A/B.** Eval suite passes ≠ production passes.
- **No rollback plan.** Every release should ship with the previous version still live behind a flag.

## Further reading

- [Playbooks](../playbooks/) — applied recipes per dimension.
- [Self-Improving Systems](../self-improving-systems/) — automating the loop.
- [Continuous Learning](../continuous-learning/) — feeding production data back in.
