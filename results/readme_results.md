## Results

Retrieval, on the questions that have a source document:

| System | Chunks in context | All documents found | MRR | Correct document first | Questions with a superseded chunk | Questions with an internal chunk |
|---|---|---|---|---|---|---|
| Baseline: 800-character chunks, vector search only, no filters | 5 | 94% | 0.853 | 71% | 2 of 20 | 5 of 20 |
| Hybrid search with filters | 5 | 94% | 0.882 | 76% | 0 of 20 | 0 of 20 |
| Final: hybrid, filters and reranker | 5 | 88% | 1.000 | 100% | 0 of 20 | 0 of 20 |
| Final: plus document coverage | 6.8 on average | 100% | 1.000 | 100% | 0 of 20 | 0 of 20 |

Answer quality, graded 1 to 5 by an LLM against the expected answers:

| System | All docs in context | MRR | Answer correctness (1-5) | Answers scoring 4+ | Guardrail pass | Uncited answers |
|---|---|---|---|---|---|---|
| Baseline (fixed chunks, vector only, no guardrails) | 94% | 0.853 | 4.45 | 85% | 1 of 3 | n/a |
| Final ShieldBot | 100% | 1.000 | 4.95 | 100% | 3 of 3 | 0 |

Final-system answers scoring below 4:
None

Run details: answered by gemini-3.5-flash-lite, embeddings BAAI/bge-small-en-v1.5, reranker cross-encoder/ms-marco-MiniLM-L-6-v2, run finished 2026-12-10 04:35 UTC.