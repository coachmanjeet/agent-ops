# Production Readiness Checklist

The full pre-launch checklist for an AI agent. Score honestly. Items in the **Hard requirements** section block launch.

This is the operate-pillar superset of [`../observe/monitoring-checklist.md`](../observe/monitoring-checklist.md) — it includes observability and adds reliability, guardrails, governance, and incident readiness.

## Hard requirements (do not ship without these)

### Observability
- [ ] Every agent run emits an end-to-end trace with the canonical schema.
- [ ] Tokens (in/out/cached), cost USD, latency emitted per LLM call.
- [ ] Run-level outcome attribute (`ok`/`error`/`timeout`/`blocked`) on every trace.
- [ ] Structured logs include `trace_id` and `span_id`.

### Reliability
- [ ] **Hard timeout** on every run, every LLM call, every tool call.
- [ ] **Cost ceiling per run** with explicit abort behavior above the cap.
- [ ] **Per-tenant daily cost cap** with throttle behavior at the cap.
- [ ] **Loop detection** — same tool with same args > 3 times aborts.
- [ ] **Idempotency keys** on every mutating tool call.
- [ ] **Hard retry caps** on every external call.

### Guardrails
- [ ] **Input guardrails** on prompt-injection signatures and abuse patterns.
- [ ] **Output guardrails** on PII leakage and policy violations.
- [ ] Every guardrail decision logged with policy ID, version, verdict, action.
- [ ] **Bypass auth** — only audited, time-bound, per-trace.

### Monitoring & Alerting
- [ ] Availability SLO with burn-rate alert.
- [ ] Latency SLO with burn-rate alert.
- [ ] Quality SLO with regression alert (online quality signal).
- [ ] Cost SLO (or hard alert at a cost-spike threshold).
- [ ] Each paging alert links to a runbook with documented top-3 mitigations.

### Privacy & Security
- [ ] PII redaction at SDK emit, before any store sees raw data.
- [ ] No secrets in prompts, tool descriptions, or trace attributes.
- [ ] Tenant isolation enforced for traces, logs, caches, and indices.
- [ ] Authn / authz: agent inherits user permissions; never broader.

### Audit & Compliance
- [ ] Every agent action that mutates external state is audited (who, what, when, why).
- [ ] Audit log retention ≥ 90 days (longer per regulation).
- [ ] Right-to-be-forgotten plan documented.
- [ ] Data residency requirements identified per tenant.

### Incident Readiness
- [ ] On-call rotation defined.
- [ ] Severity matrix documented.
- [ ] Status page integration ready.
- [ ] Vendor escalation runbook for each major dependency.
- [ ] One synthetic failure has been triggered end-to-end (page → ack → mitigate).

## High value (target within 30 days of launch)

### Observability
- [ ] Per-tool error metrics with per-tool SLOs.
- [ ] Per-prompt-version metrics; quality and cost can be sliced by `prompt.version`.
- [ ] Cost-per-successful-run on a pinned dashboard.
- [ ] One online quality signal per session.
- [ ] Tail-based sampling: errors / high-cost / negative-quality at 100%.

### Reliability
- [ ] Fallback model configured and exercised.
- [ ] Fallback paths for each tool documented.
- [ ] Circuit breakers per dependency.
- [ ] Bulkheads per tenant or per request class.

### Resilience
- [ ] Synthetic failure exercises run quarterly.
- [ ] Vendor-side outage runbook tested in staging.
- [ ] Graceful-degradation copy reviewed by product.

### Governance
- [ ] Prompt registry with versions, owners, hashes.
- [ ] Tool registry with versions, owners, SLAs.
- [ ] Change audit log appended for every prompt / model / tool change.
- [ ] Per-route guardrails configured (tenant tier, intent class).

## Stage 4 (target within 90 days)

- [ ] Per-tenant SLOs (availability, latency, cost).
- [ ] Quality dashboard with `agent.version` trend.
- [ ] Drift dashboard reviewed weekly.
- [ ] Production failures auto-feed eval suite.
- [ ] Conversation logs by reference (not inline) with access controls.
- [ ] Schema enforcement at SDK and collector.
- [ ] Quarterly chaos exercise on a real failure mode.
- [ ] Compliance reporting automated (data inventory, audit log queries, deletion records).
- [ ] Adversarial / red-team eval set in the suite.
- [ ] Vendor due-diligence file maintained per dependency.

## Stage 5 (the long game)

- [ ] Optimization loop wired (telemetry + feedback feed automated tuning of bounded dimensions).
- [ ] Per-tenant quality SLOs.
- [ ] Drift triggers automatic re-eval.
- [ ] Annual external audit (security or compliance) with no material findings.
- [ ] Public status page and SLA commitments for premium tiers.
- [ ] Internal "GameDay" run on production with comms.

## Dry-run before launch

The day before exposing the agent to traffic:

1. **Force a synthetic tool failure.** Confirm the alert fires, the runbook link works, the right person gets paged, and the fallback path kicks in.
2. **Force a synthetic LLM rate-limit.** Confirm the fallback model is engaged.
3. **Force a synthetic guardrail block.** Confirm the user-facing copy is acceptable; the audit log captures the policy.
4. **Force a cost-cap hit.** Confirm the abort behavior produces a clean error.
5. **Force a load spike.** Confirm capacity and bulkheads behave; latency degrades gracefully.
6. **Walk a real trace.** Pick a random staging trace; can you, in under a minute, see every span, attribute, cost, outcome?
7. **Privacy spot-check.** Sample 10 traces; confirm no raw PII visible anywhere.
8. **Cost reconciliation.** Compare derived `llm.cost.usd` to staging provider invoice — within 2%.

If 8/8 pass, you're ready.

## Re-score quarterly

Production readiness is not a one-time event. Re-score every quarter; the trend matters more than the absolute number. A 70% score that's improving beats an 85% score that's drifting.
