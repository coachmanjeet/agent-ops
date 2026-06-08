# Feedback Loop Architectures

Four reference patterns for closing the loop from production to improvement, ordered from simplest to most automated. Pick the one that matches your team's maturity. Don't skip stages.

## 1 — Manual triage loop (Stage 1–2)

The starter loop. Humans do the work; the system makes it cheap.

```mermaid
flowchart LR
    Trace[Production traces] --> Dash[Quality dashboard]
    Dash --> Author[Author reviews weekly]
    Author --> Note[Author notes]
    Note --> Change[Manual prompt / workflow change]
    Change --> Stage[Staging eval]
    Stage --> Deploy[Deploy]
    Deploy --> Trace
    classDef k fill:#0e1116,stroke:#3b82f6,color:#fff,rx:6,ry:6;
    class Trace,Dash,Author,Note,Change,Stage,Deploy k
```

**What's automated:** observability, eval harness, CI for prompt deploys.

**What's manual:** identifying patterns, hypothesizing fixes, writing prompt changes.

**Good for:** the first 1–3 months. Builds intuition.

**Limits:** scales linearly with author hours. The author becomes the bottleneck.

## 2 — Triage-assisted loop (Stage 3)

Same shape; the system surfaces what to look at.

```mermaid
flowchart LR
    Trace[Production traces] --> Cluster[Auto-cluster<br/>thumbs_down / errors / cost]
    Cluster --> Top[Top 5 clusters surfaced]
    Top --> Author[Author triages]
    Author --> Hyp[Hypothesis]
    Hyp --> Change[Manual change]
    Change --> Stage[Staging eval]
    Stage --> Deploy[Deploy]
    Deploy --> Trace
    classDef k fill:#0e1116,stroke:#3b82f6,color:#fff,rx:6,ry:6;
    class Trace,Cluster,Top,Author,Hyp,Change,Stage,Deploy k
```

**What's added:** weekly auto-clustered failure surface; "top 5 problems" report.

**Good for:** when the author's bottleneck is "what should I look at?"

**Limits:** still slow at the change stage; one author = one cycle/week.

## 3 — Suggestion loop (Stage 4)

The system proposes; humans approve.

```mermaid
flowchart LR
    Trace[Production traces] --> Cluster[Auto-cluster]
    Cluster --> Suggest[LLM proposes<br/>prompt diff / route change]
    Suggest --> Eval[Eval delta]
    Eval -->|win| Show[Surface to author]
    Eval -->|loss| Discard[Discard]
    Show --> Approve{Author approves?}
    Approve -->|yes| Stage[Staging A/B]
    Approve -->|no| Refine[Refine hypothesis]
    Stage --> Deploy[Deploy]
    Deploy --> Trace
    classDef k fill:#0e1116,stroke:#3b82f6,color:#fff,rx:6,ry:6;
    class Trace,Cluster,Suggest,Eval,Show,Approve,Stage,Deploy,Refine,Discard k
```

**What's added:** automated proposal of prompt / routing changes, automatically eval'd.

**Hard requirements:**
- Robust eval suite (eval is the gate, not vibes).
- Author approval is non-skippable.
- Multi-judge consensus on the eval (one judge = reward hacking risk).

**Good for:** teams running 5+ agents in production with shared platform tooling.

**Limits:** the suggester itself can drift — calibrate against human review monthly.

## 4 — Bounded autonomy (Stage 5)

The system tunes within explicit bounds; humans approve only out-of-bounds changes.

```mermaid
flowchart TB
    subgraph Auto[Auto-tuned within bounds]
        T1[Cache TTL]
        T2[Retrieval top-K]
        T3[Sampling rates]
        T4[Few-shot pool selection]
    end
    subgraph Suggest[Auto-proposed, human-approved]
        S1[Prompt diffs]
        S2[Routing rule changes]
        S3[Model choices]
    end
    subgraph Manual[Human-driven]
        M1[Workflow changes]
        M2[New tool integrations]
        M3[Policy / guardrail updates]
    end
    Trace[Production traces] --> Auto
    Trace --> Suggest
    Trace --> Manual
    Auto --> Watch[Halt on regression]
    Suggest --> Watch
    Manual --> Watch
    Watch --> Trace
    classDef k fill:#0e1116,stroke:#3b82f6,color:#fff,rx:6,ry:6;
    class T1,T2,T3,T4,S1,S2,S3,M1,M2,M3,Trace,Watch k
```

**What's added:** narrow, well-bounded knobs (cache TTL, top-K) tune themselves within a band. Anything user-visible still has human approval.

**Hard requirements:**
- Bounds are documented and enforced (e.g., top-K ∈ [3, 10]).
- Halt-on-regression for every auto-tuned dimension.
- Audit log on every auto-applied change.

**Good for:** mature platforms with multiple agents and full eval automation.

**Limits:** the *interesting* improvements still need humans.

## Common cross-cutting requirements

Regardless of which loop you're at:

- **Trace ID joins everything.** Feedback, eval results, change records all reference `agent.run.id`.
- **Versioned prompts.** Every prompt has an ID and version; every change is reviewable.
- **Eval suite that grows.** Production failures become eval cases continuously.
- **Halt-on-regression is non-negotiable** at every stage.
- **Audit log is non-negotiable** at every stage.

## Migration path

Most teams should walk this path. Don't try to skip:

1. **Stage 1–2 (weeks 1–8):** Wire telemetry. Build the dashboard. Manual review.
2. **Stage 3 (months 2–4):** Add auto-clustering. SME annotation rhythm.
3. **Stage 4 (months 4–9):** Add suggestion loops. Calibrate the suggester.
4. **Stage 5 (month 9+):** Identify safe-to-auto-tune dimensions. Add bounds and halts.

Most teams stall at Stage 2 or 3. The block is usually *not* technical — it's discipline around eval and curation. Invest there before automating proposals.

## Anti-patterns

- **Skipping the eval suite.** Suggestions without eval are guesses with confidence.
- **Single-judge automation.** One LLM-judge becomes the target; everything else degrades.
- **No author approval gate** at Stages 3+. Always reversible, always auditable.
- **Loop on its own outputs.** A suggestion loop trained on the prior suggestion's outputs spirals.
- **Auto-deployment of prompt changes.** Don't.

## Further reading

- [Self-Improving Systems](self-improving-systems/) — the loop's safety rails.
- [Continuous Learning](continuous-learning/) — eval suite cadence.
- [Self-Improvement Reference Architecture](self-improvement-reference-architecture.md) — concrete tool / component view.
