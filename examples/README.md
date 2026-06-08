# Examples

> Architecture-only walkthroughs of common agent shapes. No runnable code in this initial commit — focus on the design choices an operator must make.

Each example follows the same template:

1. **Problem statement** — what the agent does and for whom.
2. **System diagram** — mermaid.
3. **Telemetry plan** — spans, attributes, metrics specific to this shape.
4. **Monitoring & alerting plan** — SLOs, alerts, dashboards.
5. **Optimization strategy** — the levers most likely to matter.
6. **Reliability strategy** — failure modes and patterns.

## Catalog

| Example | Shape | Notes |
|---|---|---|
| [Single-agent](single-agent/) | One agent, tools, optional RAG | Start here |
| [Multi-agent](multi-agent/) | Orchestrator + specialists | Crew / hierarchical patterns |
| [RAG application](rag-application/) | Retrieval-heavy single agent | Knowledge-base assistants |
| [Workflow agent](workflow-agent/) | Stateful graph (LangGraph) | Multi-step processes with checkpoints |
| [Customer support](customer-support-agent/) | Triage + handoff | Strong feedback / outcome focus |
| [Sales](sales-agent/) | Lead qualification + CRM ops | Salesforce / Agentforce flavored |
| [IT operations](it-operations-agent/) | Diagnostic + action | High-stakes; strong audit |
| [Autonomous workflow](autonomous-workflow/) | Long-running, low human oversight | Tightest reliability requirements |

## How to use these

- **Designing a new agent.** Pick the closest shape; copy the patterns; deviate where your context demands.
- **Reviewing an existing agent.** Compare your telemetry / monitoring / reliability against the example for the same shape — is anything missing?
- **Onboarding a new team member.** Walk them through the example that matches your current production agent.

## Why no code yet

The repository's first wave is content. Examples that are *just* code can't be reused across stacks; we'd need a CrewAI version, a LangGraph version, an OpenAI Agents SDK version, an Agentforce version. Architecture is portable; code is not.

A second wave of contributions can layer working code under each example, in dedicated subdirectories per stack. PRs welcome (see [`../CONTRIBUTING.md`](../CONTRIBUTING.md)).
