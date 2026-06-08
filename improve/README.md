# Improve

> The agent in production today is not the agent you ship next quarter. The Improve pillar is how you turn telemetry, feedback, and evaluation into a continuously better system.

## The loop

```mermaid
flowchart LR
    Prod[Production runs] --> Sig[Signal capture<br/>traces · logs · feedback]
    Sig --> Eval[Eval suite<br/>offline + online]
    Eval --> Triage[Triage<br/>regressions · ideas]
    Triage --> Change[Change set<br/>prompt · workflow · model · retrieval]
    Change --> Stage[Staging eval]
    Stage --> Release[Gated release]
    Release --> Prod
    classDef k fill:#0e1116,stroke:#3b82f6,color:#fff,rx:6,ry:6;
    class Prod,Sig,Eval,Triage,Change,Stage,Release k
```

Every step in this loop is a place teams skip. The skips compound.

## Sub-topics

| Sub-topic | What's in it |
|---|---|
| [`feedback/`](feedback/) | Capturing human, automated, and outcome feedback as first-class signals |
| [`optimization/`](optimization/) | Prompt, workflow, model-routing, and retrieval optimization patterns |
| [`self-improving-systems/`](self-improving-systems/) | Trace-driven and feedback-driven loops; the safety rails on auto-improvement |
| [`continuous-learning/`](continuous-learning/) | Production data → eval → release cadence |

## Playbooks

Per-pattern, applied playbooks for the most common improvement work:

- [`playbooks/prompt-optimization.md`](playbooks/prompt-optimization.md)
- [`playbooks/tool-call-optimization.md`](playbooks/tool-call-optimization.md)
- [`playbooks/rag-optimization.md`](playbooks/rag-optimization.md)
- [`playbooks/multi-agent-routing.md`](playbooks/multi-agent-routing.md)
- [`playbooks/cost-and-latency.md`](playbooks/cost-and-latency.md)

## Standalone deliverables

- [Feedback Loop Architectures](feedback-loop-architectures.md) — four reference patterns from simplest to most automated.
- [Self-Improvement Reference Architecture](self-improvement-reference-architecture.md) — the full system view.
- [Optimization Scorecard](optimization-scorecard.md) — measure your improvement velocity.

## Principles

The Improve pillar has more failure modes than the Observe pillar, because changing a system is more dangerous than watching it. These principles keep teams out of trouble.

### 1. Signal before model

It's tempting to ask "should we switch to a smarter model?" before "do we know what's actually failing?" Resist. The largest gains in the first six months come from better signal capture, not better models.

### 2. Evals before prompts

Ship the eval suite before you ship a prompt change. A prompt change without an eval is a prayer.

### 3. Production traces > synthetic eval data

Your eval suite should be **70% real production traces** and 30% synthetic edge cases. Synthetic eval suites measure how good you are at gaming your synthetic suite.

### 4. Small, measured, frequent

A single 800-line prompt rewrite is unsafe. Three small changes in three releases, each with their own eval delta, are safe and far easier to roll back.

### 5. The system optimizes the system

The best improvements are *enabled* by the system, not authored manually. Auto-suggested prompt revisions, auto-flagged drifting traces, auto-rerun evals. But always with a human approval gate at release.

### 6. Optimize for the tail

Most agent runs are easy. The improvement opportunities live in the long-tail failures — the 5% where the agent gets confused, loops, or hallucinates. Sample these aggressively.

## What good looks like

```mermaid
flowchart TB
    Trace[Production traces] -->|sampled high-cost / errors / thumbs_down| EvalQ[Eval queue]
    Feedback[User feedback] -->|annotations| EvalQ
    Judge[LLM-as-judge<br/>online] --> EvalQ
    EvalQ --> EvalRun[Eval suite run]
    EvalRun --> ScoreDelta[Score delta vs baseline]
    ScoreDelta -->|regression| Author[Author notified]
    ScoreDelta -->|improvement candidate| Promote[Staging eval]
    Promote -->|passes| Gate[Release gate]
    Gate -->|approved| Deploy[Deploy]
    Deploy --> Trace
    classDef good fill:#0e1116,stroke:#3b82f6,color:#fff,rx:6,ry:6;
    class Trace,Feedback,Judge,EvalQ,EvalRun,ScoreDelta,Author,Promote,Gate,Deploy good
```

A team that's mature on this pillar:

- Never ships a prompt without a paired eval delta.
- Has eval suites where most cases came from production failures (not the team's imagination).
- Knows the cost-per-success of each agent and is shipping changes that lower it.
- Has automated quality regression detection at the `agent.version` level.
- Runs A/B comparisons in production for non-trivial prompt or model changes.

## What bad looks like

- **Vibes-driven prompts.** Engineers tweak the prompt because "it feels better."
- **Eval suite of last quarter.** Static, never updated, doesn't reflect what users actually ask.
- **No A/B.** Two prompt versions but only one in production. You'll never know which is better.
- **Model swap with no measurement.** "We moved to a cheaper model — looks fine?"
- **Improvement work disconnected from operations.** The author has no idea their prompt change was the cause of last week's incident.

## How to use this pillar

- **Net-new agent.** Read [`feedback/`](feedback/) and [`continuous-learning/`](continuous-learning/) before launch. Bake feedback capture in from day one.
- **Existing agent, no eval.** Start with [`continuous-learning/`](continuous-learning/) — build the eval-from-production loop first.
- **Existing agent, eval exists.** Read [`optimization/`](optimization/) and pick the playbook that fits the bottleneck.
- **Want to automate.** Read [`self-improving-systems/`](self-improving-systems/) — including the safety rails.

---

*Next pillar:* [`operate/`](../operate/) — running the system safely at scale.
