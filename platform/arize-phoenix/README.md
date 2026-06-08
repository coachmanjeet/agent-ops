# Arize Phoenix

> Open-source agent and ML observability with strong eval, drift detection, and a notebook-friendly UX. From the Arize team that's been doing ML monitoring before LLMs were the focus.

## 1. Overview

Phoenix is the open-source side of Arize's observability stack. Its sweet spot: teams who lean ML — they think about embeddings, drift, and evaluators as first-class concepts. It runs locally for development and self-hosts for production.

Strengths:
- OTel-native instrumentation (uses OpenInference, an OTel-based convention).
- Strong evaluation tooling: pre-built evaluators, custom evaluators, retrieval-specific evals.
- Drift and embedding analysis carried over from ML observability lineage.
- Notebook-first development experience.

Limits:
- UI is dense; can feel ML-heavy for teams from a pure software-engineering background.
- Self-hosted scaling at enterprise volume requires planning.
- Less prompt-management workflow than Langfuse / LangSmith.

## 2. Architecture

```mermaid
flowchart LR
    Agent[Agent<br/>OpenInference / OTel] --> Phoenix[Phoenix Server]
    Phoenix --> DB[(SQLite / Postgres)]
    Phoenix --> UI[Web UI · traces · evals · drift]
    Phoenix --> API[Datasets / experiments API]
    Eval[Evaluator runs] -.scored against.-> Phoenix
    classDef k fill:#0e1116,stroke:#3b82f6,color:#fff,rx:6,ry:6;
    class Agent,Phoenix,DB,UI,API,Eval k
```

## 3. Setup

1. `pip install arize-phoenix` for local development; container image for production.
2. Start Phoenix (`phoenix serve` or Docker).
3. Set OTLP endpoint to Phoenix (default `http://localhost:6006`).
4. Use OpenInference instrumentation for your framework (LangChain, LlamaIndex, OpenAI, etc.).
5. Or instrument manually with OTel and the OpenInference span attribute conventions.
6. Build datasets from spans; run evaluators; review in UI.

## 4. Instrumentation

OpenInference is Phoenix's OTel-based semantic-convention specifically for LLM / agent traces. Span attributes are aligned with the GenAI semconv direction. Practically, instrumentation often looks like:

- One auto-instrumentor call per framework you use.
- Manual spans for custom logic with OpenInference attributes.
- OTel collector in front of Phoenix at scale.

The OpenInference convention is portable — Phoenix isn't required to consume it.

## 5. Dashboards

In-product:
- Trace explorer with span tree view.
- Evaluations panel — pass rates, side-by-side runs.
- Embedding / cluster visualizations (Phoenix's distinctive feature).
- Drift detection panels for embeddings.
- Datasets / experiments.

External: Phoenix exposes data via SQL (Postgres/SQLite) or API; route to a warehouse for BI.

## 6. Best Practices

- **Use OpenInference, not Phoenix-specific attributes.** Keeps you portable.
- **Lean on the evaluator library.** Pre-built evaluators for hallucination, relevance, toxicity save weeks of work.
- **Cluster failures via embeddings.** Phoenix is unusually good at this; use it for triage.
- **Notebook-first development.** Build evaluators and explore traces in notebooks; promote to production once stable.
- **Pair Phoenix with a metric store.** Phoenix is great for traces and evals; not the right home for high-cardinality metrics.

## 7. Production Considerations

- **Scale**: Postgres backend; tune indexing for high-volume trace ingestion. Many teams use it primarily for development plus sampled production.
- **Cost**: OSS; infra costs are yours.
- **Multi-tenant**: project-based separation; for strict isolation, instance-per-tenant.
- **Compliance**: self-host fully; data never leaves your boundary if you don't want it to.
- **Lock-in**: low. OpenInference is portable; data lives in your DB.

## Common pitfalls

- **Phoenix as the only metric store.** Use it for traces and evals; pair with Prometheus / Datadog for metrics.
- **Single SQLite in production.** Move to Postgres early.
- **Self-hosted UI exposed publicly without auth.** Authentication is a deployment concern.

## Further reading

- [Tracing](../../observe/tracing/), [Continuous Learning](../../improve/continuous-learning/).
- Phoenix docs: `phoenix.arize.com`.
- OpenInference: github.com/Arize-ai/openinference.
