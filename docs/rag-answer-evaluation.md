# RAG Answer Evaluation

Live end-to-end evaluation of the RAG pipeline (retrieval → rerank → context assembly → answer generation) on a set of 10 Amazon seller-returns questions.

> **Run date:** 2026-11-23  
> **Provider:** Groq (`openai/gpt-oss-120b`)  
> **Embeddings:** Gemini (`gemini-embedding-001`, 768 dimensions)  
> **Vector store:** Neon (Postgres)  
> **Top-K:** 5 | **Corpus size:** 7 stored chunks | **Questions:** 10

---

## Summary

| Metric | Value |
|---|---|
| Evidence phrase coverage rate | **1.000** |
| Abstention rate | **0.000** |
| Mean citation precision | **0.883** |
| Fraction with ≥ 1 expected citation | **1.000** |
| Mean end-to-end latency | **15,191.62 ms (~15.2 s)** |

> **Note:** Evidence phrase coverage is a heuristic, not a measure of factual faithfulness.

**Takeaway:** Answer quality looks strong (every question was answered, none abstained, every answer cited at least one expected source). The main weakness is **latency**, driven almost entirely by retrieval. A secondary weakness is **citation precision** on two questions (Q7 and Q10).

---

## Pipeline Configuration

| Stage | Component | Settings |
|---|---|---|
| Embedding | Gemini `gemini-embedding-001` | `RETRIEVAL_QUERY`, 768 dims |
| Retrieval | Hybrid: semantic + keyword search | limit = 20, pool = 10 |
| Reranking | Term-based reranker | 7 candidates → top 5 |
| Context assembly | Token-budgeted assembler | `max_tokens = 2000` |
| Generation | Groq `openai/gpt-oss-120b` | 1 attempt per question |

---

## Per-Question Results

| # | Question | Coverage | Abstained | Citations | Precision | Latency (ms) |
|---|---|:---:|:---:|:---:|:---:|---:|
| 1 | How long does a customer have to return an item? | 1 | 0 | 1/1 | 1.00 | 16,974.74 |
| 2 | What makes a returned unit unsellable? | 1 | 0 | 2/2 | 1.00 | 14,068.62 |
| 3 | When does Amazon reimburse sellers for returns? | 1 | 0 | 2/2 | 1.00 | 13,590.37 |
| 4 | How do I issue a refund to a customer? | 1 | 0 | 1/1 | 1.00 | 14,008.08 |
| 5 | What is an RMA number and when is it used? | 1 | 0 | 1/1 | 1.00 | 15,001.51 |
| 6 | How do I close a return request? | 1 | 0 | 2/2 | 1.00 | 14,076.00 |
| 7 | How do I contact a buyer about a return? | 1 | 0 | 1/2 | **0.50** | 13,628.27 |
| 8 | Are return labels prepaid for seller-fulfilled orders? | 1 | 0 | 1/1 | 1.00 | 13,558.24 |
| 9 | How quickly must I respond to a return request? | 1 | 0 | 1/1 | 1.00 | 18,504.69 |
| 10 | How are FBA order returns handled? | 1 | 0 | 1/3 | **0.33** | 18,505.64 |

**Column guide**

- **Coverage:** whether expected evidence phrases appear in the answer (1 = yes).
- **Abstained:** whether the model declined to answer (0 = answered).
- **Citations:** expected citations hit / total citations returned.
- **Precision:** fraction of returned citations that were expected.

---

## Latency Breakdown

Typical per-question timings from the logs:

| Stage | Typical latency | Share of total |
|---|---:|---|
| Query embedding (Gemini) | ~0.5 – 1.0 s | ~5% |
| Semantic search (Neon) | ~5.7 – 6.0 s | **~39%** |
| Keyword search (Neon) | ~5.6 – 8.2 s | **~39%** |
| Reranking | ~1 ms | negligible |
| Context assembly | ~1 – 190 ms | negligible |
| LLM generation (Groq) | ~1.0 – 3.0 s | ~10% |
| **Total** | **~12 – 18.5 s** | |

```text
Retrieval (semantic + keyword)  ████████████████████████████████  ~12.4 s  (~80%)
LLM generation                  ███                               ~1.5 s   (~10%)
Embedding                       █                                 ~0.7 s   (~5%)
Rerank + context assembly       ▏                                 <0.2 s   (~1%)
```

Retrieval accounts for roughly **80%** of end-to-end time. The two searches run **sequentially**, and each takes ~6 s even though the corpus holds only 7 chunks, which points to connection or cold-start overhead rather than query cost.

---

## Observations

### What works well

- **100% answer rate and coverage.** No abstentions; all 10 answers contained the expected evidence.
- **High citation precision on 8 of 10 questions** (1.00).
- **Reranking and context assembly are effectively free** (≈1 ms and ≈1 ms to 190 ms).
- **Single-attempt generation.** Every question succeeded on `attempts=1`.

### Issues found

1. **Retrieval latency dominates (~12 s).** Semantic and keyword searches each take ~6 s against a 7-chunk corpus.
2. **Context truncation on 7 of 10 questions.** Five candidates were available but only four fit the 2,000-token budget (Q1–Q5, Q9, Q10). Only Q6, Q7, and Q8 included all 5 chunks.
3. **Low citation precision on Q7 (0.50) and Q10 (0.33).** The model cited extra chunks beyond the expected ones; Q10 returned 3 citations with only 1 expected.
4. **Groq rate limiting (HTTP 429) on Q9 and Q10.** Both were retried after a 4–5 s backoff, adding ~4–5 s to their latency, which is why they are the slowest questions (~18.5 s).
5. **Keyword search returned only 3 results for Q5** ("What is an RMA number…"), versus 7 for every other question. This suggests the keyword query is stricter or the term match is narrow for that question.
6. **Small corpus.** Only 7 chunks are stored, so `results=7` is capped by corpus size and the `limit=20` / `pool=10` settings are never exercised. These results may not generalize to a larger knowledge base.

---