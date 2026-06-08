# Incident Management

> An incident is the system telling you something you didn't know. The point of incident management is to learn it well, fix it permanently, and not break the on-call human in the process.

## Severity matrix

| Severity | Definition | Response |
|---|---|---|
| **SEV-1** | Major user-facing outage; data loss; security or compliance breach | Immediate page; war room; vendor escalation; comms within 30 min |
| **SEV-2** | Significant degradation; partial outage; cost runaway | Immediate page; on-call leads; status page update |
| **SEV-3** | Localized issue; tenant-specific; quality regression | Ticket within working hours; assign owner; fix this sprint |
| **SEV-4** | Minor degradation; no immediate user impact | Tracked in backlog |

Agent-specific examples:

- **SEV-1:** the agent has been giving wrong answers to a regulated category of question for the last 4 hours.
- **SEV-2:** cost-per-run for one tenant is 10× normal; loop suspected.
- **SEV-3:** quality score for one minor intent class dropped 8 points last release.
- **SEV-4:** drift dashboard shows tokens-per-run trending up over 2 weeks.

## Roles in a SEV-1

| Role | Responsibility |
|---|---|
| **Incident Commander (IC)** | Owns the response, drives decisions, hands off if shifted |
| **Operator** | Executes mitigations |
| **Comms** | Updates status page, internal Slack, customer support |
| **Scribe** | Maintains a timestamped log of decisions and actions |
| **SME** | Subject-matter expert on the affected area (model, retrieval, tool) |

For agent incidents specifically, you usually want both a platform SME and an agent author SME. They see different things.

## On-call ergonomics

The hardest part of running agents in production is keeping on-call sustainable.

- **Tune alerts ruthlessly.** Every page that wakes someone up without action is a bug. Audit weekly.
- **Document the runbook before the incident.** Top three failure modes have markdown runbooks linked from the alert.
- **Rotate.** No one person on call for more than a week at a time.
- **Hand off cleanly.** End-of-rotation handoff doc; explicit list of open incidents and ongoing investigations.
- **Followups have owners and deadlines.** A postmortem with action items but no owners is a fiction.

## Comms

Internal:

- A dedicated `#incident-<id>` Slack channel for the duration.
- Status updates every 30 min during a SEV-1; every hour for SEV-2.
- Decisions logged in the channel — "decided to disable agent X for tenant Y until fix lands."

External:

- Status page within 30 minutes for any SEV-1 or SEV-2.
- Use specific language: "Customers using support chat are seeing slow responses. Investigating."
- Avoid blame: "Investigating an issue with our LLM provider" beats "OpenAI is down."

## Mitigation patterns specific to agents

When the agent is misbehaving:

| Mitigation | When to reach for it |
|---|---|
| **Roll back to previous prompt / model version** | Quality or cost regression after a deploy |
| **Toggle to fallback model** | LLM provider degradation |
| **Disable the agent for affected tenant** | Tenant-specific blast radius |
| **Tighten guardrails** | Off-policy outputs detected |
| **Rate-limit / throttle** | Cost runaway or saturation |
| **Disable the offending tool** | Tool failure cascade |
| **Switch to human-in-the-loop** | Trust compromised; high-stakes use case |

The decision tree depends on blast radius. Don't disable the whole product if a tenant-scoped fix is available.

## Postmortem cadence

For every SEV-1 and SEV-2:

- Within 48 hours: timeline drafted by the scribe.
- Within 1 week: postmortem doc published using the [RCA Template](../rca-template.md).
- Within 2 weeks: postmortem review meeting; action items have owners and deadlines.
- 30 days later: action item completion check.

Blameless. Always. People are not the problem; the system that allowed the failure is the problem.

## What an agent postmortem must include

Beyond standard fields, agent postmortems also cover:

- **Trace exemplars** — links to representative bad traces.
- **Eval delta retrospective** — did the eval suite catch this? If not, why not?
- **Prompt / model / route involved** — versions, owners.
- **Cost impact** — direct (provider charges) and indirect (incident response time).
- **Quality impact** — measured drop in `agent.quality.signal` if any.
- **User impact** — affected tenants, affected sessions, affected users.
- **Eval suite update** — at least one new eval case added from this incident.

## Anti-patterns

- **Ad-hoc severity decisions.** Use the matrix.
- **No scribe.** Without a timeline, the postmortem is fiction.
- **Postmortem without action items.** Nothing changed; expect the same incident.
- **Action items without owners.** Same outcome.
- **Blame.** Drives behaviors underground; the next incident is worse.
- **No eval-suite update.** The incident teaches the agent nothing.

## Tools

- PagerDuty, Opsgenie, Splunk On-Call — paging.
- Statuspage, Atlassian Statuspage, Cachet — public status.
- Jeli, Blameless, Rootly — incident management platforms.
- Internal: a templated Slack workflow that creates the incident channel, scribe role, and roles list automatically.

## Further reading

- [Incident Response Playbook](../incident-response-playbook.md) — the on-call runbook starter.
- [RCA Template](../rca-template.md) — the postmortem doc format.
- [Reliability](../reliability/) — preventing tomorrow's incidents.
