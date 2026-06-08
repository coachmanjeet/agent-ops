# Governance, Security, Compliance

> Agents act on behalf of users. The Trust pillar is everything that ensures those actions are authorized, accountable, and aligned with policy and law.

## What this pillar covers

```mermaid
mindmap
  root((Trust))
    Governance
      Policy lifecycle
      Approval workflows
      Change audit
    Security
      Authn / authz
      Tenant isolation
      Secret hygiene
      Adversarial robustness
    Privacy
      Data minimization
      Redaction
      Right to be forgotten
      Data residency
    Compliance
      Regulatory mapping
      Audit reports
      Retention
      Vendor due diligence
```

These overlap. A privacy violation is a compliance failure. A failed governance review is a security risk. Treat them as one program.

## Governance

The lifecycle of policy, prompt, model, and tool decisions.

- **Policy registry.** Every guardrail and policy has an ID, version, owner, and intended scope.
- **Change review.** Prompt changes, model swaps, tool additions go through review proportionate to blast radius.
- **Approval gates.** Production-affecting changes require named approval before deploy.
- **Decision audit.** Every approval, deploy, and rollback is logged.

See [Governance Framework](../governance-framework.md) for the operational model.

## Security

Agent-specific security threats sit on top of normal application security.

### Threat model — agent-specific

| Threat | Mitigation |
|---|---|
| Prompt injection | Input guardrails (multi-layer); structured output; scope limits |
| Indirect prompt injection (RAG-borne) | Treat retrieved content as untrusted; sanitize; never let retrieved instructions override system prompts |
| Tool abuse | Tool scopes per-route, per-tenant, per-user; argument validation |
| Data exfiltration via output | Output guardrails; PII detection; egress monitoring |
| Cost exhaustion as a DoS | Per-tenant cost caps; rate limits; loop detection |
| Model jailbreak | Layered safety, refusal patterns, red-team monthly |
| Insecure tool credentials | Workload identity, per-tool key rotation, short-lived tokens |
| Multi-tenant data leakage | Strict tenant isolation; never cache across tenants |

### Authn / authz

- **End-user identity** — agent inherits the user's permissions; never broader.
- **Tool identity** — tools authenticate via short-lived workload credentials, not embedded keys.
- **LLM identity** — keys per-environment, per-agent where useful; rotate regularly.
- **Audit identity** — every agent action that mutates external state attributes the user.

### Tenant isolation

Multi-tenant agent platforms must isolate:

- Traces (one tenant cannot read another's traces).
- Logs (same).
- Vector indices (or strict tenant filters at query time).
- Caches (never share across tenants).
- Cost / quota (per-tenant ceilings).
- Eval datasets (annotation tooling must respect tenant boundaries).

### Secret hygiene

- No secrets in prompts.
- No secrets in tool descriptions.
- No secrets in trace attributes (the redactor catches what slips through).
- Rotate aggressively.
- Use a vault — Hashicorp, AWS Secrets Manager, GCP Secret Manager — not env vars in YAML.

## Privacy

### Data minimization

Don't collect what you don't need; don't keep what you collect longer than you need.

- Spans store hashes / references, not raw content (see [Telemetry Schema](../../observe/telemetry-schema.md)).
- Conversation logs reference content stored separately, with stricter access.
- Raw user content has the shortest retention compatible with operational and compliance needs.

### Redaction at emit

Discussed at length in [`../../observe/logging/`](../../observe/logging/). Restated here because it's the single most important privacy primitive:

- Redact at the SDK, before the data reaches any store.
- Layered: regex → small NER → allowlist → token-vault swap.
- Failures-to-redact go to a quarantine stream, not silent acceptance.

### Right to be forgotten

When a user (or tenant) requests deletion, the deletion must propagate to:

- Trace store
- Log store
- Conversation log object storage
- Warehouse (the modeled tables)
- Eval suite (cases derived from this user's data)
- Audit log (subject to legal hold rules; usually retained but anonymized)
- Cache layers
- Backups (within their TTL)

Build deletion as a first-class system, not an ad-hoc job.

### Data residency

Some tenants are contractually or legally required to keep data in a specific region. Per-region trace stores, per-region LLM endpoints, per-region warehouses — all configurable per-tenant.

## Compliance

### Regulatory mapping

Maintain a current mapping from your obligations (GDPR, CCPA, HIPAA, SOC 2, ISO 27001, PCI DSS, EU AI Act, sector-specific regs) to specific system controls.

A useful exercise: for each control, link the artifact (policy doc, code path, runbook) that demonstrates it. The link should be accurate today, not "we'll write that doc before the audit."

### Audit reports

Reports compliance teams need on demand:

- Per-tenant data inventory (what we hold, where, retention).
- Guardrail policy registry with versions and last review date.
- Change audit log over an arbitrary time range.
- Deletion request audit trail.
- Access audit (who looked at what, when).
- Vendor list with data-flow descriptions.

Generate these from your existing audit log + warehouse, not assemble in panic.

### Retention

Retention policies vary by data class and jurisdiction. Some defaults (validate against your obligations):

- Operational logs: 30–90 days
- Conversation logs (full): 7–30 days, then redacted
- Conversation logs (redacted preview): 90–365 days
- Audit logs: 1–7 years
- Compliance / regulated audit: per-regulation, often 7+ years
- Eval suite data: as long as the eval suite needs it, with deletion propagation

### Vendor due diligence

Every external dependency that touches user data needs a documented review:

- LLM providers (OpenAI, Anthropic, etc.)
- Trace stores (Langfuse Cloud, LangSmith, Phoenix Cloud, etc.)
- Vector DBs (Pinecone, Weaviate Cloud, etc.)
- Tool providers
- Annotation tools

Track:
- Where the vendor processes data (regions).
- What they retain.
- Sub-processors.
- Certifications (SOC 2, ISO 27001).
- Contractual data-processing agreements.

## The EU AI Act and similar

Where applicable (high-risk uses), additional obligations:

- Risk classification of the agent system.
- Quality management system documentation.
- Data governance evidence (training data, eval data).
- Human oversight controls.
- Transparency to end users (they know they're talking to AI).
- Incident reporting cadence.

Map these to your existing controls; they aren't separate from the rest of this pillar.

## Anti-patterns

- **Privacy / compliance bolted on later.** Always more expensive than building it in.
- **One person owns it.** Trust must be a team property; one person becomes a single point of failure (and burnout).
- **Audit logs nobody can query.** If retrieval requires a special tool, it won't happen.
- **Redaction reviewed quarterly.** The library you're protecting against evolves daily; redactor effectiveness needs continuous validation.
- **Vendor list in someone's notebook.** Maintain it as code, version it.

## Tools

- Vault: HashiCorp Vault, AWS Secrets Manager, GCP Secret Manager.
- Audit log infrastructure: append-only tables in your warehouse, or a dedicated audit service (Temporal, custom).
- Redaction: Microsoft Presidio, custom regex + NER.
- Compliance tooling: Vanta, Drata, Secureframe — for SOC 2 / ISO automation.
- AI-specific: Lakera, Robust Intelligence, Protect AI — agent-specific risk and guardrail tooling.

## Further reading

- [Governance Framework](../governance-framework.md) — operational model.
- [Guardrails](../guardrails/) — the runtime controls.
- [Logging](../../observe/logging/) — redaction at emit.
