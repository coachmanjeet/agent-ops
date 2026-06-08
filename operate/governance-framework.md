# Governance Framework

A practical operating model for the policy, change, and audit aspects of running agents. Vendor-neutral; adapt to your org's existing governance machinery.

## Goals

A working governance framework should:

1. **Make every change auditable** — who changed what, when, why.
2. **Match approval to blast radius** — small changes ship fast; large changes get review.
3. **Make policy explicit** — guardrails, retention, scope are documented, not folklore.
4. **Trace from incident to control** — when something fails, you can show why the control didn't catch it.
5. **Survive audits** — internal and external, without scrambling.

It should not:

- Become a velocity tax that nobody respects.
- Live in a separate document graveyard nobody reads.
- Require a separate team to fill out forms for every prompt tweak.

## The artifact registry

Every governable artifact lives in a registry — versioned, owned, reviewed.

| Artifact | Lives in |
|---|---|
| Prompts | Prompt registry (Langfuse, LangSmith, custom) |
| Tools | Tool registry (YAML in repo or DB) |
| Models / routing rules | Routing config (versioned) |
| Guardrails / policies | Policy registry |
| Eval datasets | Dataset store |
| Vendor inventory | Compliance system or warehouse table |

For each artifact:

- Stable ID (`p_support_triage_v3`).
- Version (`3` or `2026-06-01`).
- Owner (a team or named individual).
- Review cadence (e.g., quarterly).
- Last reviewed date.
- Linked traces / metrics so you can see how it performs.

## Change classes

Not all changes deserve the same review. Tier them:

```mermaid
flowchart LR
    Class1[Class 1<br/>cosmetic] --> Auto[Author commits + merges]
    Class2[Class 2<br/>behavioral, low-risk] --> Peer[Peer review + eval delta]
    Class3[Class 3<br/>user-visible behavior] --> Approver[Named approver + staging A/B]
    Class4[Class 4<br/>policy or guardrail] --> CAB[Trust review + change record]
    classDef k fill:#0e1116,stroke:#3b82f6,color:#fff,rx:6,ry:6;
    class Class1,Class2,Class3,Class4 k
```

| Class | Examples | Review |
|---|---|---|
| 1 — Cosmetic | Whitespace, docs, internal renames | Author self-merge |
| 2 — Behavioral, low-risk | Prompt clarification, few-shot tweaks | Peer review + eval delta |
| 3 — User-visible behavior | Model swap, tool addition, routing change | Named approver + staging A/B + author signoff |
| 4 — Policy or guardrail | New guardrail, retention change, vendor onboarding | Trust review + audit-logged change record |

The class is decided per change set, not per artifact. A "small" prompt edit can still be Class 3 if it changes user-visible behavior.

## Change records

Every Class 2+ change generates a record:

```yaml
change_id: chg_2026...
ts: 2026-06-07T...
class: 3
artifact: prompt
artifact_id: p_support_triage_v3
artifact_version_from: 2
artifact_version_to: 3
diff: <link or hash>
hypothesis: "Cuts ambiguous-question failure mode"
eval_delta:
  quality: +0.4
  cost: +1%
  latency: +0%
approver: alice@example.com
deploy_strategy: 5-50-100
deploy_started: 2026-06-07T...
deploy_completed: 2026-06-08T...
related:
  incident: null
  ticket: PROJ-1234
```

Change records are queryable. "Show me every prompt change for `support-triage` in Q2" is a one-line query.

## Approvers and ownership

Who can approve what:

| Class | Approvers |
|---|---|
| 1 | Author |
| 2 | Peer (any team member) |
| 3 | Named approver from the agent's owning team |
| 4 | Trust / Security team representative + agent owner |

Approver authority is delegated, not concentrated. A single bottleneck approver kills velocity. Multiple named approvers per team prevents that.

## Policy lifecycle

Guardrail and retention policies are themselves artifacts under governance:

```mermaid
flowchart LR
    Draft[Draft] --> Review[Stakeholder review]
    Review --> Approve[Trust + Security approve]
    Approve --> Deploy[Deploy with rollout plan]
    Deploy --> Monitor[Monitor effectiveness]
    Monitor --> Renew[Quarterly review]
    Renew -->|no change| Monitor
    Renew -->|change| Draft
    Monitor -->|drift / incident| Draft
    classDef k fill:#0e1116,stroke:#3b82f6,color:#fff,rx:6,ry:6;
    class Draft,Review,Approve,Deploy,Monitor,Renew k
```

Every policy has:

- An ID, version, owner.
- Effectiveness metrics (block rate, false-positive rate, drift).
- Last reviewed date and next review due date.
- A linked rollout plan and rollback plan.
- Audit-log entries on every fire.

## Audit log

The audit log captures, append-only:

- Every Class 2+ change record.
- Every guardrail decision (`allow`/`block`/`rewrite`/`flag`).
- Every agent action affecting an external system (mutation).
- Every deletion request and its propagation.
- Every guardrail bypass.
- Every approver decision.

Storage:

- Append-only. No updates, no deletes (except via court-order / regulator-mandated process).
- Retention: per-regulation, often 1–7 years.
- Queryable by user, tenant, agent, change_id, time range.
- Backed up; tamper-evident.

## Vendor governance

Every external dependency goes through:

1. **Initial review** — data flow, sub-processors, certifications, residency.
2. **DPA / contractual review** — legal sign-off.
3. **Onboarding record** — added to the vendor inventory.
4. **Annual review** — re-validate certifications, sub-processors, terms.
5. **Offboarding** — when retired, document data retention and deletion.

Vendor inventory is part of governance, not separate from it.

## Customer / tenant transparency

Customers in regulated industries will ask for:

- A current list of sub-processors / vendors.
- A description of the data they hold and how it's used.
- An audit log of actions taken on their account.
- A retention schedule.
- A deletion-on-request mechanism.

Build these as features, not as one-off responses.

## Annual rituals

Calendar items:

- Q1: Reliability scorecard. Optimization scorecard.
- Q2: Vendor inventory review. Policy review.
- Q3: Red-team / adversarial-eval rotation. Chaos exercise.
- Q4: External audit (if applicable). Compliance posture review.

Continuous:

- Weekly: drift dashboard review.
- Weekly: SME annotation session.
- Monthly: change-class audit (was the right class assigned to each?).
- Monthly: bypass-audit (any guardrail bypasses still active that should have expired?).

## Anti-patterns

- **Governance owned by one person.** Single point of failure and burnout.
- **Forms for everything.** Velocity tax kills the framework.
- **Policy registry that's a Confluence page nobody updates.** Make it a system; surface it where work happens.
- **No automation.** Every record manually filled = no records filled.
- **No incident → policy linkage.** When the same root cause repeats, governance hasn't done its job.

## Further reading

- [Governance, Security, Compliance](governance-security-compliance/) — sub-topic.
- [Guardrails](guardrails/) — the runtime side.
- [Production Readiness Checklist](production-readiness-checklist.md) — pre-launch governance gate.
