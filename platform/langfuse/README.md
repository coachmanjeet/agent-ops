# Langfuse

> Open-source agent-native observability with strong prompt management, datasets, and eval workflows. Self-hostable.

## 1. Overview

Langfuse is one of the most-adopted open-source platforms for LLM and agent observability. Its sweet spot is teams who want a single tool that handles tracing, prompt versioning, dataset management, and evaluation — without committing to a SaaS-only vendor.

What it does well:
- Agent-native trace shape (sessions, generations, spans, scores).
- Prompt management with versioning and A/B.
- Datasets and eval runs with first-class support.
- Self-hostable in production (Docker, Kubernetes).
- OTel-compatible ingestion.

What it isn't:
- A general-purpose APM.
- A metrics / time-series store.
- A complete dashboard layer for non-LLM telemetry.

## 2. Architecture

```mermaid
flowchart LR
    Agent[Agent] -->|OTel or Langfuse SDK| LF[Langfuse Server]
    LF --> PG[(Postgres)]
    LF --> CH[(ClickHouse<br/>traces)]
    LF --> S3[Object storage]
    LF --> UI[Web UI<br/>traces · prompts · datasets · evals]
    LF --> API[API for eval / dataset / prompt fetch]
    classDef k fill:#0e1116,stroke:#3b82f6,color:#fff,rx:6,ry:6;
    class Agent,LF,UI,API,PG,CH,S3 k
```

Self-hosted: Docker + Postgres + ClickBox + S3-compatible storage. Cloud: managed by Langfuse.

## 3. Setup

At a glance:

1. Provision Langfuse (cloud signup, or `docker compose up` for self-host).
2. Create a project; capture public + secret API keys.
3. Install the SDK in your agent runtime (`langfuse` Python or JS package), or point the OTel collector at Langfuse's OTLP endpoint.
4. Set environment variables (`LANGFUSE_PUBLIC_KEY`, `LANGFUSE_SECRET_KEY`, `LANGFUSE_HOST`).
5. Trace your first agent run; verify it appears in the UI.
6. (Optional) Wire the prompt registry; pull prompts from Langfuse instead of inlining.
7. (Optional) Create datasets from production traces; configure eval runs.

## 4. Instrumentation

Two paths:

- **OTel** — point your OTel Collector at Langfuse. Maps OTel spans to Langfuse generations / spans automatically. Recommended for vendor-neutral instrumentation.
- **Langfuse SDK** — directly create traces, generations, spans. Slightly richer because it knows about LLM-specific concepts natively.

Mix and match: use OTel for general spans and Langfuse SDK for LLM-specific generations.

## 5. Dashboards

In-product:

- Trace explorer with full span timelines.
- Sessions view (multi-turn conversations).
- Cost / usage analytics — by user, model, prompt.
- Evaluations — run-by-run comparisons.
- Prompt management — version diffs, usage statistics.
- Custom dashboards.

Outside Langfuse: ClickHouse and Postgres are queryable, so you can build BI dashboards in Looker / Hex / Metabase against the data.

## 6. Best Practices

- **Use Langfuse's prompt registry from day one.** Reference by ID and version in every LLM call. Powerful for A/B and rollback.
- **Datasets are versioned too.** Treat your eval dataset like code — annotated, reviewed, shipped.
- **Score every run.** Even a default `score: null` is more useful than no score at all; lets you join feedback later.
- **Use the SDK's `update_current_observation`** to attach metadata after the fact (e.g., user feedback received async).
- **Self-host if compliance matters.** Multi-tenant SaaS can be fine; for highly regulated workloads, the self-host story is mature.

## 7. Production Considerations

- **Scale**: ClickHouse handles billions of spans; the bottleneck is usually Postgres for prompt / metadata operations. Tune accordingly.
- **Cost**: SaaS plans tier on traces / month and seat count. Self-host pays itself back at moderate scale.
- **Multi-tenant**: project-per-tenant works at small scale; for true multi-tenancy with strict isolation, self-host with one Langfuse instance per tenant or use the enterprise `tenant_id`-aware deployment patterns.
- **Compliance**: SOC 2 (cloud); BYOC and self-host options for data residency and HIPAA scenarios.
- **Lock-in**: low. Open source means you can take your data with you. Trace shape is OTel-compatible.

## Common pitfalls

- **Over-using Langfuse SDK at the expense of OTel.** Mix; don't replace.
- **Self-hosted Postgres on too-small a node.** Pre-scale; spans pile up faster than you expect.
- **Eval datasets that drift from production.** Refresh from production traces weekly.

## Further reading

- [Tracing](../../observe/tracing/), [Continuous Learning](../../improve/continuous-learning/).
- Langfuse docs: `langfuse.com`.
