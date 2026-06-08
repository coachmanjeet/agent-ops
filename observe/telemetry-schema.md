# Recommended Telemetry Schema

A single, OpenTelemetry-aligned schema for every agent run. Use it as-is or as a starting point. The point is **consistency** — different teams emitting different attribute names is the most expensive bug you can ship in observability.

## Conventions

- **Attribute names** use dot-separated lowercase, OTel-style: `agent.id`, `llm.tokens.input`.
- **Units** are SI where applicable: durations in milliseconds, sizes in bytes, costs in USD.
- **Identifiers** are opaque strings — never raw email, name, or account number.
- **Sensitive content** is referenced (`...content_ref`) or hashed (`...content_hash`), not inlined.

## Required attributes — every span

These belong on **every span**, regardless of type. They make spans joinable across the system.

| Attribute | Type | Example | Notes |
|---|---|---|---|
| `agent.id` | string | `support-triage` | Stable identifier for the deployed agent, not the framework's internal name |
| `agent.version` | string | `v17` or `2026-06-01` | Build / release tag |
| `agent.environment` | string | `prod` / `staging` / `dev` | |
| `agent.run.id` | string | `r_8e9f0b1c2d` | Equals the OTel trace ID |
| `agent.session.id` | string | `s_abc123` | Conversation-level grouping |
| `agent.user.id` | string | `u_h_a3b1c4` | Pseudonymous; never raw identity |
| `agent.tenant.id` | string | `t_42` | For multi-tenant systems |

## Span types

### `agent.request`

The root span for a single user-facing run.

| Attribute | Type | Example | Notes |
|---|---|---|---|
| `agent.request.channel` | string | `web` / `slack` / `api` / `voice` | |
| `agent.request.input_ref` | string | `s3://...` | Reference to the user input |
| `agent.request.input_hash` | string | `sha256:...` | |
| `agent.request.turn` | int | `4` | Turn number in the session |
| `agent.response.outcome` | string | `ok` / `error` / `timeout` / `blocked` | Final outcome |
| `agent.response.output_ref` | string | `s3://...` | Reference to the response |
| `agent.response.output_hash` | string | `sha256:...` | |

### `agent.plan`

A planning step — the agent deciding what to do next.

| Attribute | Type | Example | Notes |
|---|---|---|---|
| `plan.step.index` | int | `0` | 0 = first plan; increments per replan |
| `plan.action` | string | `tool_call` / `respond` / `delegate` / `clarify` | |
| `plan.tool.candidates` | string[] | `["lookup_account","escalate"]` | Optional |
| `plan.chosen` | string | `lookup_account` | What was chosen |
| `plan.reasoning_ref` | string | `s3://...` | Optional, only for debug-trace mode |

### `llm.completion`

A single LLM call.

| Attribute | Type | Example | Notes |
|---|---|---|---|
| `llm.provider` | string | `openai` / `anthropic` / `bedrock` / `azure` | |
| `llm.model` | string | `claude-opus-4-7` | Exact model id, including version |
| `llm.prompt.id` | string | `p_support_triage_v3` | From the prompt registry |
| `llm.prompt.version` | string | `3` | |
| `llm.prompt.template_hash` | string | `sha256:...` | Template hash, not user content |
| `llm.tokens.input` | int | `1543` | |
| `llm.tokens.output` | int | `212` | |
| `llm.tokens.cached` | int | `1100` | If using prompt caching |
| `llm.cost.usd` | float | `0.0142` | Computed at emit |
| `llm.finish_reason` | string | `stop` / `length` / `tool_calls` / `content_filter` | |
| `llm.temperature` | float | `0.2` | |
| `llm.tools.count` | int | `4` | Tools advertised to the model |

### `tool.call`

A single tool invocation.

| Attribute | Type | Example | Notes |
|---|---|---|---|
| `tool.name` | string | `lookup_account` | Stable; from a tool registry |
| `tool.version` | string | `v3` | |
| `tool.arguments_hash` | string | `sha256:...` | Hash of canonicalized args |
| `tool.outcome` | string | `ok` / `error` / `timeout` | |
| `tool.error.class` | string | `auth` / `quota` / `not_found` / `internal` | Grouped, not raw |
| `tool.idempotency_key` | string | `idem_xyz` | If applicable |
| `tool.external.target` | string | `salesforce-prod` | Downstream system identifier |

### `retrieval`

A single RAG / search lookup.

| Attribute | Type | Example | Notes |
|---|---|---|---|
| `retrieval.index` | string | `kb-support-en` | |
| `retrieval.engine` | string | `pinecone` / `weaviate` / `pgvector` / `bm25` | |
| `retrieval.query_hash` | string | `sha256:...` | |
| `retrieval.top_k` | int | `5` | |
| `retrieval.hit_count` | int | `5` | |
| `retrieval.hit_ids` | string[] | `["doc_123","doc_456"]` | Bounded list |
| `retrieval.miss` | bool | `false` | Convenience flag for hit_count == 0 |
| `retrieval.rerank.applied` | bool | `true` | |

### `agent.subagent`

A nested agent invocation. Carries its own full sub-span tree.

| Attribute | Type | Example | Notes |
|---|---|---|---|
| `subagent.id` | string | `researcher` | The child agent's id |
| `subagent.version` | string | `v9` | |
| `subagent.depth` | int | `2` | Depth in the tree (0 = root) |
| `subagent.parent_plan.step.index` | int | `1` | Which plan step delegated this |

### `guardrail.check`

A policy or safety evaluation.

| Attribute | Type | Example | Notes |
|---|---|---|---|
| `guardrail.policy.id` | string | `pii.email` | |
| `guardrail.policy.version` | string | `2` | |
| `guardrail.stage` | string | `input` / `output` | |
| `guardrail.verdict` | string | `allow` / `block` / `rewrite` / `flag` | |
| `guardrail.action` | string | `block_response` / `replace_text` / `notify` | |
| `guardrail.confidence` | float | `0.94` | If applicable |

### `agent.response`

The final response generation step.

| Attribute | Type | Example | Notes |
|---|---|---|---|
| `response.streamed` | bool | `true` | |
| `response.first_token_latency_ms` | int | `412` | For streaming agents |
| `response.length.tokens` | int | `212` | |

## Quality-signal events (logs, not spans)

Quality signals arrive after the run, often async. Emit them as structured logs joinable to the run by `agent.run.id`.

```json
{
  "ts": "2026-06-07T19:55:30Z",
  "agent.run.id": "r_8e9f0b1c2d",
  "agent.session.id": "s_abc123",
  "quality.source": "user_thumbs",   // or "llm_judge", "outcome_metric"
  "quality.signal": "thumbs_down",   // up / down / resolved / escalated / abandoned
  "quality.score": 0.0,              // optional numeric, 0–1
  "quality.notes_ref": "s3://..."    // optional free-text feedback
}
```

## Status / errors

Use OTel's status codes:

- `status_code = OK` — span completed successfully.
- `status_code = ERROR` — span failed; set `status_message` to a short, grouped class (`tool_timeout`, `model_rate_limit`, `guardrail_block`).

Never put raw error messages or stack traces in `status_message`. Put them in a log event linked to the span.

## What you do **not** put on spans

- Raw user prompts (use `*_hash` and `*_ref`)
- Raw tool arguments (use `arguments_hash`)
- Raw retrieved document text
- API keys, tokens, credentials of any kind
- Email addresses, names, account numbers
- Anything > 8 KB

## Validating the schema

Maintain a single source-of-truth file (e.g., `telemetry-schema.yaml`) in your platform repo. Wire two checks:

1. **SDK-side** — the agent SDK rejects spans missing required attributes at emit time.
2. **Collector-side** — the OTel collector validates every span on ingest; non-conforming spans go to a quarantine stream and trigger a daily rollup alert.

A schema that isn't enforced rots within two sprints.
