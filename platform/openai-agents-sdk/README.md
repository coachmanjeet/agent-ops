# OpenAI Agents SDK

> A lightweight agent loop SDK from OpenAI with built-in tracing hooks. Good fit for simpler agents that don't need a full graph orchestrator.

## 1. Overview

The OpenAI Agents SDK provides an opinionated agent loop with first-class support for tools, hand-offs (multi-agent), tracing, and guardrails. It's the simplest path if you're already on OpenAI / Azure OpenAI and want minimal abstraction.

Strengths:
- Small surface area; easy to read end-to-end.
- Built-in tracing emitter; integrates with OTel and OpenInference.
- Clean hand-off model for multi-agent.
- First-class guardrail abstractions.

Limits:
- Tightly oriented toward OpenAI's models; using it with other providers is supported but feels secondary.
- Less mature than LangChain ecosystem in third-party integrations.
- Missing some operational primitives — you build cost ceilings, retries on top.

## 2. Architecture

```mermaid
flowchart LR
    User[User] --> Loop[Agent loop]
    Loop --> LLM[Model]
    Loop --> Tool[Tools]
    Loop --> Guard[Guardrails]
    Loop --> Hand[Handoff to other agent]
    Loop -.tracing hooks.-> Sink[Trace sink<br/>Phoenix / Langfuse / Datadog]
    classDef k fill:#0e1116,stroke:#3b82f6,color:#fff,rx:6,ry:6;
    class Loop,LLM,Tool,Guard,Hand,Sink k
```

## 3. Setup

1. `pip install openai-agents` or the JS equivalent.
2. Define an `Agent` with instructions, tools, and (optionally) guardrails.
3. Configure the trace sink — OpenInference / OTel exporter to your trace store.
4. Wrap the agent run with cost ceiling, hard timeout, idempotency primitives.
5. For multi-agent: define hand-off targets explicitly.

## 4. Instrumentation

The SDK emits trace events for every loop iteration: model call, tool call, guardrail check, hand-off. Wire the OpenInference exporter or OTel exporter and the spans flow to your store.

The default trace shape aligns reasonably with the [canonical schema](../../observe/telemetry-schema.md); a thin adapter layer can normalize attribute names.

## 5. Dashboards

Reuse the standard agent dashboards (Health / Cost / Quality / Drift) — see [`../../observe/dashboards/`](../../observe/dashboards/). Nothing SDK-specific needed.

## 6. Best Practices

- **Add operational wrappers.** The SDK doesn't enforce cost caps or hard timeouts; build a small `RunWithLimits` wrapper.
- **Use structured outputs.** The SDK supports schema-validated outputs; use them.
- **Hand-off explicit, not chained.** `handoff_to(other_agent)` is clearer than nested calls.
- **Guardrails at agent definition.** Define them once, not at every call site.
- **Pair the SDK with a non-OpenAI model for redundancy.** Even when using OpenAI primary, configure a fallback to Anthropic / open models for outage scenarios.

## 7. Production Considerations

- **Scale**: lightweight; scales as your Python / Node workers scale.
- **Cost**: same as any LLM agent — cap aggressively.
- **Multi-tenant**: tenant context propagation is your responsibility.
- **Compliance**: depends on your model provider's posture.
- **Lock-in**: low for the loop itself; medium if you adopt OpenAI's hosted features (Assistants, file search).

## Common pitfalls

- **Treating the SDK as a complete platform.** It's a loop; ops infrastructure is yours.
- **Default tracing without sampling.** Disable or sample for cost.
- **Unbounded hand-offs.** Add a hand-off depth limit.

## Further reading

- [Single-Agent Example](../../examples/single-agent/), [Multi-Agent Example](../../examples/multi-agent/).
- OpenAI Agents SDK docs: `platform.openai.com/docs/guides/agents`.
