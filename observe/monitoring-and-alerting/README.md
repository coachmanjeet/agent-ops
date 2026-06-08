# Monitoring & Alerting

> An alert is a promise to wake somebody up. Make every alert worth it.

## The principle: alert on user pain, not on internals

A good alert correlates 1:1 with "the agent is failing the user right now." Bad alerts correlate with "something internal looks weird."

Examples:

- ✅ **Good:** "Agent error rate has been > 2% for 10 minutes." → users are getting failures right now.
- ❌ **Bad:** "LLM provider returned a 429." → the agent retried and succeeded; no user pain.
- ✅ **Good:** "p95 end-to-end latency > 12s for 15 minutes." → users are waiting too long.
- ❌ **Bad:** "Token rate up 40%." → could be a benign traffic shift. Watch, don't page.

## SLOs first, alerts second

Define an SLO before you write an alert. The SLO is the promise; the alert fires when you're at risk of breaking it.

### Three SLOs every agent should have

| Dimension | Example SLO | Source metric |
|---|---|---|
| **Availability** | 99% of runs complete without unrecovered error | `agent.runs.failed / agent.runs.total` |
| **Latency** | 95% of runs complete in under 8 seconds end-to-end | histogram quantile of `agent.run.duration` |
| **Quality** | 90% of runs receive `thumbs_up`, `resolved`, or no negative signal | aggregation over `agent.quality.signal` |

For multi-tenant systems, set SLOs **per tenant tier** as well as overall. A 99% global SLO can hide a 60% rate for one big customer.

### Cost SLOs are real SLOs

Agents are the first systems where **cost** is a service-level concern as visible to the user as latency.

| Cost SLO | Why |
|---|---|
| Cost per successful run < $0.X | Unit-economics gate; below this, you're losing money on every customer interaction |
| Daily spend < $X for a single tenant | Catches runaway loops before they hit your bill |
| Tokens per run < X for a given agent.id | Drift signal — prompts have grown, retrieval is over-fetching |

## Burn-rate alerts

Page-worthy alerts should use **error budget burn rate**, not raw thresholds.

Given a 99% availability SLO over 30 days, your error budget is 1% — about 7.2 hours of failure. A burn-rate alert says: *if the current rate continues, how long until I exhaust the budget?*

Standard windows (Google SRE):

| Severity | Window 1 | Window 2 | Action |
|---|---|---|---|
| **Page** | 2% budget burned in 1 hour | 5% burned in 6 hours | Page on-call |
| **Ticket** | 10% burned in 3 days | — | Open ticket within working hours |

A raw threshold (`error rate > 1%`) flaps and pages on transient blips. A burn-rate alert pages only when the trend is sustained.

## What to monitor — the eight signals

Beyond the three SLOs, these signals are worth alerting on for agent systems specifically.

```mermaid
flowchart TB
    A[1. Run failure rate<br/>RED · E] --> Page[Page · burn rate]
    B[2. End-to-end latency p95] --> Page
    C[3. Quality signal regression] --> Page
    D[4. Cost per run] --> Page
    E[5. Tool failure rate, per tool] --> Ticket[Ticket]
    F[6. LLM provider error rate] --> Page
    G[7. Guardrail block rate spike] --> Ticket
    H[8. Sub-agent loop / depth blow-up] --> Page
    classDef ev fill:#0e1116,stroke:#3b82f6,color:#fff,rx:6,ry:6;
    class A,B,C,D,E,F,G,H ev
```

### Special cases

- **Quality regression:** a 24h drop in `thumbs_up` rate of >5pp vs the prior 7d baseline. Page agent author, not platform on-call.
- **Cost spike:** absolute spend in last 1h > 3× the 7d-trailing 1h average. Page platform; this is usually a runaway loop.
- **Guardrail block rate:** a sustained spike often means a prompt change introduced a policy regression — *or* a prompt-injection attack is in progress. Either way, investigate.
- **Sub-agent depth blow-up:** a metric tracking the deepest sub-agent depth per run. A spike means the planner is fanning out unboundedly.

## Routing — who gets paged

Not every alert goes to the same person.

| Alert class | Routes to |
|---|---|
| Availability, latency, infra | Platform on-call |
| LLM provider errors | Platform on-call (with vendor escalation runbook attached) |
| Quality regression | Agent author (with link to the regressed prompt version) |
| Cost spike | Platform on-call **and** agent author |
| Guardrail block spike | Trust & Safety on-call (or agent author if T&S doesn't exist) |
| Compliance / audit | Compliance team, ticket-only, no page |

The principle: **the person who can fix it is the person who gets paged.** Platform engineers can't fix a bad prompt; agent authors can't fix a vendor outage.

## Alert ergonomics

Every alert that pages a human must include:

- **One-line summary** of what's wrong.
- **Severity** (P1 / P2 / P3) and **SLO impact**.
- **Link** to the relevant dashboard panel and trace exemplar.
- **Runbook link** — at minimum, a markdown file with the top three things to check.
- **Recent change context** — was a new prompt version, model, or tool deployed in the last 24h?

```text
[P1] AgentOps · support-triage · error budget burn 8% in 1h
SLO: availability 99%; current error rate 6.4% (was 0.7% baseline)
Top error class: tool.lookup_account · timeout (87% of failures)
Recent: support-triage v17 deployed 42 min ago
Dashboard: <link>
Sample failing trace: <link>
Runbook: operate/incident-response-playbook.md#tool-timeout
```

## Anti-patterns

- **Alerting on every metric.** Pick the SLOs and alert on them. Watch the rest.
- **No runbook link.** A page without a runbook becomes a learning-on-the-fly incident.
- **Same alert to all channels.** Routing matters more than fan-out.
- **Threshold-only alerts.** Use burn rates for SLO alerts; thresholds for absolute hard limits (cost > $X/h).
- **Silently dropped alerts.** Audit weekly: did anything fire and not get acknowledged? If yes, fix routing or tune the alert.

## Tools

- [`grafana/`](../../platform/grafana/) — Grafana Alerting + on-call.
- [`datadog/`](../../platform/datadog/) — Monitors + Datadog OnCall.
- PagerDuty, Opsgenie, Splunk On-Call — paging providers, vendor-agnostic to your monitoring tool.

## Further reading

- [Monitoring Checklist](../monitoring-checklist.md) — the production-readiness gate.
- [Incident Management](../../operate/incident-management/) — what happens after the page.
- [Incident Response Playbook](../../operate/incident-response-playbook.md) — the on-call's runbook starter.
