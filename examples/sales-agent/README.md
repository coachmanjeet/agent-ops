# Example — Sales Agent (Salesforce / Agentforce-flavored)

An agent that qualifies leads, looks up account / opportunity context, drafts outreach, and updates CRM records. Operates inside the seller's workflow, not as a chatbot.

## Problem statement

Augment a salesperson with research, drafting, and CRM-updating power. Quality matters less than *trust* — the seller must be confident every CRM mutation is correct. Cost is bounded by deal size; latency is bounded by user patience inside their tool.

## System diagram

```mermaid
flowchart TB
    Seller[Seller in CRM] --> Topic[Topic router]
    Topic -->|research| Res[Researcher agent]
    Topic -->|draft| Draft[Drafting agent]
    Topic -->|update| Upd[CRM-updating agent]
    Res --> RAG[Account / opportunity context]
    Draft --> Tmpl[Templates · variables]
    Upd --> CRM[CRM API]
    Upd --> Approve[Seller approves]
    Approve --> CRM
    CRM --> Audit[Audit / Field history]
    Topic -.session trace.-> DC[(Data Cloud / trace store)]
    classDef k fill:#0e1116,stroke:#3b82f6,color:#fff,rx:6,ry:6;
    class Topic,Res,Draft,Upd,RAG,Tmpl,CRM,Approve,Audit,DC k
```

## Telemetry plan

Standard agent telemetry plus sales-specific:

- `sales.context.account_id`, `sales.context.opportunity_id`.
- `sales.action` — `research` / `draft` / `update`.
- `sales.crm.write` — true if the run mutated CRM data.
- `sales.crm.fields` — list of fields touched (not values).
- `sales.crm.record_type` — `Account`, `Opportunity`, `Contact`, `Activity`.
- `seller.id` (the user's identity).

## Monitoring & alerting plan

SLOs:
- Availability: matches the host platform's SLA.
- Latency: in-tool UX bound; p95 < 5s.
- **Accuracy of CRM writes**: ≥ 99% — every error is visible to the seller and a trust-loss event.
- Quality (seller satisfaction): ≥ 85%.

Alerts:
- CRM write error rate > 0.5%.
- CRM revert rate (seller corrects the agent's update within 1h) > 2%.
- Drafting cost > $X per run (deal-economics-bound).

Dashboards add:
- Seller adoption (% of sellers using the agent weekly).
- Per-record-type accuracy.
- Top corrected fields (signal: agent has a wrong mental model of these fields).

## Optimization strategy

1. **Context window discipline.** CRM context is large; prune to what the action needs.
2. **Template-based drafting.** Far cheaper and more predictable than free-form generation.
3. **Record-type-specific prompts.** Account writes differ from Activity writes.
4. **Caching CRM lookups within a session.** Sellers often hit the same account 5×.
5. **A/B drafting prompts** for outreach quality.

## Reliability strategy

Mandatory:
- **Seller approval on every CRM write.** Default; can be skipped for low-stakes fields with explicit opt-in per seller.
- **Idempotency on writes.** Retries don't double-update.
- **Audit log includes seller identity.** Every action attributable.
- **Field-level write scopes.** Some fields (e.g., Stage) need stricter approval than others (e.g., a logged note).
- **PII / customer-data redaction in traces.**

Recommended:
- Per-field confidence on draft writes; low-confidence values prompt the seller more aggressively.
- Tenant / org-scoped agent tuning (different cultures, different drafting style).

## Why Agentforce is a strong fit

- CRM integration is native; tools call standard Apex / Flow rather than reverse-engineering an API.
- Einstein Trust Layer provides input/output guardrails and audit out of the box.
- Session traces stream to Data Cloud automatically — no custom telemetry pipeline.
- Field Audit Trail provides write history at the platform level.

For non-Salesforce shops, the same architecture works with custom CRM integrations and any agent SDK; the operational care above carries over.

## Reference platforms

- [`agentforce/`](../../platform/agentforce/) — primary recommendation.
- [`opentelemetry/`](../../platform/opentelemetry/) — non-Salesforce alternatives.

## Common pitfalls

- Auto-applying CRM writes without seller approval → trust collapse first quarter.
- Free-text drafting at the expense of deliverability → outreach goes to spam.
- Inadequate per-field write scope → agent updates Stage when it should only log Activity.
- No revert tracking → can't measure agent accuracy from real-world signal.
