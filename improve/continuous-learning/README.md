# Continuous Learning

> Production data is the most valuable training signal you have. The continuous-learning loop turns it into an eval suite, into changes, and into a better next release.

## The release-cadence loop

```mermaid
flowchart LR
    Prod[Production traces] --> Sample[Sample<br/>errors · thumbs_down · cost spikes · drift]
    Sample --> Curate[Curate<br/>SME annotations · taxonomy]
    Curate --> Suite[Eval suite update]
    Suite --> Stage[Staging eval per release]
    Stage --> Gate[Release gate<br/>quality ≥ baseline]
    Gate --> Deploy[Deploy]
    Deploy --> Prod
    classDef k fill:#0e1116,stroke:#3b82f6,color:#fff,rx:6,ry:6;
    class Prod,Sample,Curate,Suite,Stage,Gate,Deploy k
```

The shape is the same as a CI/CD pipeline; the contents are different. Tests are **traces**. Test cases evolve as production evolves.

## Eval suite composition

A useful target:

| Source | Share | Purpose |
|---|---|---|
| Production failure traces (curated) | 50% | The real distribution of things that go wrong |
| Production success traces (curated) | 20% | Regression guard — don't break what's working |
| Synthetic edge cases | 15% | Coverage for rare patterns the prod sample misses |
| Adversarial / red-team cases | 10% | Prompt injection, jailbreak, policy stress |
| Frozen "do not regress" set | 5% | A small set the system is *never* allowed to fail |

A team that's 90% synthetic, 10% production has a suite that drifts away from reality fast.

## Sampling production traces into the suite

Don't add every trace. Sample for signal:

- **All `thumbs_down` and escalation traces** in the last week — high-signal failures.
- **All error traces** above a frequency threshold — common failure modes.
- **Top-N highest-cost runs** — drift / loops.
- **Stratified random sample** of normal runs — keeps the success-side honest.
- **All audit-flagged traces** — anything compliance or trust marked.

Run this sampling weekly. Add a **freshness budget** — at least 20% of suite cases should be < 90 days old.

## Curation matters more than collection

A raw production trace is not a test case. It needs:

- A **rubric**: what was the agent supposed to do here?
- An **expected outcome** or **acceptable behaviors**: not always one right answer.
- A **failure mode tag**: what kind of mistake was the original?
- A **severity tag**: blocker, regression, nice-to-fix.

Curate via a small SME team plus tooling that pre-fills the rubric from the trace. Aim for 5–10 minutes per case at steady state.

## Eval scoring

Three classes of automated scorer, used together:

- **Reference-based** — exact match, structured-output diff, function-call comparison. Highest signal, only works where there's ground truth.
- **LLM-as-judge against rubric** — flexible, scalable, must be calibrated against humans.
- **Pattern checks** — regex / classifier for forbidden patterns (PII, prompt-injection echoes, refused-task signatures).

Aggregate to a **suite score** per release. The release gate is `score(release) ≥ score(baseline) - epsilon`.

## Online evals — running judge in production

Offline evals can't catch what only happens in production. An online judge:

- Samples a subset (say 10%) of live traces.
- Scores each against a lightweight rubric.
- Writes the score back as a feedback event joined to the trace.
- Trends in the dashboard.

This is the cheapest quality signal you can have on production today. Pair it with offline eval; don't replace.

## Release gates

For each release:

- [ ] Suite score ≥ baseline.
- [ ] No regression on the frozen "do not regress" set.
- [ ] Cost-per-success not worse than X% above baseline.
- [ ] p95 latency within Y% of baseline.
- [ ] Adversarial / red-team set passes minimum threshold.
- [ ] At least one author has reviewed the eval delta.

Auto-fail any of the first five; auto-warn on the sixth.

## Cadence

| Activity | Frequency |
|---|---|
| Update eval suite from production sample | Weekly |
| Run staging eval | On every change set |
| Run online eval | Continuous |
| SME annotation session | Weekly, 1–2 hours |
| Eval suite hygiene (remove stale cases) | Quarterly |
| Eval rubric review | Quarterly |

## Privacy and continuous learning

Production traces can contain PII. Treat the eval suite as production data:

- Same access controls, redaction, and retention as the underlying traces.
- Right-to-be-forgotten requests propagate to the eval suite.
- A test case is not a license to retain raw user content forever — store by reference where possible.

## Anti-patterns

- **One-shot eval suite.** Built once, never updated. Drifts away from reality in weeks.
- **No freshness budget.** Every case is from launch month; no test of newer behaviors.
- **Eval suite as training data without consent.** If you intend to fine-tune on traces, your terms of service must permit it.
- **Skipping staging eval on "small" changes.** "Just a one-line prompt fix" is how regressions ship.
- **Eval pass = release ready.** Eval is a strong predictor of production behavior, not a guarantee. Pair with staged rollout.

## Tools

- [`langfuse/`](../../platform/langfuse/) — datasets, eval runs, online evals.
- [`langsmith/`](../../platform/langsmith/) — datasets, experiments, feedback API.
- [`arize-phoenix/`](../../platform/arize-phoenix/) — datasets, evaluators, drift detection.
- Custom — many teams build their own eval harness on top of a warehouse.

## Further reading

- [Feedback](../feedback/) — capturing the signal in the first place.
- [Optimization](../optimization/) — turning eval insights into changes.
- [Self-Improving Systems](../self-improving-systems/) — automating parts of the loop.
- [Optimization Scorecard](../optimization-scorecard.md) — measuring the loop's velocity.
