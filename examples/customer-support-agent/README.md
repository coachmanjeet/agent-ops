# Example — Customer Support Agent

A single or multi-agent system that handles customer inquiries, looks up account state, takes simple actions, and escalates to humans when needed.

## Problem statement

Replace or augment first-line support. Goal: resolve common issues without a human, route the rest cleanly. Quality and outcome matter as much as latency. Trust is paramount — a wrong answer to a billing question erodes the brand.

## System diagram

```mermaid
flowchart LR
    User[User] --> Auth[Auth check]
    Auth --> Class[Intent classifier]
    Class -->|FAQ| Faq[FAQ agent<br/>small model]
    Class -->|account| Acc[Account-ops agent<br/>full model]
    Class -->|escalate| Esc[Escalation flow]
    Faq --> KB[Knowledge base RAG]
    Acc --> Tool[Tools: lookup, refund, reset]
    Esc --> Hand[Human hand-off]
    Faq --> Resp[Response]
    Acc --> Resp
    Resp --> Feedback[Feedback prompt]
    classDef k fill:#0e1116,stroke:#3b82f6,color:#fff,rx:6,ry:6;
    class Auth,Class,Faq,Acc,Esc,KB,Tool,Hand,Resp,Feedback k
```

## Telemetry plan

Standard agent telemetry, plus support-specific:

- `support.intent` — classifier output.
- `support.resolved` — outcome flag (resolved / escalated / abandoned).
- `support.csat` — customer satisfaction signal if collected.
- `support.escalation.reason` — when escalating, why.
- `agent.session.id` carries through multiple turns.

## Monitoring & alerting plan

SLOs:
- Availability: 99.5% (customer-facing).
- Latency: p95 first-token < 1.5s.
- **Resolution rate**: ≥ 60% of conversations resolved without human (set per use case).
- Quality: ≥ 90% non-negative feedback.
- Cost: cost-per-conversation ≤ $X.

Alerts:
- Resolution-rate drop > 5pp vs trailing 7d.
- Escalation rate spike (could signal product issue, agent regression, or attack).
- Per-account-action error rate > 1% (refunds, password resets are high-stakes).
- Quality regression by `agent.version`.

Dashboards add:
- Top intents (by volume and by escalation rate).
- Per-intent resolution rate.
- Escalation funnel (where do we lose the conversation?).
- Repeat-contact rate (same user back within 24h with same intent).

## Optimization strategy

1. **Intent classifier.** Drives routing; small model for FAQ and account-ops separates ~80% of traffic.
2. **Knowledge base hygiene.** Stale FAQ articles drive escalations.
3. **Account-ops tool descriptions.** Wrong-tool selections cause unauthorized refunds, etc.
4. **Escalation experience.** Hand-off context to human matters more than the agent's last sentence.
5. **Cache common lookups** within a session.

## Reliability strategy

Mandatory:
- **Authentication before account ops.** Never act on behalf of an unverified user.
- **Idempotency on every account mutation.** Refund tools, password resets — must dedupe.
- **Audit log on every action.** What did the agent do, on whose behalf, when, why.
- **Human escalation always available.** When confidence is low, escalate cleanly.
- **Action authorization checks.** Even authenticated users can't take all actions; verify scope.
- **PII handling.** Account info, payment info — input/output guardrails enforce.

Recommended:
- Pre-approve high-stakes actions (refunds > $X) with a second check.
- Tier-based features: premium gets faster model, more tools.
- Sentiment monitoring; escalate hostile conversations promptly.

## Compliance surface area

- Recordings / transcripts: retention varies by region.
- PII redaction: required.
- Right to be forgotten: deletion propagates.
- Action audit: subject to financial / consumer-protection rules.

See [`../../operate/governance-security-compliance/`](../../operate/governance-security-compliance/).

## Reference platforms

- Any agent stack works; the operational care matters more than the choice.
- [`agentforce/`](../../platform/agentforce/) is a strong fit for Salesforce-shop teams given CRM integration.

## Common pitfalls

- Authentication bypass via the agent.
- Action taken without explicit user confirmation on high-stakes operations.
- Outdated KB → wrong answers cited as authoritative.
- Hostile-conversation handling weak; users escalate to social media.
- Resolution rate optimized at the expense of customer outcome (early "resolved" by abandonment counts as a win in the dashboard but isn't).
