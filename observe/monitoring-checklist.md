# Production Monitoring Checklist

The minimum bar before exposing an agent to real users. Score yourself honestly. The point isn't a passing grade — it's a prioritized backlog.

> Most teams hit ~60% of this list at launch and the rest in the first 90 days. That's fine. **Skipping items in the "Hard requirements" group is not.**

## Hard requirements (don't ship without these)

- [ ] **OpenTelemetry instrumentation** — every agent run emits at minimum `agent.request`, `llm.completion`, and `tool.call` spans with the canonical schema.
- [ ] **Trace ID on every log line** — structured logs include `trace_id` and `span_id`.
- [ ] **Cost emission per LLM call** — `llm.tokens.input`, `llm.tokens.output`, `llm.cost.usd`. Reconciles to the provider's invoice within 2%.
- [ ] **Run-level outcome attribute** — `agent.response.outcome` ∈ {`ok`, `error`, `timeout`, `blocked`}.
- [ ] **Hard timeout** — every agent run is bounded by an absolute timeout. No span can be open indefinitely.
- [ ] **One availability SLO with a burn-rate alert** — at minimum `agent.runs.failed / agent.runs.total < 1%`, paged to on-call.
- [ ] **One latency SLO with a burn-rate alert** — at minimum p95 `agent.run.duration < target`, paged to on-call.
- [ ] **One runbook** — for each paging alert, a markdown page with the top three things to check.
- [ ] **PII redaction at emit** — prompts/tool arguments/retrieval results pass through a redactor before reaching any log or span store.
- [ ] **Audit log** — every agent action affecting an external system is logged with who, what, when. Retention ≥ 90 days.

## High value (target within 30 days of launch)

- [ ] **Per-tool error metrics** — `agent.tool.errors.total{tool.name}` exists.
- [ ] **Per-prompt-version metrics** — `prompt.id` and `prompt.version` are span attributes; quality and cost can be sliced by them.
- [ ] **Cost-per-successful-run on a dashboard** — pinned to the team channel.
- [ ] **One online quality signal** — user thumbs, resolution flag, OR LLM-as-judge running on every session, written to the same trace.
- [ ] **Agent Health dashboard** — one page, four panels, on-call's bookmark.
- [ ] **Cost dashboard** — daily and rolling-7d, sliced by `agent.id` and `tenant.id`.
- [ ] **Tail-based sampling** — errors / high-cost / thumbs_down sampled at 100%.
- [ ] **Annotations on charts** — every prompt or model deploy drops a vertical line on key dashboards.
- [ ] **Provider rate-limit metric** — `agent.llm.rate_limit.backoff_ms` exists; ticket fires on sustained backoff.

## Stage 4 (target within 90 days)

- [ ] **Per-tenant SLOs** — availability, latency, and cost SLOs per tier, not just global.
- [ ] **Quality dashboard** — thumbs / resolution / escalation rates by `agent.version`, weekly trend.
- [ ] **Drift dashboard** — tokens-per-run, tool-calls-per-run, sub-agent-depth, cache-hit ratio. Reviewed weekly.
- [ ] **Production traces auto-feed eval suite** — sampled `thumbs_down` and error traces become test cases on the next eval run.
- [ ] **Cost SLOs with alerts** — cost-per-success budget; per-tenant daily cap.
- [ ] **Conversation logs** — content stored by reference, redacted preview on the trace, access controls and retention enforced.
- [ ] **Schema enforcement** — SDK rejects spans missing required attributes; collector quarantines non-conforming spans.

## Stage 5 (the long game)

- [ ] **Optimization loop is wired** — telemetry + feedback feed automated prompt / model / routing improvements (with human approval).
- [ ] **Per-tenant quality SLOs** — not just global; surface tenant-specific regressions.
- [ ] **Drift triggers re-eval** — a drift threshold on a key metric automatically re-runs the eval suite and pages an author if it falls.
- [ ] **Audit reports run on schedule** — compliance reports are generated, not assembled in panic before audits.
- [ ] **Dashboards are pruned, not added** — quarterly review removes panels nobody used.

## Pre-launch dry run

The day before exposing the agent to traffic:

1. **Force a synthetic failure** — kill a tool. Confirm the alert fires, the runbook link works, and the right person gets paged.
2. **Force a synthetic spike** — replay 10× normal traffic in staging. Confirm dashboards reflect it; cost numbers look sane.
3. **Walk a real trace** — pick a random staging trace; can you, in under a minute, see every step, attribute, cost, and outcome?
4. **Privacy spot-check** — sample 10 traces; confirm no raw PII in span attributes or logs.
5. **Cost reconciliation** — compare your derived `llm.cost.usd` to the staging provider invoice for the same window. Within 2%?

If all five pass, you're ready.

---

Re-score this checklist once a quarter. The score will tell you whether your observability is improving or rotting. Both happen.
