# Tracing

> A trace is the canonical record of one agent run. It answers the question: *what did the agent do, in what order, with what inputs and outputs, and how long did each step take?*

## Why agent tracing is different

A traditional web request has a handful of spans: receive request, hit cache, hit database, render response. An agent run is a tree:

- A planner picks a tool.
- The tool calls an LLM.
- The LLM emits structured output.
- A router fans out to two sub-agents.
- One sub-agent retrieves four documents.
- The other invokes a third-party API.
- A reducer reconciles their outputs.
- A guardrail rewrites the answer.
- The user response is finalized.

You can have **30–300 spans for a single user request**. The shape of the tree, the spans inside it, and the attributes on each span all carry signal that is irrelevant for traditional services.

## What every agent trace must capture

Every agent trace should at minimum produce these spans, and every span must carry these attributes.

```mermaid
flowchart TB
    Req[span: agent.request<br/>session_id · user_id · tenant_id] --> Plan[span: agent.plan]
    Plan --> Tool[span: tool.call<br/>tool.name · args · result]
    Plan --> LLM[span: llm.completion<br/>model · prompt · tokens · cost]
    Plan --> Retr[span: retrieval<br/>query · index · k · hit_ids]
    Plan --> Sub[span: agent.subagent<br/>nested trace]
    Sub --> LLM2[span: llm.completion]
    Sub --> Tool2[span: tool.call]
    Plan --> Guard[span: guardrail.check<br/>policy · verdict]
    Guard --> Resp[span: agent.response]
```

### Required span types

| Span type | Captures | Notes |
|---|---|---|
| `agent.request` | The root span for one user-facing run | One per user request; carries session, user, tenant IDs |
| `agent.plan` | A planning step (decision about what to do next) | Carries the planner output / tool selection |
| `llm.completion` | A single model call | Carries model, prompt template ID, tokens (in/out/cached), cost, finish_reason |
| `tool.call` | A single tool invocation | Carries tool name, arguments, result, error if any |
| `retrieval` | A single retrieval / RAG lookup | Carries query, index, top-k, returned document IDs and scores |
| `agent.subagent` | A nested agent run | Carries a child trace, linked via parent span ID |
| `guardrail.check` | A policy or safety check | Carries policy name, verdict, action taken |
| `agent.response` | The final response generation | Carries the response content (or content reference) |

### Required span attributes

These belong on every span, regardless of type:

- `agent.id` — the agent's deployed identifier (not the framework's internal name)
- `agent.version` — version or build ID, so you can correlate regressions to releases
- `agent.session.id` — the conversation or session this run belongs to
- `agent.user.id` — pseudonymous user identifier (never a name or email; hash if needed)
- `agent.tenant.id` — for multi-tenant systems
- `agent.run.id` — equal to the trace ID; lets you reconstruct the run from any span
- `agent.environment` — `prod`, `staging`, `dev`

These belong on type-specific spans, where applicable:

- `llm.model` — the exact model ID, including version (`gpt-4-turbo-2024-04-09`, `claude-opus-4-7`)
- `llm.tokens.input`, `llm.tokens.output`, `llm.tokens.cached`
- `llm.cost.usd` — computed from tokens and current pricing
- `llm.finish_reason` — `stop`, `length`, `tool_calls`, `content_filter`
- `tool.name`, `tool.arguments_hash`, `tool.error.type`
- `retrieval.index`, `retrieval.top_k`, `retrieval.hit_count`
- `guardrail.policy.id`, `guardrail.verdict` (`allow` / `block` / `rewrite`)

The full schema lives in [`../telemetry-schema.md`](../telemetry-schema.md).

## Multi-agent tracing

When agents call other agents, the parent-child relationship between traces matters more than the spans themselves.

```mermaid
sequenceDiagram
    participant U as User
    participant Orch as Orchestrator
    participant Researcher
    participant Writer
    participant Reviewer

    U->>Orch: request (trace=root)
    Orch->>Researcher: subagent (parent_span=plan_1)
    Researcher-->>Orch: result
    Orch->>Writer: subagent (parent_span=plan_2)
    Writer-->>Orch: result
    Orch->>Reviewer: subagent (parent_span=plan_3)
    Reviewer-->>Orch: result
    Orch-->>U: response
    Note over U,Reviewer: All four agent runs share the same trace ID.<br/>Each subagent span links to its parent's plan span.
```

**Anti-patterns to avoid:**

- **Each agent emits its own root trace.** You lose the ability to see end-to-end. Always propagate the trace context.
- **Subagent results aren't attributed back to the planner's decision.** You can't tell *why* an agent took a step.
- **Parallel subagents are serialized in the visualization.** Use OTel's parallel span semantics.

## Sampling

100% sampling is fine in dev. In production it isn't:

- A 30-span agent run with 1k QPS is 30k spans/sec — at typical vendor pricing, this is real money.
- High-cardinality attributes (raw prompts, raw tool arguments) are an unbounded storage problem.

**Recommended sampling policy:**

| Run profile | Sample rate |
|---|---|
| Errors (any span has `status_code=error`) | 100% |
| Cost > 95th percentile or duration > p95 | 100% |
| Quality signal `thumbs_down` or `escalated` | 100% |
| All others | 1–10%, tiered by environment |

Use **tail-based sampling** at the OTel collector — decisions made on the complete trace, not at span emit time.

## Storing prompts and tool arguments

Prompts and tool arguments contain user data. You have three options, in increasing order of operational maturity:

1. **Inline.** Put the prompt directly on the span. Fast to debug, but high storage cost and PII risk.
2. **Hashed + redacted.** Store a hash on the span and the redacted prompt in object storage with a 30-day TTL. The trace becomes useful for the active debugging window without keeping raw data forever.
3. **Tokenized references.** Replace user content with tokens (`<user.email#a3b1>`) at emit time. The token table lives in a separate, access-controlled store.

Choose based on your privacy posture. Most teams should land at #2 within the first quarter of running agents in production.

## Common failure modes

- **Span explosion.** A buggy planner loops 200 times — you ship 200 spans for one request, and your dashboards spike. Cap span count per trace; alert when the cap is hit.
- **Lost child spans.** A sub-agent runs in a different process and forgets to propagate the trace context. Result: orphan traces with no parent. Always propagate via baggage / OTel context.
- **Attribute drift.** Different teams emit `model.name` vs `llm.model`. Result: dashboards work for one team, not the other. Enforce a schema (see [`../telemetry-schema.md`](../telemetry-schema.md)) at the SDK layer.
- **Async tool calls aren't captured.** A "fire and forget" webhook never closes its span — traces hang forever. Set a hard timeout; emit `status_code=timeout`.

## Tools

- [`opentelemetry/`](../../platform/opentelemetry/) — the collection standard.
- [`langfuse/`](../../platform/langfuse/), [`langsmith/`](../../platform/langsmith/), [`arize-phoenix/`](../../platform/arize-phoenix/) — agent-native trace stores.
- [`agentforce/`](../../platform/agentforce/) — for Salesforce / Agentforce agents.

## Further reading inside this repo

- [Telemetry Schema](../telemetry-schema.md) — the canonical attribute set.
- [Logging](../logging/) — what belongs in logs vs spans.
- [Debugging](../../operate/debugging/) — using traces to root-cause production issues.
