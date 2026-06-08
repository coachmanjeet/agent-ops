# Platforms

> Vendor-neutral guides for the platforms most commonly used to operate AI agents. Each integration follows the same 7-section template so you can compare honestly.

## How to choose

The single biggest decision in agent observability is **OpenTelemetry vs. vendor-native SDKs**. We recommend OTel as the collection layer regardless of where you store traces — it's what every other tool integrates with, and it lets you avoid lock-in.

```mermaid
flowchart LR
    Agent[Agent Runtime] -->|OTel SDK| Collector[OTel Collector]
    Collector --> AS[Agent-native trace store]
    Collector --> Met[Metric store]
    Collector --> Log[Log store]
    AS --> Dash[Dashboards]
    Met --> Dash
    Log --> Dash
    classDef k fill:#0e1116,stroke:#3b82f6,color:#fff,rx:6,ry:6;
    class Agent,Collector,AS,Met,Log,Dash k
```

## Comparison snapshot

| Platform | Strength | Best for | OSS / SaaS | Vendor lock-in risk |
|---|---|---|---|---|
| [OpenTelemetry](opentelemetry/) | Standard, ubiquitous | Always — the collection layer | OSS | None |
| [Langfuse](langfuse/) | Agent-native, prompt + eval workflow | Open-source-first teams | OSS + SaaS | Low (self-hostable) |
| [LangSmith](langsmith/) | Deep LangChain / LangGraph integration | Teams already on LangChain | SaaS | Medium |
| [Arize Phoenix](arize-phoenix/) | Strong eval, drift, ML-leaning | Teams with ML ops culture | OSS | Low |
| [Agentforce Observability](agentforce/) | Salesforce-native, Data Cloud integration | Salesforce / Agentforce customers | SaaS | High (Salesforce ecosystem) |
| [CrewAI](crewai/) | Multi-agent framework | Multi-agent patterns | OSS | Low |
| [LangGraph](langgraph/) | Stateful multi-agent graphs | Complex agent workflows | OSS | Low |
| [OpenAI Agents SDK](openai-agents-sdk/) | Lightweight agent loop | Simpler single-agent systems | OSS | Low |
| [Grafana](grafana/) | Open-source dashboard layer | OSS observability stack | OSS + SaaS | Low |
| [Datadog](datadog/) | Enterprise APM with LLM observability | Enterprises already on Datadog | SaaS | High |

## How each guide is structured

For consistency, every platform README has these seven sections:

1. **Overview** — what the platform is, who built it, where it fits.
2. **Architecture** — a mermaid diagram of how it connects to the agent.
3. **Setup** — at a glance, the steps to get started.
4. **Instrumentation** — how to wire your agent to it (with the canonical schema in mind).
5. **Dashboards** — what's available, what's worth building.
6. **Best Practices** — what to do; what to avoid.
7. **Production Considerations** — scale, cost, multi-tenant, compliance, lock-in.

## A note on vendor neutrality

This repository names vendors when their behavior is distinctive. Strengths and weaknesses are described honestly. We don't recommend a single platform — we describe where each shines and where each strains.

If a section feels like a marketing brochure, file a PR.
