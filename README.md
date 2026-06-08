<h1 align="center">AgentOps</h1>
<p align="center"><strong>Operating, Observing, and Continuously Improving AI Agents in Production</strong></p>

<p align="center">
  <a href="LICENSE"><img alt="License: Apache 2.0" src="https://img.shields.io/badge/license-Apache%202.0-blue.svg"></a>
  <a href="CONTRIBUTING.md"><img alt="PRs Welcome" src="https://img.shields.io/badge/PRs-welcome-brightgreen.svg"></a>
  <img alt="Status" src="https://img.shields.io/badge/status-active-success.svg">
  <img alt="Vendor-neutral" src="https://img.shields.io/badge/stance-vendor--neutral-informational.svg">
</p>

> **AgentOps** is the discipline of running AI agents in production with the same rigor that DevOps brought to applications, SRE brought to services, and MLOps brought to models. This repository is the open-source playbook for that discipline — a vendor-neutral collection of frameworks, reference architectures, checklists, and platform guides for operating agents at scale.

---

## Table of Contents

1. [What is AgentOps?](#what-is-agentops)
2. [Why AgentOps Matters](#why-agentops-matters)
3. [The Observe → Improve → Operate Framework](#the-observe--improve--operate-framework)
4. [AgentOps Reference Architecture](#agentops-reference-architecture)
5. [Repository Structure](#repository-structure)
6. [Learning Path](#learning-path)
7. [Production Checklist (Condensed)](#production-checklist-condensed)
8. [Recommended Tools](#recommended-tools)
9. [Contributing](#contributing)
10. [License](#license)

---

## What is AgentOps?

**AgentOps** is the practice of operating AI agents — single-agent and multi-agent systems built on LLMs — once they leave the lab. It covers everything that happens *after* the agent is deployed:

- **Observability** — distributed traces across LLM calls, tool calls, retrievals, and sub-agents.
- **Telemetry** — structured logs, metrics, and analytics on cost, latency, quality, and tokens.
- **Monitoring & Alerting** — SLOs and alerts that page the right person when an agent regresses.
- **Continuous Improvement** — feedback loops, evaluation, prompt and workflow optimization.
- **Reliability Engineering** — guardrails, retries, fallbacks, circuit breakers, chaos testing.
- **Governance, Security, Compliance** — policy enforcement, audit, privacy, and trust.

If DevOps is the operations counterpart of software development, and MLOps is the operations counterpart of machine learning, then **AgentOps is the operations counterpart of agentic AI**.

## Why AgentOps Matters

Agents are different from traditional services in three ways that break the assumptions of legacy ops practices:

1. **Non-determinism is the default, not the exception.** A single agent run involves dozens of model calls, tool invocations, and conditional branches. The same input can produce different outputs. Traditional uptime metrics (200/500 ratios, p95 latency) miss the failure modes that matter — wrong answers, hallucinated tool calls, infinite loops, runaway cost.
2. **Cost is a first-class operational signal.** A single misconfigured agent can spend $10,000 in tokens overnight. Cost dashboards belong next to latency dashboards.
3. **The system improves itself — if you let it.** Production traces, user feedback, and outcome data feed evaluation, which feeds prompt and workflow updates, which feed the next deploy. The feedback loop is the product.

AgentOps exists because the practitioner literature for these problems is fragmented across vendor blogs, framework READMEs, and Twitter threads. This repository consolidates it.

---

## The Observe → Improve → Operate Framework

Three pillars, one loop.

```mermaid
flowchart LR
    O[Observe<br/>traces · logs · metrics<br/>monitoring · analytics]
    I[Improve<br/>feedback · optimization<br/>self-improvement · learning]
    P[Operate<br/>reliability · debugging<br/>guardrails · governance]

    O -->|signals| I
    I -->|releases| P
    P -->|production reality| O

    classDef pillar fill:#0e1116,stroke:#3b82f6,stroke-width:2px,color:#fff,rx:8,ry:8;
    class O,I,P pillar
```

**Observe** — the data layer. You can't improve or operate what you can't see. Start here.

**Improve** — the learning layer. Production data and feedback drive prompt, workflow, model, and routing changes. The agent gets better over time.

**Operate** — the reliability and trust layer. Guardrails, on-call, governance. Keep the agent useful, safe, and within policy at scale.

> Each pillar has a deep-dive folder: [`observe/`](observe/) · [`improve/`](improve/) · [`operate/`](operate/)

---

## AgentOps Reference Architecture

A vendor-neutral picture of the components every agent platform team eventually builds or buys.

```mermaid
flowchart TB
    subgraph Runtime["Agent Runtime"]
        direction TB
        A1[Planner / Router]
        A2[LLM Calls]
        A3[Tool Calls]
        A4[RAG Retrieval]
        A5[Sub-Agents]
    end

    subgraph Telemetry["Telemetry Collection (OpenTelemetry)"]
        T1[Spans + Attributes]
        T2[Structured Logs]
        T3[Metrics]
    end

    subgraph Observability["Observability Layer"]
        OB1[Trace Store<br/>Langfuse · Phoenix · LangSmith]
        OB2[Metrics Store<br/>Prometheus · Datadog]
        OB3[Dashboards & Alerts<br/>Grafana · Datadog]
    end

    subgraph Feedback["Feedback Capture"]
        F1[Human Annotations]
        F2[User Signals<br/>thumbs · resolved · escalated]
        F3[LLM-as-Judge]
        F4[Outcome Metrics]
    end

    subgraph Improvement["Improvement Engine"]
        I1[Eval Suites]
        I2[Prompt / Workflow Optimizer]
        I3[Model Router Tuning]
        I4[Release Gate]
    end

    subgraph Governance["Policy & Governance"]
        G1[Input Guardrails]
        G2[Output Guardrails]
        G3[Audit Log]
        G4[Compliance Reports]
    end

    Runtime -->|emit| Telemetry
    Telemetry --> Observability
    Observability --> Feedback
    Observability --> Improvement
    Feedback --> Improvement
    Improvement -->|new prompts/workflows| Runtime
    Runtime -.policy checks.-> Governance
    Governance -.block / allow / log.-> Runtime
    Governance --> Observability
```

The same picture, but as a lifecycle:

```mermaid
sequenceDiagram
    autonumber
    participant U as User
    participant A as Agent Runtime
    participant T as Telemetry
    participant O as Observability
    participant F as Feedback / Eval
    participant I as Improvement Engine

    U->>A: Request
    A->>A: Plan, call LLM, tools, retrieve
    A-->>T: spans, logs, metrics
    A-->>U: Response
    U-->>F: rating / outcome
    T->>O: stream
    O->>F: traces for review
    F->>I: signals
    I->>A: updated prompts / routes / models
    Note over A,I: Loop runs continuously
```

> Deeper diagrams — telemetry zoom-in, feedback loop, governance flow — live in the pillar folders.

---

## Repository Structure

```text
agent-ops/
├── README.md                ← you are here
├── LICENSE                  ← Apache 2.0
├── CONTRIBUTING.md
├── CODE_OF_CONDUCT.md
│
├── observe/                 ← traces, logs, metrics, dashboards, monitoring, alerting, analytics
│   ├── tracing/
│   ├── logging/
│   ├── metrics/
│   ├── dashboards/
│   ├── monitoring-and-alerting/
│   └── analytics/
│
├── improve/                 ← feedback, optimization, self-improving systems, continuous learning
│   ├── feedback/
│   ├── optimization/
│   ├── self-improving-systems/
│   ├── continuous-learning/
│   └── playbooks/
│
├── operate/                 ← reliability, incidents, debugging, guardrails, resilience, governance
│   ├── reliability/
│   ├── incident-management/
│   ├── debugging/
│   ├── guardrails/
│   ├── resilience/
│   └── governance-security-compliance/
│
├── platform/                ← per-vendor integration guides
│   ├── opentelemetry/  langfuse/  langsmith/  arize-phoenix/
│   ├── agentforce/  crewai/  langgraph/  openai-agents-sdk/
│   └── grafana/  datadog/
│
├── examples/                ← architecture-only walkthroughs
│   ├── single-agent/  multi-agent/  rag-application/  workflow-agent/
│   └── customer-support-agent/  sales-agent/  it-operations-agent/  autonomous-workflow/
│
└── assets/                  ← shared diagrams, images, source files
```

---

## Learning Path

The repository is built to be read in roughly this order. You can skip around — but if you've never operated an agent in production before, the path below avoids the most common pitfalls.

| Stage | Audience | Read this | Walks away with |
|---|---|---|---|
| **1. Why** | Anyone | This README · [`observe/`](observe/) intro | A shared vocabulary and the **Observe → Improve → Operate** mental model |
| **2. See** | Agent author | [`observe/tracing/`](observe/tracing/) · [`observe/logging/`](observe/logging/) | Traces wired up, structured logs flowing, can answer "what just happened?" |
| **3. Measure** | Agent author + platform | [`observe/metrics/`](observe/metrics/) · [`observe/metrics-catalog.md`](observe/metrics-catalog.md) | A 10-metric starter set instrumented and dashboarded |
| **4. Watch** | Platform / SRE | [`observe/monitoring-and-alerting/`](observe/monitoring-and-alerting/) · [`observe/dashboards/`](observe/dashboards/) | First SLOs, first alerts, first dashboards in front of the right people |
| **5. Learn** | Agent author + PM | [`improve/feedback/`](improve/feedback/) · [`improve/continuous-learning/`](improve/continuous-learning/) | Feedback signals captured, evals running on production traces |
| **6. Improve** | Agent author | [`improve/optimization/`](improve/optimization/) · [`improve/playbooks/`](improve/playbooks/) | Prompt, workflow, and routing changes shipping based on data |
| **7. Run** | Platform / SRE | [`operate/reliability/`](operate/reliability/) · [`operate/incident-management/`](operate/incident-management/) | On-call rotation, severity matrix, response playbooks |
| **8. Govern** | Security / Trust | [`operate/guardrails/`](operate/guardrails/) · [`operate/governance-security-compliance/`](operate/governance-security-compliance/) | Policy framework, audit trail, compliance posture |
| **9. Mature** | Org leader | [`observe/maturity-model.md`](observe/maturity-model.md) · [`operate/production-readiness-checklist.md`](operate/production-readiness-checklist.md) | A roadmap from ad-hoc to optimized AgentOps practice |

---

## Production Checklist (Condensed)

The full version lives at [`operate/production-readiness-checklist.md`](operate/production-readiness-checklist.md). The eight items below are the minimum bar before exposing an agent to real users.

- [ ] **Traces** — every request emits an end-to-end trace with spans for the planner, each LLM call, each tool call, and each retrieval.
- [ ] **Cost & token tracking** — input/output/cached tokens are emitted per call and aggregated per request, per user, per agent.
- [ ] **Latency SLO** — p50, p95, p99 are measured; an SLO is set; an alert fires when it's violated.
- [ ] **Quality signal** — at least one online quality signal (user thumbs, resolution flag, LLM-as-judge) is captured per session.
- [ ] **Guardrails** — input and output guardrails block known-unsafe patterns and log every block.
- [ ] **Fallback** — every external dependency (LLM, tool, retrieval) has a defined fallback or graceful degradation path.
- [ ] **Runbook** — a documented response for the top three failure modes lives in the on-call channel.
- [ ] **Audit trail** — every agent action affecting external systems is logged with who, what, when, and why.

---

## Recommended Tools

Vendor-neutral. The right pick depends on your stack, scale, and budget. Detailed integration guides live under [`platform/`](platform/).

| Layer | Tool | When to reach for it |
|---|---|---|
| Telemetry standard | **OpenTelemetry** | Always. The semantic-conventions backbone everything else integrates with. |
| Agent-native traces | **Langfuse** | Open-source first, self-hostable, strong prompt + eval workflow. |
| Agent-native traces | **LangSmith** | If you're already on LangChain / LangGraph and want the deepest native integration. |
| Agent-native traces | **Arize Phoenix** | Open-source, strong eval and drift detection, good for ML-leaning teams. |
| Enterprise platform | **Agentforce Observability** | Salesforce / Data Cloud customers running Agentforce agents in production. |
| Multi-agent framework | **CrewAI** · **LangGraph** | Patterns for coordinating multiple agents — instrument with OTel. |
| Foundation SDK | **OpenAI Agents SDK** | Lightweight agent loop with built-in tracing hooks. |
| Metrics & dashboards | **Grafana** · **Datadog** | The dashboard layer in front of OTel / vendor-specific stores. |
| Generic logging | **Datadog** · **Splunk** · **Elastic** | Use what your org already runs — the schema matters more than the vendor. |

---

## Contributing

We welcome new sub-topics, playbooks, examples, platform integrations, and improvements to existing content. See [`CONTRIBUTING.md`](CONTRIBUTING.md) for the proposal process and the self-review checklist.

For larger structural changes (new top-level pillars, restructured pillar folders, new diagram conventions), open an issue first.

## License

[Apache License 2.0](LICENSE). Use the content in your blog, your docs, your internal wiki, your training material — please retain attribution and the license notice.

---

<p align="center"><em>Built by practitioners, for practitioners. Operate well.</em></p>
