# Contributing to AgentOps

Thanks for your interest in making AgentOps the definitive resource for operating AI agents in production. This guide explains what we're looking for and how to get a contribution merged.

## What we accept

AgentOps is a **content-first, vendor-neutral** repository. The bar for inclusion is whether content helps a practitioner observe, improve, or operate agents in production.

| Type of contribution | Examples |
|---|---|
| New written content | A new sub-topic README, a missing playbook, a checklist, a case study |
| Improvements to existing content | Fixing inaccuracies, adding citations, sharpening checklists, replacing prose with diagrams |
| Reference architectures | Mermaid diagrams + narrative for new agent patterns (e.g. ReAct + RAG, swarm coordination) |
| Platform integrations | New `platform/<vendor>/README.md` following the 7-section template |
| Examples | New `examples/<pattern>/README.md` following the architecture-only template |
| Templates | Production-readiness checklists, RCA templates, scorecards, runbook skeletons |

## What we **don't** accept

- Pure marketing content for a single vendor (we're vendor-neutral; show comparisons fairly)
- Copy-pasted material from a vendor's docs without synthesis or attribution
- Runnable code that doesn't have a clear maintenance owner (we'll add code in dedicated PRs once the content scaffold stabilizes)
- Speculative future-state predictions without grounding ("agents will replace all of SRE by 2027")

## How to contribute

1. **Open an issue first** for anything larger than a typo. Use the *Content contribution* template. This avoids duplicate work.
2. **Fork and branch.** Branch names: `add/<short-slug>`, `fix/<short-slug>`, `chore/<short-slug>`.
3. **Write the content.** Match the voice and section structure of neighboring files. Lean on diagrams (mermaid) where they replace 200 words of prose.
4. **Self-review with the checklist below** before opening the PR.
5. **Open a PR.** Describe what you changed and why. Link the issue. Mention any tradeoffs or open questions.

## Voice and style

- **Pragmatic, not preachy.** Practitioners are skeptical of pure theory. Ground each claim in a real-world failure mode or an observable signal.
- **Concrete over abstract.** "Track `tokens.input.cached` separately from `tokens.input.uncached`" beats "track token usage carefully".
- **Vendor-neutral but specific.** Name vendors when their behavior is distinctive. Compare honestly.
- **Mermaid for flow, structure, sequence, and state.** Use it freely. Render in GitHub-flavored markdown.
- **Short paragraphs, generous headings, scannable.** Operators read these under pressure.

## Self-review checklist

- [ ] All new headings are linked from the parent README's table of contents.
- [ ] Mermaid diagrams render on GitHub (`mermaid-render` in browser).
- [ ] Internal links use relative paths (`../platform/langfuse/`), not absolute URLs.
- [ ] Vendor names are spelled correctly and capitalized as the vendor uses them.
- [ ] No PII, customer data, or production secrets in examples.
- [ ] Claims are grounded — either cited, demonstrably true, or labelled as opinion.
- [ ] No ASCII art for things mermaid can render.
- [ ] Spell-checked.

## Reviewing other PRs

PR reviews from the community are welcome. Focus on:

- Does this help a real operator?
- Is it accurate?
- Is the tone vendor-neutral?
- Does it follow the file structure conventions?
- Are diagrams pulling their weight?

## Maintainers

This repository is currently stewarded informally. Bigger changes (new top-level pillars, structural reorganization) get discussed in an issue before a PR.

## License

By contributing, you agree your contribution is licensed under the Apache License, Version 2.0 — the repository's license.
