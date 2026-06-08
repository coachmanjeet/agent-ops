# Playbook — RAG Optimization

> When the agent doesn't have the facts it needs, the answer is a guess. Retrieval is the most-tunable, most-impactful subsystem in many agent stacks.

## Diagnose first

Three measurements before any change:

- **Hit rate** — what % of retrievals return at least one relevant document? (`agent.retrieval.miss.total / agent.retrieval.queries.total`)
- **Top-K saturation** — at K=5, do you usually need all 5? Or do most useful docs land at rank 1 or 2?
- **Answer-grounding rate** — when the agent answers, does the answer use the retrieved docs? (LLM-as-judge or human spot check.)

These three numbers diagnose 80% of RAG bottlenecks.

| Pattern | Levers, in order |
|---|---|
| Low hit rate | Indexing & chunking → query rewriting → hybrid search |
| Useful docs at low rank | Re-ranker → richer embedding → better query |
| Right docs retrieved, wrong answer | Prompt → context window → output format |
| Slow retrieval | Caching → smaller index → cheaper embedding |

## Lever 1 — Re-ranker (highest leverage)

A re-ranker after retrieval is the single biggest quality lever for most teams.

- **Cross-encoder** — small model that scores `(query, doc)` pairs. Plug in cohere rerank, BAAI bge-reranker, or a fine-tuned classifier.
- **LLM-as-reranker** — a fast model gives a 1–10 score per doc. Higher quality, more expensive.
- **Fusion of signals** — combine BM25 score, dense score, and re-ranker score with learned weights.

Cheap to add, often a 10–30% quality lift.

## Lever 2 — Top-K tuning

Don't pick K=10 because it sounds safe. Measure.

- Run the eval suite at K=3, K=5, K=10, K=20.
- Quality usually plateaus around K=5–8.
- Beyond the plateau, you're paying tokens for noise — and noise actively hurts answer quality.

## Lever 3 — Chunking

Default 512-token fixed chunks is a starting point, not an answer.

- **Semantic chunking** — split on natural boundaries (headings, paragraphs).
- **Overlapping windows** — 50–100 token overlap preserves context across chunks.
- **Parent-document expansion** — retrieve at chunk level, expand to parent section for the model.
- **Metadata-rich chunks** — include source, section, last-updated; let the model use them.

## Lever 4 — Hybrid search

Dense embeddings miss exact matches and rare terms. BM25 misses semantic neighbors. Combining them recovers both.

- **Reciprocal rank fusion (RRF)** — simple, robust starting point.
- **Weighted score fusion** — tunable per domain.
- **Cascade** — BM25 first, dense to re-rank, or vice versa.

Often a 10–15% lift on tail queries with little engineering effort.

## Lever 5 — Query rewriting

The user's literal question is rarely the best retrieval query.

- **HyDE** — generate a hypothetical answer with an LLM, embed *that* for retrieval.
- **Query expansion** — add synonyms, alternative phrasings.
- **Conversation-aware rewriting** — rewrite the query using session context (resolves "what about it?" referents).
- **Sub-question decomposition** — for compound queries, retrieve once per sub-question.

Latency cost is real; benchmark before adopting.

## Lever 6 — Index hygiene

Often the cheapest fix.

- **Dedupe near-duplicates.** Customer FAQs that exist 7 times in different docs poison retrieval.
- **Remove dead pages.** Deprecated docs, year-old release notes, broken links.
- **Re-embed periodically.** Embedding models improve; old vectors don't.
- **Track per-doc serving rate.** Documents that retrieve frequently but never end up grounding answers may be misleading the model.

## Lever 7 — Embeddings

Switching embedding models is high-leverage but rarely cheap (re-embed everything, validate, migrate).

- **Multilingual or domain-specific.** General models underperform on legal, medical, code.
- **Asymmetric embeddings.** Some models embed queries and docs with different prompts.
- **Newer ≠ better.** Always benchmark on your eval suite.

## Lever 8 — Generation-side context

Even with perfect retrieval, the model can ignore the docs.

- **Cite-or-refuse.** Force the model to cite document IDs in its answer; refuse if it can't.
- **Faithfulness check.** A small judge model checks whether the answer is grounded in the retrieved docs.
- **Order docs intentionally.** Most-important first; LLMs attend more to start/end of context.
- **Fence the context.** XML or JSON tags around retrieved docs reduce blending with instructions.

## A measurement-first cycle

Don't change two things at once. Cycle:

```mermaid
flowchart LR
    Base[Baseline metrics] --> Hyp[Hypothesis<br/>'reranker boosts hit rank'] --> Change[One change] --> Test[Eval suite + spot-check] --> Decide{Decide}
    Decide -->|win| Adopt
    Decide -->|loss| Discard
    Decide -->|inconclusive| MoreData[Run on more cases]
    MoreData --> Test
    classDef k fill:#0e1116,stroke:#3b82f6,color:#fff,rx:6,ry:6;
    class Base,Hyp,Change,Test,Decide,Adopt,Discard,MoreData k
```

A useful side-quest: build an eval suite specifically for retrieval. The cases are `(query, expected_doc_ids)`. This decouples retrieval quality from generation quality and lets you tune the retrieval lever in isolation.

## Anti-patterns

- **Adopting K=10 by default.** Measured, not chosen.
- **Single-vendor lock-in early.** Use a portable embedding interface so switching is a config change, not a rewrite.
- **No re-ranker.** Easiest single lift, often skipped.
- **Free-text doc storage.** Always store metadata: source, last-updated, chunk index.
- **Ignoring retrieval cost.** Embedding APIs and vector DBs are real line items.

## Tools

- Vector DBs: Pinecone, Weaviate, Qdrant, Milvus, pgvector, Vespa, OpenSearch.
- Re-rankers: Cohere Rerank, BGE rerankers, RankGPT.
- Frameworks: LlamaIndex, LangChain RAG, Haystack.
- Eval: [`arize-phoenix/`](../../platform/arize-phoenix/), [`langfuse/`](../../platform/langfuse/), Ragas.

## Further reading

- [Optimization](../optimization/) — pillar overview.
- [Continuous Learning](../continuous-learning/) — turning RAG failures into eval cases.
- [Tracing](../../observe/tracing/) — `retrieval` span schema.
