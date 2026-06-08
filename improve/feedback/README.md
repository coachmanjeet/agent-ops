# Feedback

> Feedback is the agent's grade. Without it, you're flying blind. With it, every other improvement becomes possible.

## Three sources of feedback

Treat them as complementary, not interchangeable.

```mermaid
flowchart TB
    H[Human feedback<br/>thumbs · annotations · escalations] --> Store[(Feedback store)]
    A[Automated feedback<br/>LLM-as-judge · classifiers] --> Store
    O[Outcome feedback<br/>did the user achieve their goal?] --> Store
    Store --> Eval[Eval suite]
    Store --> Dash[Quality dashboard]
    Store --> Loop[Improvement loop]
    classDef src fill:#0e1116,stroke:#3b82f6,color:#fff,rx:6,ry:6;
    class H,A,O src
```

### Human feedback

The most expensive and most valuable signal. Ask for it explicitly, but make it cheap to give.

- **Lightweight signals**: thumbs up/down, 1–5 stars, a single emoji reaction. Aim for 5–15% capture rate on chat surfaces.
- **Heavy signals**: free-text annotations, structured taxonomies, side-by-side preference. Used for evaluation, not real-time loops.
- **Internal-team feedback**: dogfooding teams, support agents reviewing transcripts, SMEs labelling traces. Often the highest-quality signal in the early weeks.

A useful asymmetry: capture lightweight signals on every turn, capture heavy signals only on flagged traces.

### Automated feedback (LLM-as-judge and classifiers)

Cheap, plentiful, noisy. Use it to scale, not to replace human review.

- **LLM-as-judge** — a model scores the agent's response against a rubric. Effective for "did it answer the question?", "did it follow policy?", "is it factually grounded?"
- **Pattern classifiers** — small fast models that flag specific failure modes (hallucination, off-topic, prompt-injection signature).
- **Reference-based scoring** — for tasks with a known right answer (e.g., function-calling, structured extraction), score against ground truth.

Calibrate every automated judge against human-labelled samples. A judge that disagrees with humans 30% of the time is worse than no judge at all — it gives a false sense of accuracy.

### Outcome feedback

The truth metric. Did the user actually get what they came for?

- **Resolution flag** — for support agents, did the user mark the issue resolved?
- **Conversion** — for sales agents, did the lead progress?
- **Task completion** — for autonomous workflows, did the downstream system reach the desired state?
- **Implicit signals** — did the user disengage, escalate to a human, or come back tomorrow with the same question?

Outcome feedback is *delayed* — sometimes by hours or days. Design feedback storage to handle async joins to the run.

## What every feedback event must carry

Joinable to the trace. That's the whole game.

```json
{
  "feedback_id": "fb_2026...",
  "agent.run.id": "r_8e9f...",       // join to the trace
  "agent.session.id": "s_abc...",
  "agent.id": "support-triage",
  "agent.version": "v17",
  "ts": "2026-06-07T19:55:30Z",
  "source": "user_thumbs",            // or llm_judge, outcome, sme_annotation
  "signal": "thumbs_down",
  "score": 0.0,                       // optional, 0–1
  "rubric_id": "support_quality_v3",  // optional, for judge sources
  "reason_code": "wrong_answer",      // optional, taxonomy
  "notes_ref": "s3://...",            // free-text, by reference
  "labeller_id": "sme_42"             // optional, for human sources
}
```

## How to ask without annoying users

Feedback UX is product UX.

- **Default to one-click.** Thumbs up/down beats a 5-question survey every time.
- **Make declining cheap.** No-feedback is a valid signal; don't punish for it.
- **Ask once.** Don't surface the prompt on every turn; sample.
- **Ask after value.** Right after a resolved task, not mid-flow.
- **Show what you do with it.** "Your last 'thumbs down' helped us improve" — closes the trust loop.

## Annotation workflows for higher-quality data

For evaluation work, you need richer labels than thumbs allow.

```mermaid
flowchart LR
    Q[Trace queue<br/>flagged · sampled] --> Triage[Triage]
    Triage --> Light[Light annotation<br/>category · severity]
    Light --> Heavy[Heavy annotation<br/>full rubric · ideal answer]
    Heavy --> Calibrate[Calibration set]
    Calibrate --> Judge[Tune LLM-judge]
    Judge --> EvalSuite[Eval suite]
    classDef st fill:#0e1116,stroke:#3b82f6,color:#fff,rx:6,ry:6;
    class Q,Triage,Light,Heavy,Calibrate,Judge,EvalSuite st
```

Useful patterns:

- **Two-pass labelling**: pass 1 categorizes (5 seconds per trace), pass 2 deep-labels the ones that matter.
- **Inter-annotator agreement**: have two SMEs label the same 50 traces; agreement < 80% means your rubric is unclear, not your labellers.
- **Adversarial sampling**: prefer traces where the LLM-judge and the human disagree; these tell you where your judge is wrong.

## Reward signals (for tuning, not just measuring)

When you intend to fine-tune, RL, or run automated optimization, feedback becomes a reward signal. Two cautions:

1. **Reward hacking is real.** A "make the judge happy" loop can drift far from "make the user happy." Always pair the optimized signal with an unmodelled outcome metric.
2. **Sparse rewards are misleading.** A binary thumbs signal is too noisy to optimize on directly. Smooth via aggregation and weight by other context.

For most teams, **don't** optimize directly on a single feedback signal. Use feedback to drive eval, and use eval to drive change.

## Feedback retention and privacy

- **Tie retention to source.** SME annotations live for years; raw user thumbs may live as long as the trace.
- **Strip user content.** A `thumbs_down` is the signal; the raw user message is referenced (not embedded).
- **Honor deletion requests.** Feedback joined to deleted users must be deleted or anonymized.

## Anti-patterns

- **Feedback that doesn't join the trace.** Useless. Always include `agent.run.id`.
- **One source, no triangulation.** Only thumbs, or only judge, or only outcome — each lies in different ways.
- **Judge tuned on its own outputs.** Pure feedback loops without human ground truth drift fast.
- **Survey fatigue.** Sample, don't blanket.
- **No structured taxonomy.** Free-text feedback alone is unsearchable; pair with `reason_code`.

## Tools

- [`langfuse/`](../../platform/langfuse/) — built-in feedback capture and annotation UI.
- [`langsmith/`](../../platform/langsmith/) — feedback API + dataset workflow.
- [`arize-phoenix/`](../../platform/arize-phoenix/) — annotation queues, eval comparisons.

## Further reading

- [Continuous Learning](../continuous-learning/) — turning feedback into eval suites.
- [Optimization](../optimization/) — what changes feedback should drive.
- [Optimization Scorecard](../optimization-scorecard.md) — measuring how well the loop closes.
