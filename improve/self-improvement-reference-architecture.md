# Self-Improvement Reference Architecture

A complete picture of the components in a Stage 4–5 self-improvement system, vendor-neutral, with concrete tool placement.

```mermaid
flowchart TB
    subgraph RT[Agent Runtime]
        A[Agent]
        OTel[OTel SDK]
    end
    subgraph TS[Telemetry & Storage]
        TraceStore[Trace Store<br/>Langfuse / Phoenix / LangSmith]
        LogStore[Log Store<br/>Loki / Datadog / Splunk]
        MetricStore[Metric Store<br/>Prometheus / Datadog]
        DW[(Warehouse<br/>Snowflake / BigQuery)]
    end
    subgraph Capture[Feedback Capture]
        UI[User UI<br/>thumbs / forms]
        SME[SME Annotation UI]
        Outcome[Outcome Connector<br/>CRM / ticketing]
        Judge[Online LLM Judge]
    end
    subgraph Mining[Mining & Analysis]
        Cluster[Failure Clusterer]
        Drift[Drift Detector]
        ABComp[A/B Comparator]
    end
    subgraph Lib[Improvement Library]
        Suite[Eval Suite Datasets]
        PromptReg[Prompt Registry]
        ToolReg[Tool Registry]
        ModelReg[Model / Routing Config]
    end
    subgraph Engine[Improvement Engine]
        Suggester[LLM Suggester]
        Tuner[Auto-Tuner<br/>K · TTL · sampling]
        Validator[Eval Validator]
    end
    subgraph Gate[Release Gate]
        Review[Author Review UI]
        Deploy[Gradual Rollout Controller]
        Audit[Audit Log]
    end

    A --> OTel
    OTel --> TraceStore
    OTel --> LogStore
    OTel --> MetricStore
    UI --> TraceStore
    SME --> TraceStore
    Outcome --> TraceStore
    Judge --> TraceStore

    TraceStore --> DW
    LogStore --> DW
    MetricStore --> DW

    DW --> Cluster
    DW --> Drift
    DW --> ABComp

    Cluster --> Suite
    Cluster --> Suggester
    Drift --> Suggester
    ABComp --> Suggester

    PromptReg --> Suggester
    ToolReg --> Suggester
    ModelReg --> Tuner

    Suggester --> Validator
    Tuner --> Validator
    Validator --> Review
    Review --> Deploy
    Deploy --> A
    Deploy --> Audit

    classDef rt fill:#0e1116,stroke:#3b82f6,color:#fff,rx:6,ry:6;
    classDef ts fill:#0e1116,stroke:#10b981,color:#fff,rx:6,ry:6;
    classDef cap fill:#0e1116,stroke:#f59e0b,color:#fff,rx:6,ry:6;
    classDef mi fill:#0e1116,stroke:#a78bfa,color:#fff,rx:6,ry:6;
    classDef lib fill:#0e1116,stroke:#ef4444,color:#fff,rx:6,ry:6;
    classDef eng fill:#0e1116,stroke:#06b6d4,color:#fff,rx:6,ry:6;
    classDef gt fill:#0e1116,stroke:#84cc16,color:#fff,rx:6,ry:6;
    class A,OTel rt
    class TraceStore,LogStore,MetricStore,DW ts
    class UI,SME,Outcome,Judge cap
    class Cluster,Drift,ABComp mi
    class Suite,PromptReg,ToolReg,ModelReg lib
    class Suggester,Tuner,Validator eng
    class Review,Deploy,Audit gt
```

## Components

### Telemetry & Storage

The data plane. Owned by platform; agents emit, the platform stores. Detailed in [`../observe/`](../observe/).

| Component | Choices |
|---|---|
| Trace store | Langfuse, LangSmith, Arize Phoenix, Datadog APM |
| Log store | Loki, Datadog Logs, Splunk |
| Metric store | Prometheus, Mimir, Datadog Metrics |
| Warehouse | Snowflake, BigQuery, Databricks, Redshift |

The warehouse exists to serve analytical queries that the operational stores can't. See [`../observe/analytics/`](../observe/analytics/).

### Feedback Capture

Multiple sources, one schema. Detailed in [`feedback/`](feedback/).

- **User UI** — thumbs, ratings, free-text. Capture in product surface; emit to trace store.
- **SME annotation UI** — internal tool over the trace store; rubric-driven labelling.
- **Outcome connector** — pulls signals from downstream systems (CRM resolution, ticketing).
- **Online LLM Judge** — runs against a sample of live traces.

### Mining & Analysis

Turns raw signal into actionable patterns.

- **Failure clusterer** — embeds and clusters failure traces; surfaces top clusters weekly.
- **Drift detector** — alerts when a key metric (tokens-per-run, quality, cost-per-success) trends adversely.
- **A/B comparator** — when two prompt or model versions run in parallel, computes per-route quality / cost / latency deltas with significance.

### Improvement Library

The artifacts that can be tuned. Each is its own versioned, owned thing.

- **Eval suite datasets** — production-derived + synthetic + adversarial + frozen.
- **Prompt registry** — every prompt with ID, version, hash, owner.
- **Tool registry** — every tool with schema, SLA, owner, version.
- **Model / routing config** — declarative, reviewable, audited.

### Improvement Engine

The components that *propose* changes.

- **LLM Suggester** — given a failure cluster, proposes a prompt diff or routing rule change.
- **Auto-Tuner** — adjusts narrow, bounded dimensions (cache TTL, top-K, sampling rate) within explicit bounds.
- **Eval Validator** — runs proposals against the eval suite; only forwards wins.

### Release Gate

The components that *deploy* changes safely.

- **Author Review UI** — diff + eval delta + cost/latency impact + linked production traces.
- **Gradual Rollout Controller** — feature flags, traffic splits, halt-on-regression.
- **Audit Log** — append-only record of every proposal, decision, and rollout.

## Data flows

### Flow A — Telemetry to dashboards (continuous)

`Agent → OTel → Trace/Log/Metric stores → Dashboards`

This is the foundation. All other flows depend on it. See [`../observe/`](../observe/).

### Flow B — Feedback to trace (event-driven)

`User / SME / Outcome / Judge → feedback event → joined to trace by run_id`

Detailed in [`feedback/`](feedback/).

### Flow C — Mining (weekly)

`Trace store + Warehouse → Clusterer / Drift Detector → reports → top problems list`

Triggered weekly or on-demand. Outputs feed Flow D.

### Flow D — Suggestion (per problem)

`Top problem → Suggester (LLM) → candidate change → Validator (eval) → if win, Author Review UI`

### Flow E — Deployment (per approved change)

`Approved change → Rollout Controller → 5% traffic → 50% → 100% (with halt-on-regression) → Audit Log`

### Flow F — Auto-tune (continuous, bounded)

`Tuner → small bounded change → Validator → auto-apply if within bounds → Audit Log`

## Build vs buy

Most components have OSS / vendor options. The choice depends on your scale, compliance posture, and existing stack.

| Component | Buy candidates | Build candidates |
|---|---|---|
| Trace store | Langfuse Cloud, LangSmith, Datadog | Langfuse self-host, Phoenix, custom on warehouse |
| Eval framework | Langfuse, LangSmith, Phoenix, Patronus | Custom on Pytest + LLM-judge |
| Annotation UI | Argilla, Label Studio, Langfuse | Custom |
| Suggester | Custom (just an LLM call against trace cluster) | n/a |
| Auto-tuner | n/a | Custom (small Python service) |
| Audit log | Existing audit infra | Custom append-only table in warehouse |

A useful rule: **buy the trace store, build the suggester.** Trace stores have hard problems already solved (sampling, scale, search). Suggesters are mostly prompt engineering — buying a closed-source one obscures the most important loop in your system.

## Compliance and safety

This architecture handles user data at every step. It must be designed accordingly:

- Redaction at SDK, not retroactive.
- Per-tenant data isolation in feedback / warehouse.
- Right-to-be-forgotten propagates through eval suites and audit logs.
- Suggester prompts and outputs are auditable.
- Auto-applied changes never touch user-visible behavior, ever.

See [`../operate/governance-security-compliance/`](../operate/governance-security-compliance/) and [`../operate/governance-framework.md`](../operate/governance-framework.md).

## Anti-patterns

- **Single store, no warehouse.** The trace store and the warehouse have different jobs.
- **Coupling the suggester to its own outputs.** Always join its proposals to the *original* production traces, not its prior suggestions.
- **No audit log.** Every change must be bisectable.
- **Auto-applied policy or guardrail changes.** Never. Human approval, always.

## Further reading

- [Feedback Loop Architectures](feedback-loop-architectures.md) — the simpler pattern catalog.
- [Self-Improving Systems](self-improving-systems/) — principles and pitfalls.
- [Continuous Learning](continuous-learning/) — eval cadence.
