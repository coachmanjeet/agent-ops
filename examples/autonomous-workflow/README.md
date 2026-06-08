# Example — Autonomous Workflow

A long-running agent system with minimal human oversight. The hardest operational shape; the place where every reliability and governance lesson in this repository earns its keep.

## Problem statement

The agent runs end-to-end on a task without a human in the loop on every step: research a market, populate a report, file a draft PR, monitor a metric and act on it, run an overnight investigation. Wins compound (you don't pay a human for each step), but failures compound just as fast.

## System diagram

```mermaid
flowchart TB
    Trigger[Trigger<br/>schedule · event · request] --> Bound[Bounds check<br/>cost · time · scope]
    Bound -->|in bounds| Plan[Initial plan]
    Plan --> Loop[Execution loop<br/>plan · act · observe · replan]
    Loop --> Tools[Tools<br/>read · maybe-write]
    Loop --> Check[Bounds re-check]
    Check -->|over| Halt[Halt + notify]
    Check -->|in| Loop
    Loop --> Done[Final output]
    Done --> Report[Report + audit]
    Halt --> Report
    classDef k fill:#0e1116,stroke:#3b82f6,color:#fff,rx:6,ry:6;
    class Bound,Plan,Loop,Tools,Check,Halt,Done,Report k
```

## Telemetry plan

Standard, plus autonomous-workflow-specific:

- `autonomous.bounds.cost_remaining` — periodic gauge as the run consumes budget.
- `autonomous.bounds.time_remaining`.
- `autonomous.bounds.scope` — list of allowed tools / domains.
- `autonomous.replan.count` — how many replans this run.
- `autonomous.halt.reason` — when halted, why.

## Monitoring & alerting plan

SLOs (autonomous-specific):
- **Bounds compliance**: 100%. Any breach is a SEV-1.
- **Halt-on-time**: when halted, was the halt clean?
- **Outcome rate**: % of runs producing a usable result.
- Cost per run: stays within budget envelope.

Alerts:
- Bounds breach: page immediately.
- Replans exceeding norm (a runaway in disguise).
- Per-tool error during autonomous run: ticket immediately.
- Drift in tool-call distribution per run: weekly review.

Dashboards add:
- Run outcome distribution (complete / halted / errored).
- Time-to-completion histogram.
- Cost-per-run histogram.
- Halt-reason breakdown.

## Optimization strategy

Autonomous workflows optimize **correctness and bounds adherence** before speed or cost.

1. **Bounds first.** Cost cap, time cap, action-count cap, scope limits — non-negotiable.
2. **Reduce replan count.** Each replan is a chance to drift.
3. **Reduce action surface.** Fewer tools = less to go wrong.
4. **Pre-approve action templates.** "Filing a PR with template X" is safer than "agent decides."
5. **Continuous evaluation.** Each run is also an eval case; trends mater.

## Reliability strategy

Mandatory:

- **Hard bounds enforced** — at the runtime, not just in the prompt. Cost, time, scope, action count.
- **Bounds re-check between every action.** Not just at the start.
- **Halt-on-anomaly.** Tool returns unexpected error class → halt; revisit.
- **No mutating actions outside an approved template.** Free-form mutation is forbidden.
- **Idempotency keys everywhere.** Re-runs are inevitable.
- **Audit log with full timeline.** Every step the agent took, observable later.
- **Notification on halt.** A halted run gets human attention.
- **Resume from checkpoint** is *not* automatic — a human reviews before resume.

Recommended:

- **Adversarial eval suite** — does the agent propose unsafe actions when prompts are confused?
- **Quarterly red-team.** Try to escape the bounds.
- **Sandbox actions by default.** Real mutations are last-step, after review.
- **Two-stage runs**: stage 1 produces a plan; stage 2 executes with explicit approval.

## Compliance posture

Autonomous workflows are the highest-scrutiny class:

- Many regulated environments will require human sign-off on each material action regardless.
- Audit log retention obligations are usually longest here.
- The blast radius means incident reporting thresholds may be lower.

Map carefully to your regulatory environment before launching anything autonomous on user-impacting data.

## Reference platforms

- [`langgraph/`](../../platform/langgraph/) — checkpointing and graph structure suit autonomous flows.
- [`opentelemetry/`](../../platform/opentelemetry/) — instrumentation.
- Temporal — pairs well with LLM agents for true durability.

## Common pitfalls

- **Bounds in the prompt only.** "Stop spending after $50" is advisory; runtime enforcement is required.
- **Free-form mutating actions.** "Take whatever action seems best" is how you make headlines.
- **No halt notification.** A halted run sits in a queue until someone looks.
- **Auto-resume.** Don't.
- **Optimizing for completion rate at the expense of bounds adherence.** A finished-but-out-of-bounds run is worse than a halted one.

## Additional reading

- [Reliability](../../operate/reliability/), [Resilience](../../operate/resilience/), [Governance](../../operate/governance-security-compliance/).
- [Self-Improving Systems](../../improve/self-improving-systems/) — autonomous workflows often *are* the improvement engine.
