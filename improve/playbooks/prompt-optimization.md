# Playbook — Prompt Optimization

> When the agent's *answer* is wrong but the *retrieval and tools* look fine, the prompt is the lever. This playbook is how to change it without making things worse.

## Pre-flight

Before touching the prompt:

- [ ] You have a baseline eval suite with at least 50 cases (more is better).
- [ ] You have a quality dashboard that can detect regression *per `agent.version`* and *per `prompt.version`*.
- [ ] The current prompt is **versioned** in a registry with an ID and a hash. ("The prompt in our git repo" doesn't count.)
- [ ] You've identified **one** specific failure mode driving the work. ("It's just bad" is not a failure mode.)

## The 5-step cycle

### 1. Cluster the failures

Pull the last 30 days of `thumbs_down` and `escalated` traces. Embed them, cluster, and read the top 3 clusters. Most "the prompt is bad" intuitions resolve to 2–3 specific failure modes once the data is in front of you.

Common patterns:
- Wrong format ("the agent is detailed when the user wanted brief")
- Missed instruction ("agent doesn't follow the no-PII rule")
- Hallucinated tool / parameter
- Refusal cascade (agent over-refuses on ambiguous queries)
- Style drift (agent goes off-brand)

### 2. State the hypothesis as a measurable

Bad: "Add a clearer system prompt."

Good: "Adding 'When unsure, ask for clarification rather than guessing' to the system prompt cuts the *guessed-answer* failure mode from 14% to under 5%, with no >2% regression on cost or latency."

### 3. Make the smallest change that tests the hypothesis

Change exactly one thing. Resist the urge to "while we're at it..." — wider changes muddy attribution and double the rollback cost when something goes wrong.

A useful test: if the diff has more than one logical concept, split it.

### 4. Run the eval delta

Run the same suite against both versions. Look for:

- **Suite score change** — directional win on the targeted cluster?
- **Frozen-set check** — anything in the do-not-regress set break?
- **Cost change** — within tolerance?
- **Latency change** — within tolerance?

If the targeted cluster doesn't move, the hypothesis was wrong. Do not deploy. Revisit step 1.

### 5. Stage, A/B, gradual rollout

- Deploy behind a feature flag.
- Route 5% of production traffic to the new prompt.
- Watch the dashboard for 24 hours minimum (longer for low-volume agents).
- Compare quality, cost, latency between the two arms.
- Halt on any regression.
- Promote to 50%, then 100%.

## Patterns that pay back

### Move repeated content to the system prompt

Anything that's the same on every call belongs in the system prompt. With prompt caching, this is essentially free; it also reduces the chance of model-side instruction conflicts.

### Use structured output when possible

JSON or XML schema beats free-text parsing. Failures are easier to detect, easier to retry, and easier to evaluate.

### Be specific about *what to do when uncertain*

Most agent failures are confidence failures. Tell the agent what to do when it doesn't know:

- Ask a clarifying question
- Call a specific tool
- Refuse with a defined refusal
- Defer to a human / escalate

Make the fallback path concrete and named.

### Pin few-shot examples

Dynamic few-shot retrieval looks clever but introduces variance. For most agents, a small fixed set of vetted examples beats dynamic retrieval.

### Compress

Most prompts have 30% redundancy. Run an LLM rewrite that's instructed to preserve every behavioral instruction while cutting words. Test before deploying — sometimes the rewrite drops a load-bearing phrase.

### Order matters

Models attend more to the start and end of a prompt. Put the most important instructions there.

## Patterns that backfire

- **The mega-prompt.** 4000-word system prompts with overlapping rules. Models follow such prompts inconsistently.
- **Conflicting instructions.** "Be concise" and "be thorough" in the same prompt.
- **Negation-only.** "Don't do X" without "do Y instead." Models follow positive instructions more reliably.
- **Vague edges.** "Use your judgment when..." gets every team a different result.
- **Few-shot contamination.** Few-shot examples that contain the failure mode you're trying to fix.

## When prompting is the wrong lever

Some failures aren't prompt-fixable. Recognize the symptoms:

| Symptom | Real lever |
|---|---|
| Right answer absent from retrieved docs | Retrieval, not prompt |
| Right tool not advertised | Tool registry, not prompt |
| Model can't reason at this level | Bigger model, not prompt |
| Latency too high | Workflow / model, not prompt |
| Cost too high | Caching / routing, not prompt |

Don't keep tweaking the prompt when the data points elsewhere.

## Versioning and rollback

Every prompt change must be:

- **Stored in a registry** with an ID, version, and hash.
- **Joined to traces** via `prompt.id` and `prompt.version` span attributes.
- **Roll-back-ready** — the previous version is still loadable behind a flag for at least 7 days.
- **Annotated on dashboards** — deploys appear as vertical lines on quality / cost charts.

## Tools

- [`langfuse/`](../../platform/langfuse/) — prompt management, versioning, A/B.
- [`langsmith/`](../../platform/langsmith/) — prompt hub, datasets, experiments.
- DSPy, TextGrad, OPRO — algorithmic prompt-optimization frameworks; useful for narrow tasks with clear metrics.

## Further reading

- [Optimization](../optimization/) — pillar overview.
- [Continuous Learning](../continuous-learning/) — turning failures into eval cases.
- [Telemetry Schema](../../observe/telemetry-schema.md) — `prompt.id` / `prompt.version` attributes.
