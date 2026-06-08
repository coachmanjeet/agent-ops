# Root Cause Analysis Template

A starter template for post-incident review. Adapt to your culture; the structure matters more than the specifics.

> Blameless. Always. The system that allowed the failure is the problem, not the people.

---

# RCA: <one-line summary>

**Severity:** SEV-<n>
**Date(s):** YYYY-MM-DD
**Duration:** Hh Mm
**Author:** <name>
**Reviewers:** <names>
**Status:** Draft / In review / Approved
**Related:** <links to alerts, dashboards, sample traces, GUS or Jira tickets>

## Summary

A 2–4 sentence executive summary. What happened, who was affected, what we did, what's next.

## Impact

| Dimension | Detail |
|---|---|
| Users affected | <count or scope> |
| Tenants affected | <count or list> |
| Sessions affected | <count or estimate> |
| Quality impact | <e.g., 14pp drop in thumbs_up rate over the window> |
| Cost impact | <direct cost, e.g., $X overage; indirect, e.g., 8 engineer-hours> |
| Compliance impact | <yes / no, regulatory notification triggered?> |

## Timeline

All times in <timezone>.

| Time | Event |
|---|---|
| HH:MM | First page fired |
| HH:MM | On-call acknowledged |
| HH:MM | Incident channel opened |
| HH:MM | First mitigation attempted |
| HH:MM | Root cause identified |
| HH:MM | Mitigation in place; user impact stopped |
| HH:MM | Status page resolved |

Include relevant signals: when did the dashboard reflect the issue? When did the alert fire? Was there a delay between user impact and alert?

## Root cause

**Trigger:** what specific event or change initiated the failure?

**Contributing factors:** the conditions that allowed the trigger to cause user impact (a missing guardrail, a too-aggressive cache TTL, a fallback that didn't engage).

**Why didn't we catch it earlier?** Was there a missing alert, a missed eval case, a gap in the dashboard?

A useful framing: the *5 whys*, but stop when you reach a system property that is genuinely fixable.

## What went well

- <e.g., the burn-rate alert fired within 2 minutes of impact>
- <e.g., the runbook for cost runaway worked exactly as documented>
- <e.g., the fallback model engaged automatically>

## What didn't go well

- <e.g., the cost ceiling didn't catch this because it's per-run and the issue was cumulative>
- <e.g., the dashboard didn't show per-tenant cost; we discovered the affected tenant by hand>
- <e.g., the runbook for this scenario didn't exist>

## What we got lucky on

- <e.g., this happened in business hours; if it had happened at night, the on-call would have responded slower>
- <e.g., only one tenant was affected; the same bug could affect everyone if a different tenant trigged it first>

## Action items

| # | Action | Owner | Severity | Due |
|---|---|---|---|---|
| 1 | <e.g., add per-tenant cumulative cost alert> | <name> | P1 | YYYY-MM-DD |
| 2 | <e.g., add eval case for the failure mode> | <name> | P1 | YYYY-MM-DD |
| 3 | <e.g., add runbook section for this scenario> | <name> | P2 | YYYY-MM-DD |

Action items must have:
- A specific, achievable description.
- A named owner (not a team).
- A due date.
- A severity that drives prioritization.

A postmortem with action items but no owners is a fiction.

## Eval suite update

Specifically, what new test cases come out of this?

- <new case 1, with link>
- <new case 2, with link>

Reference: [Continuous Learning](../improve/continuous-learning/).

## Lessons learned

A short narrative — 100–300 words — for the org, written in plain language. What surprised us? What does the team need to remember? What pattern should others watch for?

## Audit notes

For incidents touching governance, security, or compliance:

- Was there data exposure? Scope?
- Was there a regulatory notification trigger?
- Have downstream legal / compliance / customer-success teams been notified?
- Are there obligations (notification windows, audit reports) with deadlines?

## Followup

A 30-day check on action item completion goes here. Did all P1s ship? Did any get pushed? If pushed, are they still going to ship?

---

## Appendix: trace exemplars

| Trace ID | When | What | Link |
|---|---|---|---|
| `r_8e9...` | HH:MM | First failure | <trace-store link> |
| `r_a1b...` | HH:MM | After mitigation, recovered | <trace-store link> |

## Appendix: dashboards

| Dashboard | Window | Link |
|---|---|---|
| Agent Health | 24h around incident | <link> |
| Cost | 24h around incident | <link> |

## Appendix: comms log

| Channel | Time | Message |
|---|---|---|
| Status page | HH:MM | Investigating issue affecting <area>. |
| Status page | HH:MM | Identified; deploying mitigation. |
| Status page | HH:MM | Resolved. Postmortem to follow. |
| Internal Slack | HH:MM | <key decisions, who made them> |

---

## Authoring guidance

- Write so a reader who wasn't in the room understands what happened.
- Use specific times, specific numbers, specific names of components — not vague language.
- Quote dashboards and traces; embed screenshots where they help.
- Avoid blame language ("X should have known") — focus on system properties ("the system relied on a single human knowing X; we should make this knowledge automatic").
- Don't pad with positive language; the document's value is in honesty.
- Keep it short enough to be read. A 30-page RCA is a 0-page RCA.
