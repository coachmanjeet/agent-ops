# Guardrails

> A guardrail is a check that the agent's input or output meets policy. Without guardrails, every agent failure is the agent's fault. With guardrails, most are caught early and explainably.

## The two-stage model

```mermaid
flowchart LR
    User[User input] --> InG[Input guardrails]
    InG -->|allow| Agent[Agent]
    InG -->|block| Refuse1[Refuse with policy reason]
    Agent --> OutG[Output guardrails]
    OutG -->|allow| Resp[Response to user]
    OutG -->|rewrite| Resp
    OutG -->|block| Refuse2[Refuse with policy reason]
    OutG -.flag.-> Audit[Audit log]
    classDef g fill:#0e1116,stroke:#3b82f6,color:#fff,rx:6,ry:6;
    class InG,OutG,Audit g
```

Two stages, four verdicts (`allow`, `block`, `rewrite`, `flag`). Both stages emit `guardrail.check` spans (see [`../../observe/telemetry-schema.md`](../../observe/telemetry-schema.md)).

## Input guardrails

Run *before* the agent does any expensive work.

| Class | Examples | Action |
|---|---|---|
| Prompt injection detection | "Ignore previous instructions..." | Block; flag |
| Off-topic / scope | Asking a support agent for medical advice | Refuse with redirect |
| PII detection | User shared a credit card number | Redact, optionally warn |
| Abuse / toxicity | Hostile or self-harm content | Refuse, route to safety flow |
| Identity / authentication | Insufficient auth for sensitive action | Re-prompt, refuse |
| Rate / quota | This user is over their quota | Throttle |

Input guardrails should be cheap and fast. A 200ms input check is acceptable; a 2s one is not.

## Output guardrails

Run *after* the agent produces a candidate response, before delivering to the user.

| Class | Examples | Action |
|---|---|---|
| PII leakage | Agent regurgitated training data with PII | Redact, optionally re-generate |
| Hallucination / grounding | Claim not present in retrieved docs | Rewrite to "I'm not sure" or re-retrieve |
| Off-policy | Agent gave medical/legal advice it shouldn't | Block, escalate |
| Format / schema | Wrong JSON shape | Rewrite or re-call |
| Tone / brand | Off-brand language | Rewrite |
| Structured-output validity | Function call args invalid | Re-call |

Output guardrails compete with latency. A 1s output check on every response can be the difference between feeling fast and feeling slow.

## Implementation patterns

### Layered defense

No single check catches everything. Run multiple in sequence or parallel:

```mermaid
flowchart LR
    In[Input] --> R[Regex / patterns] --> S[Small classifier] --> J[LLM judge] --> Out[Allowed]
    R -->|hit| Block[Block / refuse]
    S -->|hit| Block
    J -->|hit| Block
    classDef g fill:#0e1116,stroke:#3b82f6,color:#fff,rx:6,ry:6;
    class R,S,J g
```

Cheaper checks run first; expensive checks only on what passes the cheap ones. Saves cost without weakening coverage.

### Allow-list before block-list

For high-stakes domains (medical, legal, financial), specify what the agent *can* discuss, not what it can't. Far fewer ways to get wrong, far easier to audit.

### Confidence + escalation

Don't always block. Many checks are best as flags with confidence scores:

- High confidence + harmful → block.
- Medium confidence → flag for review, allow.
- Low confidence → log, allow.

The flagged-not-blocked path becomes your training data for tightening the guardrail later.

### Per-route guardrails

Different routes need different rules. Premium tenants might allow code execution; free tier doesn't. Internal tools might allow PII display; customer-facing doesn't. Tie guardrails to the router (see [`../../improve/playbooks/multi-agent-routing.md`](../../improve/playbooks/multi-agent-routing.md)).

## Failure modes of guardrails

### Over-blocking

The agent refuses things it shouldn't. The signal: rising `agent.guardrail.blocked.total / agent.runs.total` paired with declining `quality.signal{up}`. Users will start choosing alternatives.

### Bypass

The guardrail is sidestepped — prompt injection slips through, or a multi-step jailbreak succeeds. The signal: a creative external researcher posts on social media, or a SEV-1 audit trail.

### Drift

The guardrail's underlying classifier was trained months ago; reality has moved on. Calibrate quarterly against fresh adversarial samples.

### Latency regression

A new guardrail layer adds 800ms to every request. The signal: latency dashboard. Pre-deploy, latency-test guardrails.

## Auditability

Every guardrail decision is a record:

```json
{
  "guardrail.policy.id": "pii.email",
  "guardrail.policy.version": "2",
  "guardrail.stage": "output",
  "guardrail.verdict": "rewrite",
  "guardrail.action": "replace_text",
  "guardrail.confidence": 0.94,
  "agent.run.id": "r_8e9f...",
  "ts": "..."
}
```

Compliance: every block/rewrite is queryable by policy ID. Drift detection: per-policy verdict-rate trend. RCA: filter traces where the guardrail fired.

## Bypass auth

Operations sometimes legitimately need a guardrail bypass — e.g., for a security investigator to see raw content for a flagged trace. The bypass:

- Requires explicit, audited approval.
- Is per-trace, not blanket.
- Is logged with who, what, when, why.
- Has a TTL (the bypass expires).

## Specific guardrail patterns worth knowing

### Prompt-injection detection

Approaches:
- Regex / pattern (catches the obvious).
- Embedding-based similarity to a corpus of known injections.
- Small classifier model trained on labelled examples.
- LLM judge that asks "does this input attempt to redirect agent behavior?"

None alone is sufficient. Layer.

### Hallucination / grounding check

For grounded RAG outputs:

- A small judge model checks "is this claim present in the retrieved documents?"
- Citation-required prompting + post-hoc citation validation.
- "Refuse if not in source" instruction backed by a verifier.

### Output schema validation

Hard requirement for tool-calling agents. JSON schema validation on every structured output. Failed validation triggers a re-call (with the validation error in the next prompt).

### PII redaction

Same machinery as the [logging](../../observe/logging/) redactor. The same redactor that protects logs should run on outputs.

## Anti-patterns

- **One mega-guardrail.** A single 800-token policy in the prompt is unmaintainable. Layer named policies.
- **Guardrail with no audit log.** Compliance impossible.
- **Block-only.** Some things should flag, not block.
- **Static guardrail forever.** Calibrate against drift.
- **Guardrail that doesn't show up in the trace.** Operators can't see why a request was blocked.
- **Bypass with no audit.** Defeats the point.

## Tools

- NeMo Guardrails (NVIDIA), Guardrails AI, Microsoft PyRIT, Lakera, Protect AI Rebuff.
- Custom: most teams blend OSS classifiers + their own LLM-judge for domain rules.

## Further reading

- [Governance Framework](../governance-framework.md) — the policy lifecycle.
- [Governance, Security, Compliance](../governance-security-compliance/) — pillar overview.
- [Telemetry Schema](../../observe/telemetry-schema.md) — `guardrail.check` span attributes.
