# Agentforce Observability

> Salesforce-native observability for Agentforce agents, integrated with Data Cloud, the Einstein Trust Layer, and the broader Salesforce platform. Designed for enterprises running agents on top of CRM and customer data.

> This guide goes deeper on Agentforce specifically, given how distinctive its architecture is for Salesforce-shop teams.

## 1. Overview

Agentforce is Salesforce's agent platform. Observability for Agentforce sits at three layers:

- **Session traces** — ingested into Data Cloud automatically.
- **Einstein Trust Layer** — input/output guardrails, masking, audit.
- **Platform monitoring** — through standard Salesforce monitoring + Hyperforce-level telemetry.

Where it shines:
- Tight integration with Salesforce data: every action attributable to a user, an org, a record.
- Built-in compliance posture: Salesforce's certifications inherit to Agentforce-built agents.
- Live preview: replay session traces interactively to debug.

Where it strains:
- Less open-ended than OSS tools — you operate within the Salesforce model.
- Custom analytics over session traces means working through Data Cloud, not arbitrary SQL.
- For non-Salesforce shops, Agentforce isn't a default; this guide assumes you're already on the platform.

## 2. Architecture

```mermaid
flowchart LR
    User[User] --> AF[Agentforce Agent<br/>topics · actions · prompts]
    AF -->|tool call| Apex[Apex / Flow / API]
    AF -->|LLM call| ETL[Einstein Trust Layer]
    ETL --> LLM[LLM provider]
    AF -->|emits session trace| DC[(Data Cloud)]
    DC --> Reports[Standard Reports / Tableau]
    DC --> Analytics[Custom DLOs / DMOs]
    AF --> Audit[Audit / Field Audit Trail]
    classDef k fill:#0e1116,stroke:#3b82f6,color:#fff,rx:6,ry:6;
    class AF,ETL,DC,Audit,Reports,Analytics k
```

## 3. Setup

1. Provision Agentforce in your Salesforce org (the Setup → Agents menu).
2. Connect Data Cloud; enable session-trace ingestion (configurable per agent).
3. Configure Einstein Trust Layer: data masking, retention, prompt logging policies.
4. Build your agent (topics, actions, prompt templates) — Agent Builder or `.agent` metadata.
5. Validate the trace pipeline by running a test conversation; confirm traces land in Data Cloud.
6. Build dashboards over the trace DMOs; or stream to an external store.

## 4. Instrumentation

Agentforce instrumentation is mostly **declarative**, not code-level:

- Topics and actions are metadata; the platform traces them automatically.
- Custom Apex actions inherit standard platform tracing; add domain attributes via custom log events.
- Prompt templates are versioned in metadata; correlation to traces is automatic.
- For external tools called via API, propagate the session ID as a header so external traces stitch back.

For deeper observability, two patterns:

- **Stream session traces out of Data Cloud** (via Data Cloud → external system flows) into a vendor-neutral store (Langfuse, Phoenix) for richer analytics or unification with non-Agentforce systems.
- **Custom Logs** in Apex actions emit events alongside the platform-level trace.

## 5. Dashboards

- Salesforce CRM Analytics / Tableau over Data Cloud DMOs — out-of-the-box agent performance dashboards.
- Custom reports on session traces.
- The Agent Insights panel (built-in dashboard within Setup).
- For platform metrics (latency, errors): standard Hyperforce monitoring tools.

## 6. Best Practices

- **Use Data Cloud as the canonical trace store.** Don't try to replicate it externally; stream out for additional analysis if needed.
- **Configure trust-layer masking explicitly.** PII, financial, health data each need configured policies. Default-on; review per agent.
- **Version your `.agent` metadata.** Treat it like code; deploy through standard SF deployment pipelines (sfdx, Salesforce DX, MCS).
- **Use platform actions over custom Apex when possible.** Standard actions get richer platform tracing.
- **Set per-tenant SLAs through the standard Salesforce SLA mechanism.** Don't reinvent.
- **Pair with vendor-neutral observability** if you run non-Agentforce agents in the same org. A unified view is worth the integration work.

## 7. Production Considerations

- **Scale**: Salesforce handles platform scaling. Data Cloud throughput limits matter at very high agent QPS.
- **Cost**: Agentforce pricing per conversation; Data Cloud storage costs separate. Model carefully.
- **Multi-tenant**: Salesforce's standard org / sharing model applies. Agentforce runs *as* an org's agent; multi-tenant SaaS-on-top patterns require careful design.
- **Compliance**: inherits Salesforce's certifications (SOC 2, ISO 27001, FedRAMP, HIPAA-ready in some configurations). Verify per region / industry.
- **Lock-in**: high. By design — you're on the Salesforce platform. The trade-off for compliance and CRM integration.

## Agentforce-specific patterns

### Live preview from session trace

The platform supports replaying a production session trace in a live preview environment. This is **the** debugging primitive — pick a failing trace, replay, iterate on the `.agent` file, redeploy. Map the `agentforce-observability` skill / workflow to this.

### Trust-layer guardrails

Einstein Trust Layer covers:
- Dynamic grounding from CRM data.
- Data masking (PII, payment data) before LLM calls.
- Toxic / off-policy detection on inputs and outputs.
- Audit trail of every prompt / response.

Don't roll your own input/output guardrails for things the trust layer already covers — use the platform.

### Topic / action design for observability

A common pitfall: too few topics makes traces hard to slice; too many makes the agent indecisive. Aim for 5–15 topics per agent at maturity. Each topic should be observable as a separate code path in dashboards.

### Plug into the broader ops stack

For orgs running Agentforce alongside non-Agentforce agents (e.g., LangChain agents on AWS), unify at the dashboard layer:
- Stream Data Cloud DMOs to BigQuery / Snowflake.
- Emit OTel from non-Agentforce agents.
- Build a unified "agent fleet" dashboard.

## Common pitfalls

- **Skipping the trust-layer config.** Default policies may not match your industry; configure explicitly.
- **Custom Apex tools without idempotency.** Retries cause double-mutations on Salesforce records.
- **Over-relying on Agent Insights and not building your own dashboards.** Custom dashboards expose what matters for your use case.
- **Treating `.agent` as throwaway.** Version it; review changes the same way as code.

## Further reading

- [Tracing](../../observe/tracing/), [Governance](../../operate/governance-security-compliance/).
- [Agentforce Observability skill] (in your Claude Code skills) — workflow for replaying sessions.
- Salesforce docs: trailhead.salesforce.com / Agentforce dev docs.
