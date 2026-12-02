# Day 3: Search Method Evaluation Report

Comparison of **semantic search** and **keyword search** on a 30-document customer-support dataset.

---

## Objective

Evaluate and compare the semantic search and keyword search implementations on accuracy and latency.

## Technology Stack

| Component | Technology |
|---|---|
| Embedding model | Gemini `gemini-embedding-001` |
| Embedding dimensions | 768 |
| Database | Neon PostgreSQL with `pgvector` |
| Keyword search | PostgreSQL full-text search |

## Dataset

- **30** sample documents
- **10** categories

## Methodology

- Ran **10 evaluation queries** against both methods.
- Returned the **top 3** results per method per query.
- **Top-1 accuracy:** the expected category matches the category of the top-1 result.
- **Top-3 accuracy:** the expected category appears among the categories of the top-3 results.
- Similarity scores and keyword ranks are **not compared numerically**, because the two scoring systems differ.

---

## Summary Metrics

| Metric | Semantic Search | Keyword Search |
|---|:---:|:---:|
| **Top-1 Accuracy** | **100.0%** (10/10) | 80.0% (8/10) |
| **Top-3 Accuracy** | **100.0%** (10/10) | 90.0% (9/10) |
| **Average Latency** | 6,640.52 ms | **5,745.22 ms** |

**Takeaway:** Semantic search was more accurate on every metric. Keyword search was about 0.9 s faster per query.

---

## Results by Query

| # | Expected Category | Semantic Top-1 | Keyword Top-1 | Semantic Latency (ms) | Keyword Latency (ms) |
|--:|---|:---:|:---:|--:|--:|
| 1 | `order_tracking` | ✅ | ❌ `cancellations` | 8,224.61 | 5,846.99 |
| 2 | `delivery_delays` | ✅ | ✅ | 6,044.20 | 5,521.44 |
| 3 | `returns_refunds` | ✅ | ✅ | 6,629.57 | 5,794.23 |
| 4 | `cancellations` | ✅ | ✅ | 6,560.13 | 5,814.47 |
| 5 | `payment_failures` | ✅ | ✅ | 6,325.07 | 5,641.99 |
| 6 | `damaged_products` | ✅ | ✅ | 6,697.79 | 5,788.90 |
| 7 | `account_login_issues` | ✅ | ✅ | 6,735.09 | 5,928.85 |
| 8 | `shipping_charges` | ✅ | ✅ | 6,481.60 | 5,566.06 |
| 9 | `exchanges` | ✅ | ❌ `shipping_charges` | 6,244.02 | 5,700.48 |
| 10 | `customer_support` | ✅ | ✅ | 6,463.10 | 5,848.79 |

### Top-3 categories returned (as logged)

Cells in the source log were truncated with `…`; they are kept as logged.

| # | Expected | Semantic Top-3 | Keyword Top-3 | Expected in Keyword Top-3? |
|--:|---|---|---|:---:|
| 1 | `order_tracking` | order_tracking, order_tracking, deliver… | cancellations, shipping_charges, accoun… | ❌ |
| 2 | `delivery_delays` | delivery_delays, delivery_delays, deliv… | delivery_delays, delivery_delays, order… | ✅ |
| 3 | `returns_refunds` | returns_refunds, returns_refunds, excha… | returns_refunds, damaged_products, retu… | ✅ |
| 4 | `cancellations` | cancellations, cancellations, exchanges | cancellations, damaged_products, order_… | ✅ |
| 5 | `payment_failures` | payment_failures, payment_failures, shi… | payment_failures, shipping_charges, pay… | ✅ |
| 6 | `damaged_products` | damaged_products, damaged_products, ret… | damaged_products, damaged_products, ret… | ✅ |
| 7 | `account_login_issues` | account_login_issues, account_login_iss… | account_login_issues, exchanges, delive… | ✅ |
| 8 | `shipping_charges` | shipping_charges, shipping_charges, shi… | shipping_charges, shipping_charges, dam… | ✅ |
| 9 | `exchanges` | exchanges, exchanges, shipping_charges | shipping_charges, cancellations, exchan… | ✅ (rank 3) |
| 10 | `customer_support` | customer_support, customer_support, dam… | customer_support, customer_support, dam… | ✅ |

---

## Real-World Query Comparison

**Query:** *"My product was disintegrated and I need my money back"*

This query uses unusual wording ("disintegrated") and expresses intent (a refund) rather than naming a category.

| | Semantic Search | Keyword Search |
|---|---|---|
| **Categories retrieved** | `damaged_products`, `returns_refunds` | `cancellations`, `exchanges`, `customer_support`, `order_tracking` |
| **Top similarity** | 0.7740 | n/a (rank-based) |
| **Relevance** | Connected product damage with refund intent | Matched individual terms, not overall intent |

**Observation:** Semantic search handled unusual wording and contextual meaning better than PostgreSQL full-text keyword search in this example.

---

## Observations

### Where semantic search wins

- Perfect top-1 and top-3 accuracy (10/10).
- Handles paraphrases and unusual vocabulary, as in the "disintegrated" example.
- Failures in keyword search (Q1 and Q9) were cases where related categories share vocabulary, such as `order_tracking` versus `cancellations` and `exchanges` versus `shipping_charges`.

### Where keyword search holds up

- Strong when the query contains the exact terms used in the documents (8/10 top-1).
- Consistently lower latency, though only by about 0.9 s.
- Recovered the expected category at rank 3 for Q9, so it missed top-1 but not top-3 there.

### Latency

- The gap of roughly 0.9 s is consistent with the cost of the **Gemini embedding call** that semantic search needs and keyword search does not.
- Both methods sit at roughly 5.5 to 6.0 s, which suggests a large fixed cost per query (likely database connection or network overhead) rather than search work.
- Q1 semantic latency (8,224.61 ms) is an outlier, about 1.5 s above the other semantic queries.

---