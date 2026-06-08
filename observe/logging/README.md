# Logging

> Logs are the prose of an agent run. Spans capture *what happened, structurally*. Logs capture *what the system thought, in detail*. Both belong in production.

## Spans vs logs vs metrics

A common confusion in agent systems is what belongs where. Use this rule:

| Signal | Use it for | Cardinality | Retention |
|---|---|---|---|
| **Span** | Things with a duration: a model call, a tool call, a sub-agent run | Bounded by request shape | 7–30 days hot, 90+ cold |
| **Log** | Discrete events inside a span: prompt rendered, retry attempted, fallback triggered, content moderated | Higher; one or more per span | 14–90 days |
| **Metric** | Numbers you aggregate: latency, cost, error rate, token count | Tightly bounded by label set | Years |

When in doubt, prefer attaching information to the existing span. Create a new log only if the event has narrative value the span attributes can't carry — for example, "the planner considered three tools and picked tool X because Y."

## Structured logs, always

Free-form `print` statements lose their value the moment the system grows past one developer. Every log line should be JSON with at least:

```json
{
  "ts": "2026-06-07T19:42:11.328Z",
  "level": "info",
  "trace_id": "8e9f0b1c2d3e4f50",
  "span_id": "a1b2c3d4e5f60718",
  "agent.id": "support-triage",
  "agent.version": "v17",
  "session_id": "sess_abc",
  "user_id": "u_hashed_xyz",
  "tenant_id": "t_42",
  "msg": "fallback model invoked",
  "primary_model": "gpt-4-turbo",
  "fallback_model": "gpt-4o-mini",
  "reason": "rate_limit"
}
```

The first six fields are non-negotiable — they make the log line joinable with traces, metrics, and other logs. The rest is event-specific.

## Conversation logs are different

Conversation logs are the agent's record of dialogue with the user. They are the most valuable data the agent produces — and the most sensitive.

A conversation log entry is **not** the same as an LLM call log. It's a curated, user-facing record:

```json
{
  "ts": "2026-06-07T19:42:11.328Z",
  "trace_id": "8e9f0b1c2d3e4f50",
  "session_id": "sess_abc",
  "agent.id": "support-triage",
  "turn": 4,
  "role": "assistant",
  "content_ref": "s3://convo-archive/sess_abc/turn_4.txt",
  "content_hash": "sha256:...",
  "redacted_preview": "I see you're trying to reset your <REDACTED:email>...",
  "tools_used": ["lookup_account", "send_password_reset"],
  "outcome_signal": null
}
```

Notes:

- The full content is **referenced**, not embedded — store it in object storage with proper access controls.
- A redacted preview is enough for most debugging; full content access is auditable.
- `outcome_signal` is filled in later (resolved, escalated, abandoned) — see [`../../improve/feedback/`](../../improve/feedback/).

## Redaction is a property of the SDK

Redaction at query time is too late. By the time a security team is asking "did we log a credit card number?", the data is already in three logging vendors, two backups, and a developer's local search history.

Redact at emit:

```mermaid
flowchart LR
    Agent[Agent Code] -->|raw event| Hooks[Logging SDK]
    Hooks --> Redact[Redactor<br/>regex · ML model · token vault]
    Redact --> Emit[Emit redacted event]
    Emit --> Backend[Log Backend]
    classDef impl fill:#0e1116,stroke:#3b82f6,color:#fff,rx:6,ry:6;
    class Hooks,Redact impl
```

A practical redaction pipeline:

1. **Regex pass** — emails, phone numbers, credit cards, SSNs, IPs.
2. **Named-entity pass** — names, addresses, account numbers (small fast model, e.g. spaCy / Presidio).
3. **Allowlist pass** — fields you've explicitly marked safe (model name, tool name, version) bypass redaction to avoid latency.
4. **Token-vault swap** — replace each redacted entity with a token (`<user.email#a3b1>`); the token-to-value map lives in an access-controlled store with its own audit log.

## Levels and what to use them for

- `error` — the agent failed to do its job for the user. **Page-worthy if rate exceeds SLO.**
- `warn` — degraded behavior; the agent recovered (fallback used, retry succeeded). **Track rate; page only on sustained spikes.**
- `info` — narrative events worth keeping (planner decision, guardrail action, model swap).
- `debug` — verbose internals. **Off by default in prod; sampled on for shadow traffic.**
- `trace` — full prompts, full tool arguments, full retrieval results. **Only on for active investigations.**

A common mistake is to use `info` for everything. The result is logs that nobody reads. Be selective at `info`.

## Retention

| Log class | Hot | Cold | Notes |
|---|---|---|---|
| Operational (errors, retries, fallbacks) | 30 days | 1 year | Used for debugging and post-incident analysis |
| Conversation logs (full content) | 7–30 days | Per-tenant retention policy | Subject to user/tenant deletion requests |
| Conversation logs (redacted previews) | 90 days | 1 year | Used for product analytics and eval |
| Audit logs (governance / policy actions) | 90 days | 7 years | Compliance-driven; see [`../../operate/governance-security-compliance/`](../../operate/governance-security-compliance/) |

**Right-to-be-forgotten** scenarios require deletion across hot, cold, *and* any derived datasets (eval suites, training data) — design retention with deletion in mind.

## Tooling

- **Datadog Logs**, **Splunk**, **Elastic** — enterprise log platforms; pick what your org runs.
- **Loki** — log store that pairs naturally with Grafana / Tempo / Prometheus.
- **OpenTelemetry Logs** — emit once, route everywhere.

## Anti-patterns

- **Logging the full prompt at `info`.** PII leak risk; storage cost. Reference content, redact preview.
- **One log line per token.** Some streaming SDKs do this by default. Disable.
- **Different log shapes per service.** Enforce schema at the SDK layer.
- **Logging credentials.** It happens. Always. Use the redactor + a credentials-pattern detector + a periodic scan.
- **Treating logs as the primary metric source.** Aggregating logs to compute "error rate" is slow and expensive — emit a metric.

## Further reading

- [Tracing](../tracing/) — what belongs in spans vs logs.
- [Metrics](../metrics/) — what to aggregate from logs and what to emit directly.
- [Governance, Security, Compliance](../../operate/governance-security-compliance/) — retention policies, audit logs.
