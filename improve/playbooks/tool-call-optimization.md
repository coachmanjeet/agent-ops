# Playbook — Tool Call Optimization

> Tools are the agent's hands. When tool selection, parameter quality, or tool reliability is the bottleneck, the agent fails users — even with a perfect prompt.

## Diagnose first

Pull the last 7 days from your dashboards:

- `agent.tool.errors.total{tool.name}` — which tools fail most?
- `agent.tool.latency{tool.name}` p95 — which tools are slow?
- Tool-call distribution per `agent.id` — are some tools never picked? Are some picked too often?
- Per-failure-trace inspection — does the planner pick the wrong tool? Right tool, wrong params? Right call, but the tool itself is broken?

The diagnosis dictates the lever.

## The five tool-related failure modes

| Failure mode | Lever |
|---|---|
| Wrong tool selected | Tool description, fewer alternatives, intent classifier |
| Right tool, wrong arguments | Stronger argument schemas, examples in tool description |
| Tool fails (5xx, timeout) | Wrap with retry, add fallback, fix the tool |
| Tool too slow | Async / streaming tool, parallelize, cache result |
| Too many tool calls | Workflow restructure, batch operations, planner caps |

## Fix: wrong tool selected

**Symptom:** logs show the planner picking `tool A` when `tool B` is the right one.

- **Sharpen tool descriptions.** A tool description is a prompt. Make it specific: when to use, when *not* to use, distinguishing it from siblings.
- **Reduce overlap.** Two tools with overlapping responsibilities will get confused. Merge or rename.
- **Add an intent classifier upstream.** A small classifier picks the tool family; the planner only sees relevant tools.
- **Few-shot tool selection.** Include 2–3 examples of tool selection in the system prompt.

## Fix: right tool, wrong arguments

**Symptom:** the planner picked the right tool but called it with bad parameters.

- **Use a strict argument schema.** Provider-side function calling with a typed JSON schema catches half of these at the model.
- **Document defaults in the schema description, not the prompt.** Schema descriptions ride with every call; prompt instructions can drift.
- **Validate before the tool runs.** A pre-call validator can reject a malformed call without paying for the downstream API.
- **Capture argument hashes**, not raw arguments, on the span. Cluster failures by hash to find common bad-argument patterns.

## Fix: tool failures (5xx, timeout)

**Symptom:** `agent.tool.errors.total{tool.name=X}` rate > 1%.

- **Retry with backoff.** Exponential backoff with jitter. Cap retries (3 is usually plenty).
- **Idempotency keys.** Without them, retries can double-spend, double-create, double-charge.
- **Fallback tool.** A degraded but available alternative — e.g., return cached data, return partial information.
- **Circuit breaker.** When error rate spikes, stop hammering the failing tool; degrade gracefully.

The detailed reliability patterns live in [`../../operate/resilience/`](../../operate/resilience/).

## Fix: tool too slow

**Symptom:** tool latency dominates `agent.run.duration`.

- **Async / streaming.** Where the tool can stream results back, surface partial results.
- **Parallelize.** When two tools are independent, the planner should call them concurrently.
- **Cache.** For idempotent reads (lookups, retrievals), an in-memory or tenant-scoped cache pays back fast.
- **Pre-compute.** When you can predict what tool will be called for a given session, warm the call asynchronously.
- **Replace the tool.** Sometimes the underlying API is the problem. A 4s API call hidden behind a tool is a 4s tool call.

## Fix: too many tool calls

**Symptom:** `agent.tool.calls.total / agent.runs.total` is rising; or tail runs have 20+ tool calls.

- **Look at the planner.** A common bug: the planner re-invokes the same tool with similar arguments because it doesn't recognize the prior result was sufficient.
- **Add a planner cap.** Hard maximum on tool calls per run. Anything that hits the cap is a candidate for review.
- **Provide aggregate tools.** If the agent makes 10 sequential lookups, replace with one batch lookup.
- **Cache within a run.** Don't re-fetch the same data inside the same run.

## Tool design principles

When you have control over the tool itself:

- **Idempotent** — same call, same result; safe to retry.
- **Predictable** — fixed-shape response with named fields.
- **Bounded** — explicit limits on output size; no unbounded streams.
- **Observable** — emit metrics and traces of its own; the agent's trace stitches with the tool's trace.
- **Versioned** — when the tool changes shape, its name or version changes; the agent doesn't break silently.
- **Documented for the model**, not just for humans. The description is an LLM-readable contract.

## Tool registry

A tool registry — even a simple YAML file — pays back fast at scale:

```yaml
tools:
  - name: lookup_account
    version: v3
    description: |
      Retrieve account details by account ID. Use this when the user
      provides an account number or asks about their account state.
      Do NOT use this to look up by email; use lookup_account_by_email.
    schema: ./schemas/lookup_account.v3.json
    sla_p95_ms: 800
    error_budget: 0.5
    owners: ["#support-platform"]
    deprecated: false
```

The registry feeds:
- The agent's tool list at runtime (versioned)
- The dashboard (per-tool latency / error budgets)
- The runbook (who to page when a tool fails)
- The deprecation cycle (tools tagged `deprecated: true` stop being advertised)

## Anti-patterns

- **Hand-rolled tool retry inside the agent.** Use a shared retry layer; agent code is the wrong place.
- **One mega-tool.** A single tool with a giant `action` enum hides what's really happening; split.
- **Silent fallback.** Falling back to cached data without telling the agent (or the user) leads to confused users.
- **Free-text tool arguments.** "Pass instructions to the tool as a sentence." Schema-less tools fail in surprising ways.
- **No SLO per tool.** Without an SLO, you can't tell whether a tool is misbehaving.

## Further reading

- [Resilience](../../operate/resilience/) — retries, fallbacks, circuit breakers.
- [Debugging](../../operate/debugging/) — tool-specific debugging.
- [Optimization](../optimization/) — pillar overview.
