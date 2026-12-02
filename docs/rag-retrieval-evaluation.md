# RAG Retrieval Evaluation

Comparison of three retrieval strategies (**semantic**, **keyword**, **hybrid**) across three chunking configurations, evaluated on 10 Amazon seller-returns questions.

> **Run dates:** 2026-11-21  
> **Embeddings:** Gemini `gemini-embedding-001` (768 dims, `RETRIEVAL_QUERY`)  
> **Vector store:** Neon (Postgres)  
> **Top-K:** 3  
> **Corpus:** 3 source documents  
> `amazon_fba_return_policy`, `amazon_process_return_requests`, `amazon_seller_fulfilled_returns`

---

## Metrics

| Metric | Meaning |
|---|---|
| **P@k** | Precision at k: fraction of the top-k results that are expected (relevant) chunks |
| **R@k** | Recall at k: fraction of expected chunks found in the top-k |
| **RR** | Reciprocal rank: `1 / rank` of the first relevant chunk (1.0 = first result, 0 = not found) |
| **MRR** | Mean of RR across all questions |
| **Latency** | Wall-clock time per query (includes query embedding for semantic and hybrid) |

---

## Configurations Tested

| Config | Chunk size | Overlap | Total chunks | Chunks per source (max index) |
|---|---:|---:|---:|---|
| **A** | 500 | 75 | 7 | FBA: 3, Process: 3, Seller-fulfilled: 1 |
| **B** | 300 | 50 | 12 | FBA: 6, Process: 4, Seller-fulfilled: 2 |
| **C** | 800 | 100 | 5 | FBA: 2, Process: 2, Seller-fulfilled: 1 |

---

## Aggregate Results

### Config A: `chunk_size=500, overlap=75` (7 chunks)

| Strategy | Mean P@3 | Mean R@3 | MRR | Mean latency (ms) |
|---|---:|---:|---:|---:|
| Semantic | 0.433 | **1.000** | 0.833 | 6,603 |
| Keyword | 0.400 | 0.900 | 0.783 | **5,653** |
| Hybrid | **0.433** | **1.000** | **0.883** | 12,547 |

### Config B: `chunk_size=300, overlap=50` (12 chunks)

| Strategy | Mean P@k | Mean R@k | MRR | Mean latency (ms) |
|---|---:|---:|---:|---:|
| Semantic | 0.300 | 0.583 | 0.733 | 6,587 |
| Keyword | 0.300 | 0.567 | 0.733 | **5,679** |
| Hybrid | 0.300 | 0.583 | 0.700 | 12,349 |

### Config C: `chunk_size=800, overlap=100` (5 chunks)

| Strategy | Mean P@k | Mean R@k | MRR | Mean latency (ms) |
|---|---:|---:|---:|---:|
| Semantic | 0.367 | 0.867 | 0.750 | 6,526 |
| Keyword | 0.400 | 0.950 | **0.883** | **5,823** |
| Hybrid | **0.433** | **1.000** | 0.850 | 12,489 |

### Side-by-side: best strategy per config

| Config | Best by recall | Best by MRR | Notes |
|---|---|---|---|
| **A** (500/75) | Semantic, Hybrid (1.000) | **Hybrid (0.883)** | Best overall balance |
| **B** (300/50) | Semantic, Hybrid (0.583) | Semantic, Keyword (0.733) | Weakest config across the board |
| **C** (800/100) | **Hybrid (1.000)** | Keyword (0.883) | Strong, but corpus is only 5 chunks |

---

## Per-Question Results

Values are `R@k / RR`. A value of `0 / 0` means no expected chunk was retrieved.

### Config A (500/75)

| # | Question | Semantic | Keyword | Hybrid |
|---|---|:---:|:---:|:---:|
| 1 | How long does a customer have to return an item? | 1.00 / 1.00 | 1.00 / 1.00 | 1.00 / 1.00 |
| 2 | What makes a returned unit unsellable? | 1.00 / 1.00 | 1.00 / 1.00 | 1.00 / 1.00 |
| 3 | When does Amazon reimburse sellers for returned items? | 1.00 / 0.50 | 1.00 / 0.33 | 1.00 / 0.50 |
| 4 | How do I issue a refund to a customer? | 1.00 / 1.00 | **0.00 / 0.00** | 1.00 / 1.00 |
| 5 | What is an RMA number and when is it used? | 1.00 / 1.00 | 1.00 / 1.00 | 1.00 / 1.00 |
| 6 | How do I close a return request? | 1.00 / 1.00 | 1.00 / 1.00 | 1.00 / 1.00 |
| 7 | How do I contact a buyer about a return? | 1.00 / 0.33 | 1.00 / 1.00 | 1.00 / 1.00 |
| 8 | Are return labels prepaid for seller-fulfilled returns? | 1.00 / 1.00 | 1.00 / 1.00 | 1.00 / 1.00 |
| 9 | How quickly must I respond to a return request? | 1.00 / 1.00 | 1.00 / 1.00 | 1.00 / 1.00 |
| 10 | How are FBA order returns handled? | 1.00 / 0.50 | 1.00 / 0.50 | 1.00 / 0.33 |

### Config B (300/50)

| # | Question | Semantic | Keyword | Hybrid |
|---|---|:---:|:---:|:---:|
| 1 | How long does a customer have to return an item? | 0.50 / 1.00 | 0.50 / 1.00 | 0.50 / 1.00 |
| 2 | What makes a returned unit unsellable? | 1.00 / 1.00 | 0.50 / 0.33 | 1.00 / 0.50 |
| 3 | When does Amazon reimburse sellers for returned items? | 1.00 / 1.00 | 1.00 / 1.00 | 1.00 / 1.00 |
| 4 | How do I issue a refund to a customer? | 0.33 / 1.00 | 0.67 / 1.00 | 0.33 / 1.00 |
| 5 | What is an RMA number and when is it used? | 1.00 / 1.00 | 1.00 / 1.00 | 1.00 / 1.00 |
| 6 | How do I close a return request? | **0.00 / 0.00** | **0.00 / 0.00** | **0.00 / 0.00** |
| 7 | How do I contact a buyer about a return? | 0.50 / 0.33 | 0.50 / 1.00 | 0.50 / 1.00 |
| 8 | Are return labels prepaid for seller-fulfilled returns? | **0.00 / 0.00** | **0.00 / 0.00** | **0.00 / 0.00** |
| 9 | How quickly must I respond to a return request? | 1.00 / 1.00 | 1.00 / 1.00 | 1.00 / 1.00 |
| 10 | How are FBA order returns handled? | 0.50 / 1.00 | 0.50 / 1.00 | 0.50 / 0.50 |

### Config C (800/100)

| # | Question | Semantic | Keyword | Hybrid |
|---|---|:---:|:---:|:---:|
| 1 | How long does a customer have to return an item? | 1.00 / 1.00 | 1.00 / 1.00 | 1.00 / 1.00 |
| 2 | What makes a returned unit unsellable? | 1.00 / 1.00 | 1.00 / 1.00 | 1.00 / 1.00 |
| 3 | When does Amazon reimburse sellers for returned items? | 1.00 / 1.00 | 1.00 / 1.00 | 1.00 / 1.00 |
| 4 | How do I issue a refund to a customer? | 0.67 / 1.00 | 1.00 / 1.00 | 1.00 / 1.00 |
| 5 | What is an RMA number and when is it used? | 1.00 / 1.00 | 1.00 / 1.00 | 1.00 / 1.00 |
| 6 | How do I close a return request? | **0.00 / 0.00** | 1.00 / 0.50 | 1.00 / 0.50 |
| 7 | How do I contact a buyer about a return? | 1.00 / 0.50 | 1.00 / 1.00 | 1.00 / 1.00 |
| 8 | Are return labels prepaid for seller-fulfilled returns? | 1.00 / 0.50 | 1.00 / 0.33 | 1.00 / 0.50 |
| 9 | How quickly must I respond to a return request? | 1.00 / 0.50 | 1.00 / 1.00 | 1.00 / 0.50 |
| 10 | How are FBA order returns handled? | 1.00 / 1.00 | 0.50 / 1.00 | 1.00 / 1.00 |

---

## Latency

| Strategy | Typical latency | Breakdown |
|---|---:|---|
| Keyword | ~5.6 – 5.9 s | DB query only |
| Semantic | ~6.5 s | ~0.5 – 0.9 s Gemini embedding + ~5.5 – 6.0 s DB query |
| Hybrid | ~12.3 – 12.5 s | Embedding + semantic query + keyword query, run **sequentially** |

Latency is essentially identical across all three chunking configs (5, 7, and 12 chunks). That means the ~5.7 s per database query is **not** driven by corpus size or chunking, so it points to connection, network, or cold-start overhead with Neon rather than query cost.

---

## Observations

### Chunking

1. **Config A (500/75) is the best-performing config**: perfect recall and the highest MRR (0.883) with hybrid search.
2. **Config B (300/50) is clearly the weakest.** Smaller chunks split related content apart, so recall drops to ~0.58 and two questions (Q6, Q8) fail on every strategy.
3. **Config C (800/100) performs well but is hard to trust.** With only 5 chunks in total, a top-3 retrieval returns 60% of the entire corpus, so high recall is partly guaranteed.

### Strategies

4. **Hybrid is the most robust.** It reaches recall of 1.000 in two of three configs and was never the worst strategy on recall.
5. **Keyword search has brittle failures.** In Config A it missed Q4 entirely (refund question), and in Config C it returned only 2 results for Q5 and for part of the hybrid runs, suggesting strict term matching.
6. **Semantic search is weaker on short or ambiguous queries.** It ranked the correct chunk 2nd or 3rd on several questions (A: Q3, Q7, Q10; C: Q7, Q8, Q9) and missed Q6 entirely in Config C.
7. **Hybrid costs ~2x the latency** of either single strategy because the two searches run one after the other.

### Reading P@k correctly

8. **Precision looks low mostly by construction.** With top-k = 3 and a single expected chunk, the maximum possible P@3 is **0.333**. Most questions have 1 expected chunk, so mean P@k values of 0.30 to 0.43 are close to the ceiling. **Recall and MRR are the more informative metrics here.**

### Ground-truth quality

9. **Some expected labels look questionable and are worth reviewing.**
   - *Q8* ("Are return labels prepaid for seller-fulfilled returns?") expects a chunk from `amazon_process_return_requests` in Configs B and C, while `amazon_seller_fulfilled_returns` is retrieved first by every strategy.
   - *Q6* ("How do I close a return request?") expects `amazon_fba_return_policy`, while the retrieved chunks all come from `amazon_process_return_requests`.
   - *Q10* ("How are FBA order returns handled?") expects `amazon_seller_fulfilled_returns` in Config A.
   - Because expected chunk IDs also change with each chunking config, **scores across configs are not strictly apples-to-apples.**

---
