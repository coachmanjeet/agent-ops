# Example — RAG Application

A single agent whose value depends almost entirely on retrieval quality. Knowledge-base assistants, internal Q&A bots, documentation search.

## Problem statement

The agent answers questions grounded in a corpus (docs, KB articles, policies). Hallucination is the cardinal sin; "I don't know" is a valid answer. Quality is dominated by retrieval, not reasoning.

## System diagram

```mermaid
flowchart LR
    User[User] --> Guard1[Input guardrail]
    Guard1 --> Rew[Query rewriter]
    Rew --> Retr[Retriever]
    Retr --> Index[(Vector DB + BM25)]
    Retr --> Rerank[Re-ranker]
    Rerank --> LLM[LLM with grounded context]
    LLM --> Cite[Citation validator]
    Cite --> Guard2[Output guardrail]
    Guard2 --> Resp[Response with citations]
    Index <-.refresh.-> Pipeline[Indexing pipeline]
    classDef k fill:#0e1116,stroke:#3b82f6,color:#fff,rx:6,ry:6;
    class Guard1,Rew,Retr,Index,Rerank,LLM,Cite,Guard2,Pipeline k
```

## Telemetry plan

Standard agent spans, plus emphasis on `retrieval` spans:

- `retrieval.index` — which index served this query.
- `retrieval.engine` — vector / hybrid / BM25.
- `retrieval.top_k` — configured top-K.
- `retrieval.hit_count` — actual returned.
- `retrieval.miss` — true if hit_count == 0.
- `retrieval.hit_ids` — bounded list of returned docs.
- `retrieval.rerank.applied` — whether re-rank ran.

A second span `retrieval.rerank` for the re-rank step itself.

Generation spans must include the retrieved doc IDs the model was given (`llm.context.doc_ids`).

## Monitoring & alerting plan

SLOs:
- Availability + latency: as in single-agent example.
- **Grounding rate**: ≥ 95% of answers use the retrieved context (LLM-judge or human spot check).
- **Miss rate**: < 5% of queries return zero useful documents.
- **Cite rate**: 100% of factual answers cite at least one document.

Alerts:
- `retrieval.miss` rate spike → index drift or query distribution shift.
- Cite rate < 100% sustained → prompt regression.
- Rerank latency > X → vector DB or reranker problem.
- Index size drop → pipeline regression.

Dashboards add:
- Per-document hit distribution (long-tail vs concentrated).
- Per-document grounding rate (which docs end up in the answer).
- Index freshness (oldest doc, last refresh).
- Rerank lift (with vs without).

## Optimization strategy

Order of leverage for RAG specifically:

1. **Re-ranker.** The biggest single quality lever; cheap to add.
2. **Top-K tuning.** Don't default to K=10.
3. **Hybrid search.** Recovers tail-recall.
4. **Chunking.** Re-chunk with smarter boundaries.
5. **Index hygiene.** Dedupe, prune, re-embed.
6. **Query rewriting.** HyDE, decomposition.
7. **Embeddings.** Last lever — disruptive to switch.

See [`../../improve/playbooks/rag-optimization.md`](../../improve/playbooks/rag-optimization.md).

## Reliability strategy

Mandatory:
- Standard timeouts and cost ceilings.
- **Refuse on no-grounding.** If retrieval misses, the agent says "I don't know" — never hallucinates.
- **Cite-or-refuse prompting.** Force citation in the response; reject if absent.
- **Faithfulness check.** A small judge model verifies that claims are present in retrieved docs.
- **Stale-doc detection.** A document past its review-by date is excluded or flagged.

Recommended:
- Retrieval cache for common queries.
- Multiple indices for redundancy / per-tenant isolation.
- A/B retrieval pipelines for safe iteration.

## Reference platforms

- Vector DBs: Pinecone, Weaviate, Qdrant, pgvector, OpenSearch.
- Rerankers: Cohere Rerank, BGE rerankers.
- Frameworks: LlamaIndex, LangChain RAG, Haystack.
- Eval: [`arize-phoenix/`](../../platform/arize-phoenix/), [`langfuse/`](../../platform/langfuse/), Ragas.

## Common pitfalls

- No re-ranker.
- K=10 by default; never measured.
- Grounding rate not measured → hallucination undetected.
- Stale documents pollute answers → trust erodes.
- Index drift after a doc deletion → answers cite removed sources.
