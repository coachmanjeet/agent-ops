# Example — Workflow Agent

A stateful, multi-step workflow with branching and (possibly) human-in-the-loop. Modeled as a graph (LangGraph or similar) with checkpointed state.

## Problem statement

The task takes multiple steps over minutes or hours: collect inputs → call APIs → branch on results → wait for approval → take final action. The agent must survive crashes, resume from checkpoints, and pause for humans.

Examples: onboarding workflows, document-processing pipelines, multi-step approval flows.

## System diagram

```mermaid
flowchart LR
    Start[Start] --> Collect[Collect inputs]
    Collect --> Validate[Validate]
    Validate -->|valid| Call1[API call 1]
    Validate -->|invalid| AskUser[Ask user]
    AskUser --> Collect
    Call1 --> Decide{Branch}
    Decide -->|path A| Call2[API call 2]
    Decide -->|path B| Approve[Human approval]
    Approve -->|yes| Call2
    Approve -->|no| End[End: rejected]
    Call2 --> End2[End: complete]
    State[(Checkpointer)] -.persists state.-> Collect
    State -.-> Validate
    State -.-> Call1
    State -.-> Decide
    State -.-> Approve
    classDef k fill:#0e1116,stroke:#3b82f6,color:#fff,rx:6,ry:6;
    class Start,Collect,Validate,AskUser,Call1,Decide,Call2,Approve,End,End2,State k
```

## Telemetry plan

Each node is a span. The whole workflow run is a trace.

Workflow-specific attributes:
- `workflow.id`, `workflow.version`.
- `workflow.node` per node span.
- `workflow.step.index` — incrementing step counter.
- `workflow.checkpoint.id` — checkpoint that captured state at this point.
- `workflow.path` — full path taken (`[collect, validate, call1, decide, approve, call2]`).
- `workflow.status` — `running`, `paused`, `complete`, `aborted`.

For human-in-the-loop nodes:
- `workflow.pause.reason` — why we paused.
- `workflow.pause.duration_ms` — how long we waited.

## Monitoring & alerting plan

SLOs:
- Workflow completion rate: ≥ 95% of started workflows reach a terminal state.
- Per-path latency: track separately for the common paths.
- Stuck-workflow rate: < 1% of workflows in `paused` state for > X hours without resolution.

Alerts:
- Stuck workflows: paused beyond expected wait time.
- Checkpointer error rate: any state-save failure is an immediate concern.
- Loop / replay: same node executed > N times in one workflow.
- Cost ceiling: per-workflow cost cap.

Dashboards add:
- Completion rate by path.
- Average / p95 latency by path.
- Pause-duration distribution.
- Currently-paused workflow count over time (an unbounded backlog is bad).

## Optimization strategy

1. **Identify the slowest node.** Workflows usually have one bottleneck node; optimize that first.
2. **Parallelize independent branches.** If two API calls are independent, run them concurrently.
3. **Cache idempotent reads.** Re-running a workflow shouldn't re-fetch invariant data.
4. **Compress checkpoint state.** State accumulates; prune what isn't load-bearing for resume.
5. **Tune human-pause timeouts.** Too short → unnecessary aborts; too long → leaked workflows.

## Reliability strategy

Mandatory:
- **Idempotent nodes.** Re-running a node with the same input must produce the same output (or at least the same outcome).
- **Checkpoint at every node boundary.** A crash mid-workflow resumes cleanly.
- **Hard cap on step count.** Prevents loops.
- **Hard cap on overall workflow age.** A workflow open > X days is aborted with explicit cleanup.
- **Human-pause timeouts** with explicit "no decision = " behavior (default: abort with notification, not silent expiration).

Recommended:
- Replayable from any checkpoint.
- Per-tenant checkpointer storage.
- Workflow versioning — old workflows continue on their old version; new ones use new.

## Reference platforms

- [`langgraph/`](../../platform/langgraph/) — graph + checkpointing.
- Temporal, Camunda — non-LLM workflow engines that pair with LLM agents.
- [`langsmith/`](../../platform/langsmith/) — graph trace visualization.

## Common pitfalls

- **Non-idempotent nodes.** Resume causes duplication.
- **Unbounded state.** Checkpointer fills disk.
- **No step cap.** Loop bug runs forever.
- **Human pause without timeout.** Workflow leaked indefinitely.
- **Schema-drift across versions.** A workflow checkpointed on v1 fails to resume on v2.
