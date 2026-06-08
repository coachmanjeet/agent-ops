# Playbook — Multi-Agent Routing

> When you have more than one agent, routing decisions become product decisions. The router is where 80% of the cost / quality / latency tradeoffs live.

## When to introduce a router

You don't need one if you have one agent. You probably need one when:

- Two or more agents already exist with overlapping triggers.
- Cost is dominated by a single big-model agent that handles every request.
- Latency is dominated by always running the most thorough agent.
- A new agent is being launched but the team is afraid to break the existing one.

The router is rarely premature; it's usually overdue by the time it's introduced.

## The decoupled router pattern

```mermaid
flowchart LR
    User[User request] --> Class[Classifier<br/>tiny / fast]
    Class --> Router[Router rules]
    Router --> A1[Agent A<br/>simple FAQ]
    Router --> A2[Agent B<br/>account ops]
    Router --> A3[Agent C<br/>escalation]
    A1 --> Resp[Response]
    A2 --> Resp
    A3 --> Resp
    classDef k fill:#0e1116,stroke:#3b82f6,color:#fff,rx:6,ry:6;
    class Class,Router,A1,A2,A3 k
```

Three layers:

- **Classifier** — small, cheap model (or rules, or a fine-tuned classifier) that produces an intent label.
- **Router** — declarative rules from intent + context to agent / model / prompt / tier.
- **Executor** — the chosen agent runs the work.

This decouples the question "what is this?" from "what do we do about it?" Both are easier to evolve in isolation.

## What the router decides

A useful menu:

| Decision | Examples |
|---|---|
| Which agent | FAQ, account-ops, escalation |
| Which model | gpt-4o-mini for FAQ, claude-opus for ambiguity |
| Which prompt version | A/B candidate vs control |
| Which tools | tenant-tier-specific tool subsets |
| Which retrieval index | regional, product-line, language |
| Which guardrail set | public traffic vs internal-trust |
| Whether to escalate | confidence below threshold → human |

Make these explicit, declarative, and reviewable. Pile-them-into-one-prompt routing is unmaintainable past 2 dimensions.

## Routing strategies

### Intent-based

Classifier produces `{billing, technical, account, social, abuse}`. Router maps each to an agent. Simplest and most robust starting point.

### Confidence-based

Run the cheap path first; if confidence < threshold, escalate to the expensive path. Cuts cost dramatically.

```mermaid
flowchart LR
    Req[Request] --> Cheap[Cheap agent / model]
    Cheap --> Conf{confidence ≥ θ?}
    Conf -- yes --> Resp[Respond]
    Conf -- no --> Expensive[Expensive agent / model]
    Expensive --> Resp
    classDef k fill:#0e1116,stroke:#3b82f6,color:#fff,rx:6,ry:6;
    class Cheap,Expensive,Conf k
```

Watch out: confidence calibration must be honest. Overconfident cheap models defeat the purpose.

### Tenant-tier routing

SLAs differ by tier. Premium gets the bigger / faster model; free tier gets the cost-optimized path. The router enforces tier.

### Cost-budget routing

Track running cost per request. Above a threshold, downgrade to a cheaper model or cap further work. Last-resort but useful for autonomous workflows.

### A/B routing

For experimentation. The router routes a fixed % of traffic to a candidate version. Wired to the eval / dashboard automatically; halt-on-regression possible.

### Multi-route ensemble

Multiple agents run in parallel; a reducer picks the best response. Expensive — reserve for the highest-stakes cases.

## How to evolve the router

The router is a living artifact. Versions, history, and reviews matter.

- **Declarative format.** YAML / JSON, not code.
- **Decision logs.** Every routing decision logged with `intent_class`, `chosen_agent`, `chosen_model`, `tier`, `score`, `traceparent`. Joins to traces.
- **Per-route metrics.** Quality, cost, latency *by route*. Otherwise you can't tell which route is the good one.
- **Audited diffs.** Router changes go through review; major routes have owners.

Sample router config:

```yaml
routes:
  - id: faq
    when:
      intent: faq
      confidence: ">=0.8"
    use:
      agent: support-faq
      model: gpt-4o-mini
      prompt: faq_v7
  - id: account_ops
    when:
      intent: account
    use:
      agent: account-ops
      model: claude-opus-4-7
      prompt: account_v12
      tools: [lookup_account, send_password_reset]
  - id: escalation
    when:
      any:
        - signal.escalate: true
        - confidence: "<0.5"
    use:
      agent: escalation
      handoff: human
default:
  agent: support-triage
  model: claude-opus-4-7
```

## Anti-patterns

- **Routing inside the agent prompt.** "If the user asks X, do Y. If Z, do W." Becomes unmaintainable; obscures the decision in opaque prompt logic.
- **No per-route metrics.** A global quality dashboard hides regressions in one route.
- **Greedy classifier.** A classifier that always picks the safest (most expensive) class defeats the cost benefit.
- **No fallback.** What does the router do if classification fails? Always have a default.
- **Routing on raw user content.** Use intent + features, not raw text — easier to audit, easier to redact.

## Cost / quality tradeoff worksheet

Useful when designing a new route:

| Route | Volume share | Quality target | Cost target | Latency target | Model | Prompt | Tools |
|---|---|---|---|---|---|---|---|
| faq | 60% | 92% thumbs_up | $0.001 / run | < 2s | gpt-4o-mini | faq_v7 | minimal |
| account-ops | 25% | 95% thumbs_up | $0.02 / run | < 5s | claude-opus | account_v12 | account, identity |
| escalation | 5% | 100% reaches human | n/a | < 30s | n/a | escalation_v3 | handoff |
| ambiguous / default | 10% | 85% thumbs_up | $0.05 / run | < 8s | claude-opus | triage_v9 | full set |

The exercise of filling this in, *before* writing the router, saves weeks of post-hoc tuning.

## Further reading

- [Optimization](../optimization/) — pillar overview.
- [Multi-Agent Example](../../examples/multi-agent/) — architecture.
- [Reliability](../../operate/reliability/) — fallback chains.
