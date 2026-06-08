# LangGraph

> Stateful graph-based orchestration from the LangChain team. Excels at complex agent workflows where state, branching, and human-in-the-loop are first-class.

## 1. Overview

LangGraph models agent workflows as state graphs. Each node is a function (often a LangChain chain or LLM call); edges encode transitions. State persists across nodes; the graph supports branching, loops, and resume-from-state semantics.

Strengths:
- Explicit graph structure makes complex workflows debuggable.
- Built-in checkpointing — you can pause, inspect, and resume.
- Tight LangSmith integration for tracing.
- Human-in-the-loop primitives.

Limits:
- More machinery than a simple agent loop. Don't pick this for one-step agents.
- Python-first; JS support exists but lags.
- Operational maturity work falls on you (cost ceilings, idempotency, etc.).

## 2. Architecture

```mermaid
flowchart LR
    User[User] --> Entry[Entry node]
    Entry --> Node1[Node: classify]
    Node1 -->|intent A| Node2[Node: handle A]
    Node1 -->|intent B| Node3[Node: handle B]
    Node2 --> Tool[Tool node]
    Tool --> End[End]
    Node3 --> End
    State[(Checkpointer<br/>SQLite / Postgres)] -.checkpoints.-> Entry
    State -.checkpoints.-> Node1
    State -.checkpoints.-> Tool
    classDef k fill:#0e1116,stroke:#3b82f6,color:#fff,rx:6,ry:6;
    class Entry,Node1,Node2,Node3,Tool,End,State k
```

## 3. Setup

1. `pip install langgraph` (and `langchain-*` packages for the underlying calls).
2. Define the state schema (a typed dict).
3. Define nodes as functions over state.
4. Define edges (static or conditional).
5. Choose a checkpointer (in-memory for dev; SQLite/Postgres for production).
6. Wire LangSmith or Langfuse for tracing.
7. Add operational rails: cost cap, hard timeout, loop detection.

## 4. Instrumentation

LangSmith integration is automatic when `LANGCHAIN_TRACING_V2=true`. Each node becomes a span; the graph structure is preserved.

For non-LangSmith stores, OTel:

- One trace root span per graph invocation.
- One span per node execution.
- State diff captured as span attributes (with redaction).

## 5. Dashboards

Useful panels for LangGraph specifically:

- Path frequency — which node-to-node paths are hot?
- Path latency — which paths are slow?
- Loop detection — runs that re-entered the same node N times.
- Checkpointed-but-not-resumed — paused workflows piling up.
- Tool-call distribution per node.

## 6. Best Practices

- **Keep state schemas typed.** Avoid `dict[str, Any]` for state; explicit types catch a class of bugs.
- **Idempotent nodes.** A node should produce the same output for the same input state — supports retries and replays.
- **Bound the graph.** Add a step counter to state; transition to a terminal "max-steps reached" node above a cap.
- **Checkpoint into Postgres** in production. SQLite is fine in development; doesn't scale.
- **Pair human-in-the-loop with explicit timeouts.** A human-pause that never gets a response is a leaked workflow.
- **Version graphs.** Every graph definition has a version; traces carry it.

## 7. Production Considerations

- **Scale**: graph execution is Python-side. State volume grows with usage; partition checkpointer storage.
- **Cost**: longer graphs = more LLM calls. Per-graph cost ceiling essential.
- **Multi-tenant**: ensure state and checkpointer are tenant-scoped.
- **Compliance**: state can contain PII; redact before checkpointing.
- **Lock-in**: low for graph code; medium if you adopt LangSmith Hub for everything.

## Common pitfalls

- **Unbounded loops.** Add the step counter.
- **State bloat.** Keep state minimal; don't accumulate raw history forever.
- **Checkpoint store running out of space.** Add retention.
- **Treating LangGraph as a one-shot agent.** Use the graph structure; don't hide it under simple "agent.run()" semantics.

## Further reading

- [Multi-Agent Routing](../../improve/playbooks/multi-agent-routing.md).
- [Workflow Agent Example](../../examples/workflow-agent/).
- LangGraph docs: `langchain-ai.github.io/langgraph/`.
