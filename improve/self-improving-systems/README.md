# Self-Improving Systems

> The most valuable agent platforms get better while you sleep — but only if the loops are designed with the right safety rails. Self-improvement without guardrails is just unsupervised drift.

## What "self-improving" actually means

It does **not** mean the agent rewrites its own code unsupervised. It means the *system around the agent* turns production signals into proposed improvements faster than humans alone could.

A useful taxonomy of self-improvement loops:

```mermaid
flowchart TB
    subgraph Auto[Fully automated]
        A1[Cache management]
        A2[Retrieval index updates]
        A3[Sampling decisions]
    end
    subgraph SemiAuto[Auto-propose, human-approve]
        S1[Prompt suggestions from failure clusters]
        S2[Model-routing rule updates]
        S3[Few-shot example replacements]
    end
    subgraph Human[Human-driven, system-assisted]
        H1[Workflow / architecture changes]
        H2[New tool integrations]
        H3[Policy / guardrail updates]
    end
    classDef k fill:#0e1116,stroke:#3b82f6,color:#fff,rx:6,ry:6;
    class A1,A2,A3,S1,S2,S3,H1,H2,H3 k
```

Map every improvement opportunity to one of the three categories. Push as much as is safe into Auto, but don't auto-approve anything that touches user-visible behavior or policy.

## Trace-driven loops

The trace store knows everything that happened. Mine it.

### Failure-cluster mining

```mermaid
flowchart LR
    Traces[Production traces] -->|sample errors / thumbs_down / high cost| Embed[Embed by failure mode]
    Embed --> Cluster[Cluster]
    Cluster --> Label[Auto-label clusters]
    Label --> Triage[Author triage]
    Triage -->|hot cluster| Hyp[Generate hypothesis]
    Hyp --> Suggest[Suggest prompt / workflow change]
    Suggest --> Eval[Run eval delta]
    Eval -->|win| Approve[Author approval]
    Approve --> Deploy[Gradual rollout]
    classDef st fill:#0e1116,stroke:#3b82f6,color:#fff,rx:6,ry:6;
    class Traces,Embed,Cluster,Label,Triage,Hyp,Suggest,Eval,Approve,Deploy st
```

Every week, the system takes the 1000 worst-rated traces, embeds them, clusters them, and surfaces the top 5 clusters with a suggested prompt or workflow change. The author reviews, accepts, or refines.

### Prompt-suggestion loops

For each cluster, an LLM proposes a prompt revision targeting that failure mode. The eval suite scores the revision. Wins surface to the author with a diff.

This is **suggestion, not deployment**. Auto-deploying prompt changes is not safe.

## Feedback-driven loops

Feedback signals (thumbs, escalations, outcome) drive a different loop:

- A drop in `thumbs_up` rate for `agent.version=v17` triggers automatic re-eval against staging suites.
- An uptick in escalations for a specific intent class triggers automatic clustering of those traces.
- A new error class appearing 5+ times in a week triggers automatic ticket creation with sample traces attached.

## Outcome-driven loops

Outcome data (resolution, conversion, completion) is the truest signal — and the most delayed.

- Per-`agent.version` outcome rate computed daily and compared to baseline.
- A regression triggers an automatic experiment to bisect which change caused it (was it the prompt, the model, the retrieval index?).
- Wins seed new "golden cases" in the eval suite.

## Safety rails — non-negotiable

Self-improving systems fail interestingly. These rails are how teams stay out of bad failure modes.

### 1. Eval delta is a hard gate

No suggested change is auto-deployed. Every change runs through:
1. **Eval delta** — staging eval, must beat baseline on quality, not regress >X% on cost.
2. **Author review** — a human reads the diff.
3. **Staged rollout** — 5% → 50% → 100%, with halt-on-regression.

### 2. Drift detection on the optimizer itself

If your auto-suggester (the LLM proposing prompt revisions) starts producing low-quality suggestions, you need to know. Track the **acceptance rate** of suggestions; if it drops, the optimizer is drifting.

### 3. Reward-hacking detector

Pair every optimized signal with an **unmodelled** signal. If the LLM-judge says "wins" but a sample of human review disagrees, the optimizer is gaming the judge.

### 4. Diversity preservation

Optimization narrows. A system that only ships changes that improve the average will quietly destroy edge-case handling. Reserve some eval cases that are explicitly *not* allowed to regress, even if average quality improves.

### 5. Audit log on suggestions

Every suggested change, every approval, every reject — logged. When something goes wrong, you need to know whose change set it off.

## Reference architecture

```mermaid
flowchart TB
    subgraph Capture[Signal Capture]
        T[Traces]
        F[Feedback]
        O[Outcomes]
    end
    subgraph Mine[Mining]
        Cluster[Failure clustering]
        Drift[Drift detection]
        Diff[A/B diff analysis]
    end
    subgraph Propose[Proposal]
        PS[Prompt suggester]
        RS[Routing suggester]
        FS[Few-shot updater]
    end
    subgraph Validate[Validate]
        Eval[Eval suite]
        Judge[Multi-judge consensus]
    end
    subgraph Gate[Human Gate]
        Author[Author review]
        Slack[Slack approval]
    end
    subgraph Deploy[Deploy]
        Stage[Staging A/B]
        Roll[Gradual rollout]
        Watch[Halt on regression]
    end
    Capture --> Mine
    Mine --> Propose
    Propose --> Validate
    Validate --> Gate
    Gate --> Deploy
    Deploy --> Capture
    classDef k fill:#0e1116,stroke:#3b82f6,color:#fff,rx:6,ry:6;
    class T,F,O,Cluster,Drift,Diff,PS,RS,FS,Eval,Judge,Author,Slack,Stage,Roll,Watch k
```

The full version with concrete tool choices is in [`../self-improvement-reference-architecture.md`](../self-improvement-reference-architecture.md).

## How to start

Most teams should not start with full automation. The order:

1. **Manual loop, automated metrics.** Author reviews the dashboard weekly; the system computes and surfaces deltas.
2. **Auto-clustered failure surfacing.** The system suggests *what to look at*, not what to change.
3. **Auto-proposed changes, manual approval.** The system suggests prompt diffs; the author approves.
4. **Auto-rolled out within tight bounds.** Cache settings, retrieval top-K, sampling rates — auto-tune within a safe range.

Don't skip steps 1 and 2. Teams that try to start at step 4 always regret it.

## Anti-patterns

- **Auto-deploy of prompt changes.** Goodhart's law catches up fast.
- **Optimizer with no human gate.** Eventually it overfits the judge.
- **Single-judge optimization.** Use a panel of judges, or pair with outcome data.
- **No rollback plan for an auto-applied change.** Always ship with a kill switch.
- **No audit log.** When the system gets weird, you need to be able to bisect.

## Further reading

- [Self-Improvement Reference Architecture](../self-improvement-reference-architecture.md) — the full picture.
- [Continuous Learning](../continuous-learning/) — closing the loop on production data.
- [Governance Framework](../../operate/governance-framework.md) — the policy side of automated change.
