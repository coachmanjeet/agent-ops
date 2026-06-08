# Resilience

> Resilience patterns make a system tolerant of failures it can't prevent. For agents, the failures come from LLM providers, tool APIs, vector DBs, and the agent's own non-determinism.

## The four core patterns

```mermaid
flowchart LR
    Call[Outbound call] --> Retry[Retry<br/>with backoff + jitter]
    Retry -->|fails| Fallback[Fallback<br/>cheaper / cached / static]
    Fallback -->|fails| CB[Circuit breaker<br/>stop trying for window]
    CB --> Degrade[Degrade gracefully]
    classDef k fill:#0e1116,stroke:#3b82f6,color:#fff,rx:6,ry:6;
    class Retry,Fallback,CB,Degrade k
```

## 1 — Retries

The right kind of retry helps; the wrong kind makes outages worse.

**Do:**
- Exponential backoff with jitter (avoid synchronized retry storms).
- Cap retry count (3 is usually enough).
- Retry only on transient errors (`429`, `503`, network errors), never on permanent ones (`401`, `403`, `404`, validation errors).
- Honor `Retry-After` headers when the provider gives them.
- Use idempotency keys for any mutation.

**Don't:**
- Retry without limits.
- Retry the same call repeatedly with no change in inputs (other than backoff).
- Retry on errors that won't change.
- Treat retries as free — they cost tokens, time, and provider quota.

A useful pattern: **per-call retry policy declared in the tool registry.**

```yaml
- name: lookup_account
  retry:
    max: 3
    backoff: exponential
    base_ms: 200
    max_ms: 5000
    jitter: 0.2
    on: [timeout, 503, 502]
```

## 2 — Fallbacks

When the primary path fails, the fallback gives a degraded but useful answer.

| Primary | Fallback |
|---|---|
| Big model | Smaller / cheaper model |
| Live retrieval | Cached retrieval |
| Live tool | Cached or static response |
| Live LLM | Pre-computed canned answer |
| Personalized | Generic |

The fallback must be:
- **Faster than the primary** (otherwise it's just another slow path).
- **Marked in the trace** (`agent.fallback.reason`) so dashboards show fallback usage.
- **Tracked as a metric** — fallback rate is an important signal; it should be small but non-zero.
- **Not a hidden silent degradation** — surface to the user when it materially affects their experience.

## 3 — Circuit breakers

When a dependency is failing repeatedly, **stop calling it**. Save your latency, save your budget, give the dependency time to recover.

A simple breaker has three states:

```mermaid
stateDiagram-v2
    [*] --> Closed
    Closed --> Open: error rate > threshold
    Open --> HalfOpen: cooldown elapsed
    HalfOpen --> Closed: probe call succeeds
    HalfOpen --> Open: probe fails
```

For agents, breakers per-dependency-per-tenant (so one bad tenant doesn't pull down others). Configure:

- **Threshold:** what error rate over what window opens the breaker (e.g., 50% over 1 minute).
- **Cooldown:** how long open before probing (start with 30s, tune up).
- **Probe size:** how many requests in half-open state before deciding (1 is enough for most).

When the breaker is open, the call fails fast → the fallback path runs. The user gets a degraded response immediately rather than waiting for a 30s timeout.

## 4 — Graceful degradation

When everything else fails, return *something* useful, not nothing.

Examples for agents:

- "I can't access the latest account information right now, but I can help with general questions about [topic]."
- "Our automated assistant is briefly unavailable. Connecting you with a human agent."
- For autonomous workflows: stop, log, surface to a human queue, don't take destructive action.

The user-facing copy matters. A vague "Something went wrong" trains users to distrust the agent. A specific "I can't reach the account system right now" preserves trust.

## Chaos engineering for agents

Resilience patterns are theory until you've broken the system on purpose.

A starter chaos roster:

| Failure injection | What to watch |
|---|---|
| LLM provider returns 429 for 5 minutes | Does the fallback model engage? Does latency degrade gracefully? |
| One tool returns 500 for 10% of calls | Does retry kick in? Does the circuit breaker open after the threshold? |
| Vector DB latency 5× normal | Does retrieval-cache pick up? Do users notice? |
| LLM provider returns malformed JSON | Does schema validation catch it? Does re-call work? |
| Agent service container restarts | Are in-flight runs aborted cleanly? Are retries reissued? |

Run quarterly in staging. Run yearly in production with explicit comms (a "GameDay").

## Bulkheads

Don't let one tenant's bad agent run impact others. Bulkheads:

- Per-tenant LLM connection pools / rate limits.
- Per-tenant cost ceilings.
- Per-tenant queue / worker pools.
- Separate vector index instances for high-volume tenants.

Without bulkheads, one tenant's prompt-injection-driven loop can degrade the experience for everyone else.

## Saturation handling

Eventually, traffic exceeds capacity. Have a plan:

- **Load shedding** — when in-flight runs exceed threshold, reject new requests with a clear message.
- **Tier-based shedding** — premium tenants pass; free tier sees rejection first.
- **Backpressure** — slow incoming acceptance to match downstream capacity, instead of accepting and timing out.
- **Asynchronous fallback** — for non-interactive workflows, queue the request for later.

## Anti-patterns

- **Retry inside the agent's prompt logic.** Retry should be in framework code, not in prompts asking the model to "try again."
- **Unbounded retries.** Cause cost runaways and provider rate-limit cascades.
- **No circuit breaker.** Outage on a dependency becomes outage on the agent.
- **Silent fallback.** Users notice; if you don't tell them, they assume the agent is broken.
- **Never tested.** Resilience without chaos testing is hopeful theater.

## Tools

- Polly (.NET), Resilience4j (Java), tenacity (Python), retry-axios (Node) — retry libraries.
- Hystrix (Netflix, archived), Resilience4j, Sentinel — circuit breakers.
- Litmus, Chaos Mesh, Gremlin, AWS Fault Injection Service — chaos engineering platforms.
- Custom: a small `tool-call-wrapper` library that applies retry / breaker / fallback uniformly.

## Further reading

- [Reliability](../reliability/) — SLOs, dependency contracts.
- [Production Readiness Checklist](../production-readiness-checklist.md).
- [Tool Call Optimization](../../improve/playbooks/tool-call-optimization.md) — when retry is the right lever.
