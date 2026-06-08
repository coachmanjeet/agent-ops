# LangSmith

> SaaS observability and evaluation tightly integrated with LangChain and LangGraph. The deepest native integration if you're already on the LangChain stack.

## 1. Overview

LangSmith is LangChain's commercial observability product. Its strongest pull: if you're using LangChain or LangGraph, instrumentation is essentially free — every chain, agent, and node gets traced automatically with no code changes.

Strengths:
- Zero-touch instrumentation for LangChain / LangGraph code.
- Strong dataset, experiment, and prompt-hub workflows.
- Online evaluators and feedback API.
- Polished UI for trace exploration.

Limits:
- SaaS-first; self-hosted offering exists for enterprise but is less common.
- Agent traces from non-LangChain code require manual instrumentation.
- Vendor lock-in is real if you adopt LangChain Hub for prompts.

## 2. Architecture

```mermaid
flowchart LR
    Agent[Agent<br/>LangChain / LangGraph or<br/>OTel-instrumented] --> Hooks[LangChain callbacks<br/>or LangSmith SDK]
    Hooks --> LS[LangSmith Cloud]
    LS --> UI[Web UI · projects · traces · datasets]
    LS --> API[Feedback / dataset / experiment API]
    classDef k fill:#0e1116,stroke:#3b82f6,color:#fff,rx:6,ry:6;
    class Agent,Hooks,LS,UI,API k
```

## 3. Setup

1. Sign up at smith.langchain.com.
2. Create an API key.
3. Set `LANGCHAIN_TRACING_V2=true`, `LANGCHAIN_API_KEY=...`, `LANGCHAIN_PROJECT=<name>`.
4. If using LangChain / LangGraph: instrumentation is automatic.
5. If not: use the LangSmith SDK to create traces and runs explicitly.
6. Create a dataset; build an experiment; start running evals.

## 4. Instrumentation

- **LangChain auto-instrumentation** captures every chain, agent, tool, retriever, model call. The richest native trace shape on the market.
- **LangSmith SDK** lets you create runs / traces explicitly from any code — useful for non-LangChain agents or for hybrid stacks.
- **OTel** ingestion is supported but historically not as deep as native callbacks.

For multi-agent systems on LangGraph, the trace shape captures graph nodes and edges natively — easier to debug than in most other tools.

## 5. Dashboards

In-product:
- Project-level dashboards with run rate, error rate, latency, cost.
- Trace search with rich filters (intent, prompt, tags, scores).
- Datasets / experiments with side-by-side comparison views.
- Feedback inbox; annotation queues.
- Prompt Hub for versioned prompts (cloud-hosted).

For external dashboards, the LangSmith API exposes runs and datasets — you can pull into a warehouse for BI.

## 6. Best Practices

- **Use tags aggressively.** `tags=["v17", "prod", "tenant_X"]` makes filtering trivial.
- **Score runs early.** Online quality signals via `client.create_feedback(run_id, ...)`.
- **Datasets from prod.** LangSmith makes "promote this trace to a dataset case" a one-click action — use it weekly.
- **Run experiments**, not ad-hoc evals. The experiment construct is queryable, comparable, and historical.
- **Don't put prompts only in LangChain Hub.** If you switch later, you'll want them somewhere portable too.

## 7. Production Considerations

- **Scale**: cloud-hosted; managed for you. Throughput limits depend on plan.
- **Cost**: per-trace pricing; can become expensive at high QPS without sampling.
- **Multi-tenant**: project-per-tenant pattern works; org-level access controls available.
- **Compliance**: SOC 2 in cloud; self-hosted offering for stricter requirements.
- **Lock-in**: medium-high if you adopt Prompt Hub and proprietary tags. Tracing itself is portable.

## Common pitfalls

- **Sampling forgotten.** Default-on tracing for every chain run gets expensive fast.
- **Mixing OTel and LangChain callbacks** without coordination produces duplicate spans.
- **Prompt Hub as the only prompt store.** Maintain a portable copy.

## Further reading

- [Tracing](../../observe/tracing/), [Optimization](../../improve/optimization/), [Continuous Learning](../../improve/continuous-learning/).
- LangSmith docs: `docs.smith.langchain.com`.
