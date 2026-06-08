# Incident Response Playbook

A starter runbook for the on-call. Each numbered scenario below has documented steps. Adapt to your system; keep it close at hand.

> The on-call who reads this at 3 AM hasn't seen this incident before. Write for that reader.

## Universal first 5 minutes

For any incident, regardless of severity:

1. **Acknowledge the alert** immediately so it stops paging.
2. **Open a channel** — `#incident-<id>` — and post the alert summary.
3. **Determine severity** from the [Severity Matrix](incident-management/) and the user impact.
4. **Identify recent changes** — last 24h prompt deploys, model swaps, tool changes, vendor incidents.
5. **Decide: investigate or mitigate first?** If users are actively impacted (SEV-1/2), mitigate first; investigate after.

## Scenario A — Cost runaway

**Symptom:** cost per run, or per-tenant daily spend, has spiked > 3× normal.

**Mitigate:**
1. Identify the affected `agent.id` and `tenant.id` from the dashboard.
2. If a single tenant: lower their per-run cost ceiling temporarily; consider disabling the agent for that tenant.
3. If a single agent: roll back to the previous `agent.version`. Validate cost returns to normal.
4. If neither: throttle new runs (lower QPS limit) and engage SME.

**Investigate:**
- Look at recent traces: any with extreme `agent.tool.calls.total` or `agent.llm.calls.total`?
- Loop detection: same tool with same args repeatedly?
- Sub-agent depth blow-up?
- Cache invalidation: did `agent.llm.tokens.cached` ratio drop?

**RCA must answer:** what specific change or condition caused the cost shape change, and why didn't the cost ceiling catch it?

## Scenario B — Quality regression

**Symptom:** `agent.quality.signal{up}` rate dropped > 5pp vs trailing 7d baseline.

**Mitigate:**
1. Confirm it's not noise — look at absolute counts, not rate, on small populations.
2. If a recent deploy: roll back the `agent.version` or the `prompt.version`.
3. If no recent deploy: check upstream — model change, retrieval index update, tool change.
4. Notify the agent author; assign primary investigator.

**Investigate:**
- Cluster the most recent `thumbs_down` traces; what failure mode is dominant?
- A/B compare the regressed version's traces against the prior version on matched cases.
- Check eval suite — does it reproduce? If not, why not? Add a new eval case.

**RCA must answer:** what failure mode is dominant, what change introduced it, and how does the eval suite catch this in the future?

## Scenario C — LLM provider outage / degradation

**Symptom:** rising `agent.llm.calls.failed` rate, or `agent.llm.rate_limit.backoff_ms` p95 spiking.

**Mitigate:**
1. Confirm via the provider's status page.
2. Verify the **fallback model** is engaging — `agent.fallback.reason` rate should rise.
3. If fallback isn't enough: throttle non-essential routes; degrade autonomous workflows to human queue.
4. Communicate: status page update; internal Slack.

**Investigate (post-incident):**
- Time-to-fallback: did it engage as fast as designed?
- Did the circuit breaker open? At what threshold?
- Did any downstream cascade — tool errors due to LLM-side timeouts?

**RCA must answer:** how did our fallback perform? Is the fallback latency / quality acceptable? Do we need a second fallback?

## Scenario D — Tool failure cascade

**Symptom:** `agent.tool.errors.total{tool.name=X}` rate > 5%; agent runs failing as a result.

**Mitigate:**
1. Identify the tool. Check its dashboard / SLO.
2. If vendor-side: engage vendor escalation per the dependency contract.
3. If internal: page the tool's owning team.
4. Engage the tool's fallback (cached, degraded, alternative).
5. If no fallback: temporarily disable the tool; agent gracefully degrades.

**Investigate:**
- Was retry / circuit breaker behavior correct?
- Did the agent abandon promptly when the tool was unrecoverable, or did it loop?

**RCA must answer:** what's the tool's reliability story? Does it need a fallback we don't have?

## Scenario E — Guardrail block-rate spike

**Symptom:** `agent.guardrail.blocked.total / agent.runs.total` rose sharply.

**Mitigate:**
1. Determine: legitimate threat (prompt-injection attack) or false-positive regression?
2. If attack: tighten input rate limit; engage trust-and-safety; review samples for IOCs.
3. If false-positive: identify the change (recent guardrail update? recent prompt change?). Roll back.
4. Comms: internal Slack to the trust-and-safety channel.

**Investigate:**
- Sample 20 blocks across the spike window — what's the breakdown of legitimate-block vs false-positive?
- Per-tenant: is one tenant disproportionately affected?

**RCA must answer:** what's the right balance for this guardrail going forward, and how is it tested in the eval suite?

## Scenario F — Latency regression

**Symptom:** p95 `agent.run.duration` exceeded SLO budget.

**Mitigate:**
1. Look at the latency contribution stack — which step grew?
2. If LLM: check provider status; switch to faster model on the affected route.
3. If tool: see Scenario D.
4. If retrieval: check vector DB health; engage retrieval cache more aggressively.
5. If overall: check for unbounded planner iterations; cap or roll back.

**Investigate:**
- Histogram comparison vs prior week.
- Per-`prompt.version` latency split.

**RCA must answer:** what change introduced the latency, and how is it caught in pre-production going forward?

## Scenario G — Trace volume drop / silence

**Symptom:** `agent.runs.total` rate dropped sharply with no corresponding traffic drop in upstream systems.

**Mitigate:**
1. Confirm the trace pipeline isn't the issue: does another metric (logs, raw provider invoice) corroborate?
2. If trace-pipeline issue: check OTel collector, trace store ingestion, sampling config.
3. If genuine traffic drop: check the agent's runtime — crash loop? Auth failure? Routing change upstream?

**Investigate:**
- Sampling regression — did a config change cut sampling?
- Quota — did a trace store quota suspend ingestion?

**RCA must answer:** is observability-side noise or runtime-side actual outage? Build the missing alarm.

## Scenario H — Prompt-injection / abuse incident

**Symptom:** Trust & Safety reports an abuse pattern; or a security researcher discloses a bypass.

**Mitigate:**
1. **Do not patch in prod blindly.** Reproduce in staging first to confirm.
2. Tighten input guardrails to block the specific signature.
3. If account-compromise is implicated: engage account-security on user remediation.
4. Engage Comms / Legal for any disclosure obligations.

**Investigate:**
- How long was the bypass exploitable in production?
- Is the bypass exploitable across other agents?
- Was data exposed? Audit the affected runs.

**RCA must answer:** how do we systematically prevent this class of attack? The fix isn't only a regex; it's a guardrail-design question.

## Comms templates

### Internal Slack — incident open
```
SEV-<n> :: <agent.id> :: <one-line summary>
Impact: <users / tenants / scope>
Active dashboards: <link>
Sample failing trace: <link>
Channel: #incident-<id>
IC: <name>
```

### Status page — investigating
```
We are investigating an issue that may cause delayed or failed responses
in <product area>. We have engineering engaged and will provide an update
within 30 minutes.
```

### Status page — identified, mitigating
```
We have identified an issue affecting <product area>. We are deploying a
mitigation. Customers may continue to see <observed symptom>; we will
update once the mitigation is in place.
```

### Status page — resolved
```
The issue affecting <product area> has been resolved. <Brief root cause>.
We will publish a public postmortem within 5 business days.
```

## After the incident

1. Within 48 hours: timeline drafted (scribe).
2. Within 1 week: postmortem using the [RCA Template](rca-template.md).
3. Within 2 weeks: review meeting; action items have owners and deadlines.
4. 30 days later: action item completion check.
5. Eval suite: at least one new test case from the incident.
6. Runbook: this playbook gets a new section if the scenario was novel.

## Anti-patterns

- **Mitigating without acknowledging the alert.** Pages everyone again.
- **Mitigating without a channel.** No timeline, no scribe, no postmortem.
- **Skipping the RCA.** Same incident next month.
- **Action items without owners.** Same outcome.

## Further reading

- [Incident Management](incident-management/) — sub-topic overview.
- [RCA Template](rca-template.md) — postmortem doc format.
- [Reliability](reliability/) — preventing tomorrow's incidents.
