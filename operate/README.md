# Operate

> Operating an agent in production is reliability engineering, but for systems that hallucinate, drift, and occasionally spend $10,000 in tokens overnight. The Operate pillar is how you keep the system useful, safe, and trustworthy at scale.

## What this pillar covers

```mermaid
mindmap
  root((Operate))
    Reliability
      SLOs
      Error budgets
      Dependency contracts
    Incident management
      Severity matrix
      Comms
      Postmortems
    Debugging
      Prompt
      RAG
      Tool
      Workflow
    Guardrails
      Input
      Output
      Policy enforcement
    Resilience
      Retries
      Fallbacks
      Circuit breakers
      Chaos
    Governance
      Security
      Privacy
      Compliance
      Audit
```

## Sub-topics

| Sub-topic | What's in it |
|---|---|
| [`reliability/`](reliability/) | SLOs, error budgets, dependency contracts, agent-specific reliability patterns |
| [`incident-management/`](incident-management/) | Severity matrix, on-call ergonomics, comms, postmortems |
| [`debugging/`](debugging/) | Prompt, RAG, tool, workflow, multi-agent debugging |
| [`guardrails/`](guardrails/) | Input / output / policy guardrails; layering and bypass |
| [`resilience/`](resilience/) | Retry, fallback, circuit breaker, chaos engineering for agents |
| [`governance-security-compliance/`](governance-security-compliance/) | Audit, policy framework, privacy, regulatory posture |

## Standalone deliverables

- [Production Readiness Checklist](production-readiness-checklist.md) — the gate before exposing the agent to real users.
- [Reliability Scorecard](reliability-scorecard.md) — quarterly self-assessment.
- [Incident Response Playbook](incident-response-playbook.md) — the on-call's runbook starter.
- [RCA Template](rca-template.md) — the post-incident document format.
- [Governance Framework](governance-framework.md) — policy, audit, and compliance scaffolding.

## Why agents need their own ops discipline

Three properties of agent systems break the assumptions of legacy ops:

### 1. Failure modes are semantic, not just operational

A traditional service either works or it doesn't (200 vs 5xx). An agent can return a 200, complete in good time, and still fail the user — wrong answer, hallucinated tool call, off-policy advice. **Reliability for agents must include semantic correctness, not just availability.**

### 2. The cost of a single bad request can be unbounded

A misconfigured loop can rack up thousands of dollars in token spend in minutes. **Cost ceilings are reliability primitives**, not optimization concerns.

### 3. Trust is a system property

Agents act on behalf of users — they send messages, change records, take actions. **Governance and audit are not optional**, even for internal tools. Especially for internal tools.

## Operating principles

### 1. Bound the blast radius

Every action has a maximum impact. Cost caps, rate limits, output limits, action scopes — bound them all.

### 2. Default to safe degradation

When something fails, the agent should degrade — return less, return slower, return "I can't help with that right now" — rather than fail loudly or silently produce wrong answers.

### 3. Audit everything irreversible

Read-only actions can be sampled. Anything that mutates an external system is logged with who, what, when, and why — for as long as compliance requires.

### 4. Keep humans in the loop where it matters

Approve before deploying prompts that change user-visible behavior. Approve before deploying guardrail or policy changes. Pre-approve high-stakes agent actions (large refunds, identity changes, system mutations).

### 5. Document for the on-call who's never seen this before

The runbook for your agent will be read at 3 AM by someone who isn't you. Write it that way.

## What good looks like

- **SLOs** for availability, latency, quality, and cost — each with a burn-rate alert.
- **One-page on-call dashboard** with the active alerts, top failure classes, and links to runbooks.
- **Top-3 failure-mode runbooks** with documented steps that actually work.
- **Guardrails** at input and output, plus an audit trail of every decision.
- **Fallback paths** for every external dependency.
- **Postmortems** within a week of any user-impacting incident, blameless and shared.
- **Quarterly chaos exercise** — kill a tool, throttle a model, confirm the system degrades gracefully.

## What bad looks like

- "The agent is broken" reported by a user before any monitor fires.
- A runbook that says "ping #ai-team."
- No cost ceiling — discovery happens when the bill arrives.
- A retry loop that quietly re-enters a failure path forever.
- A guardrail nobody knows the policy of, written months ago by someone who left.
- An agent that has never been intentionally broken in staging.

## How to use this pillar

- **Pre-launch.** Read the [Production Readiness Checklist](production-readiness-checklist.md) and gate launch on it.
- **First incident.** Use the [Incident Response Playbook](incident-response-playbook.md) and the [RCA Template](rca-template.md).
- **Quarterly review.** Run the [Reliability Scorecard](reliability-scorecard.md). Identify the lowest dimension.
- **Building the platform.** Read [`reliability/`](reliability/) and [`resilience/`](resilience/) for SRE-style patterns adapted to agents.
- **Compliance posture.** Read [`governance-security-compliance/`](governance-security-compliance/) and [`governance-framework.md`](governance-framework.md).

---

*Back to:* [`README.md`](../README.md) · [`observe/`](../observe/) · [`improve/`](../improve/)
