# Debugging

> "The agent gave the wrong answer." Now what? Debugging an agent is debugging four overlapping subsystems — prompt, RAG, tool, and workflow — each with its own characteristic failure shapes.

## Start at the trace

The single most useful debugging artifact is the trace. Open it. Walk it top to bottom.

```mermaid
flowchart TB
    T[agent.request] --> P1[agent.plan #0]
    P1 --> R[retrieval]
    P1 --> L1[llm.completion]
    L1 --> T1[tool.call: lookup_account]
    T1 --> P2[agent.plan #1]
    P2 --> L2[llm.completion]
    L2 --> Resp[agent.response]
    classDef k fill:#0e1116,stroke:#3b82f6,color:#fff,rx:6,ry:6;
    class T,P1,R,L1,T1,P2,L2,Resp k
```

Walk by asking these questions in order:

1. Did retrieval return the right documents?
2. Did the planner pick the right action?
3. Did the LLM call have the right context, tools, and instructions?
4. Did the tool receive correct arguments and return the right result?
5. Did the next plan act on the previous result correctly?
6. Did the final response use the right facts and follow the right format?

The first "no" is your debugging entry point.

## Debugging prompts

Symptoms:
- Right facts retrieved, wrong answer.
- Inconsistent answers to similar questions.
- Format violations (unstructured output where JSON expected).
- Refusal cascades on benign queries.

Approach:

1. **Look at the rendered prompt.** Not the template — the fully-rendered text the model saw. (`llm.completion` span should reference the rendered prompt by hash; pull the actual content from the prompt store.)
2. **Try with temperature 0.** Reproduces consistently?
3. **Test on a smaller variant.** A 5-line prompt that just asks the same question — does the model answer correctly? If yes, the rest of your prompt is interfering.
4. **Bisect.** Cut the system prompt in half. Does the issue still reproduce? Bisect again.
5. **Check for conflict.** Two instructions saying opposite things; the model picks one inconsistently.
6. **Check tool descriptions.** A tool description with a mismatched example confuses the planner.

## Debugging RAG

Symptoms:
- Agent says "I don't know" when the doc clearly exists.
- Agent invents facts.
- Agent cites the wrong source.

Approach:

1. **Run the same query against the index directly.** Did the right documents come back? At what rank?
2. **Check the embedding for the query.** Did query rewriting mangle it? Is the query in a language the embedding model handles?
3. **Look at the chunking.** Is the relevant fact split across two chunks?
4. **Check for index drift.** Was the relevant document removed or re-indexed?
5. **Run with re-rank disabled.** Did re-ranking *promote* a worse doc?
6. **Check the prompt's grounding instructions.** The doc was retrieved but the model ignored it — is the prompt forcing citation? Is there room in the context window?

## Debugging tools

Symptoms:
- Tool call timeout.
- Tool returns 5xx.
- Tool returns wrong data.
- Tool not picked when expected.

Approach:

1. **Replay the tool call independently.** Same args, run the tool. What happens?
2. **Check argument validity.** Did the model pass valid arguments? Schema validation?
3. **Check the downstream system.** Vendor side — outage, deprecation, throttling?
4. **Check the tool description.** Was a similar tool picked instead? Why?
5. **Check the planner's reasoning** (if the trace captured it). Did it hallucinate the tool's behavior?
6. **Check idempotency.** Was this a retry that broke a non-idempotent tool?

## Debugging workflows

Symptoms:
- Agent looped.
- Sub-agent fan-out exploded.
- The wrong sub-agent was invoked.
- A step happened that shouldn't have.

Approach:

1. **Visualize the full trace tree.** Length, depth, branching factor.
2. **Check planner iteration count.** Above the typical for this agent? Why?
3. **Look at each plan step.** Did the planner believe the previous step's result?
4. **Check sub-agent depth.** Recursion bug, or legitimate fan-out?
5. **Check for missing termination.** Was there a step that should have completed the run? Why didn't it?

## Debugging multi-agent systems

Multi-agent issues compound. The single most useful artifact is the linked trace tree showing the orchestrator and all sub-agents in one view.

Common failure modes:

- **Trace not propagated.** Sub-agent runs without parent context — trace looks like an orphan. Fix the trace propagation.
- **Sub-agent receives wrong inputs.** The orchestrator's hand-off serialization is broken. Inspect the args passed.
- **Sub-agents disagree.** Reducer / aggregator gets two contradictory results and picks the wrong one.
- **Cycle.** Sub-agent A calls sub-agent B, which calls A. Add a recursion guard.
- **Lost in translation.** Each sub-agent rephrases the user's intent until the final answer doesn't match the original question.

## Reproducing in a sandbox

Production traces have all the data, but you can't iterate quickly there. A useful debugging workflow:

1. From the failing trace, capture: rendered prompt, retrieved docs, tool args, sub-agent inputs.
2. Build a small replay harness that runs the same agent code with these inputs offline.
3. Iterate locally — vary the prompt, model, top-K, until the issue goes away.
4. Submit the case as an eval test case so the regression is caught next time.

[`agentforce-observability`] tools can do this end-to-end for Agentforce agents — replay live preview from a session trace.

## Useful trace queries

A debugging library worth keeping:

- "Find all traces in the last 24h with `error.class = X`."
- "Find traces where `agent.tool.calls.total` > 10."
- "Find traces with `agent.response.outcome = blocked` and the policy that fired."
- "Find traces where a specific document ID was retrieved."
- "Find traces from this user / tenant."
- "Find traces from this prompt version."

These should be one-click in your trace store. If they aren't, fix the indexing.

## Anti-patterns

- **Print-statement debugging.** Add tracing instead.
- **Debugging in prod with no replay capability.** Build the offline replay harness.
- **Fixing without an eval case.** Same bug ships next month.
- **Single trace, declared root cause.** Always sample across multiple instances.
- **Blaming "the model."** It's almost always your prompt, your tool description, or your retrieval — not the model.

## Tools

- [`langfuse/`](../../platform/langfuse/), [`langsmith/`](../../platform/langsmith/), [`arize-phoenix/`](../../platform/arize-phoenix/) — trace search, replay.
- [`agentforce/`](../../platform/agentforce/) — Agentforce session traces in Data Cloud + live preview.
- DSPy, custom replay harnesses — offline iteration.

## Further reading

- [Tracing](../../observe/tracing/) — what to capture.
- [Telemetry Schema](../../observe/telemetry-schema.md) — canonical attributes.
- [Continuous Learning](../../improve/continuous-learning/) — turning every debug session into an eval case.
