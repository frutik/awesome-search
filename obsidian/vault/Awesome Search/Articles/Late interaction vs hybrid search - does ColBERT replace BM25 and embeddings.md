---
title: "Late interaction vs hybrid search: does ColBERT replace BM25 + embeddings?"
type: article
tags: [article, late-interaction, hybrid-search, e-commerce, experiment, benchmark]
source: "https://infersense-labs.ai/blog/late-interaction-vs-hybrid-search/"
author:
  - "[[Monadhika Sharma]]"
published: 2026-12-17
created: 2026-12-21
concepts:
  - "[[Late Interaction]]"
  - "[[ColBERT]]"
  - "[[Hybrid Search]]"
  - "[[BM25]]"
  - "[[Bi-Encoder]]"
  - "[[Reciprocal Rank Fusion]]"
  - "[[Linear Score Combination]]"
  - "[[Learning to Rank]]"
  - "[[Reranking]]"
  - "[[PLAID]]"
  - "[[NDCG]]"
  - "[[Query Types]]"
  - "[[Statistical Significance in Search Evaluation]]"
topics:
  - "[[E-commerce Search]]"
  - "[[Interaction Paradigms]]"
companies:
  - "[[LightOn AI]]"
datasets:
  - "[[WANDS Dataset]]"
---

# Late interaction vs hybrid search: does ColBERT replace BM25 + embeddings?

**Source:** https://infersense-labs.ai/blog/late-interaction-vs-hybrid-search/
**Author:** [[Monadhika Sharma]] · 2026-12-17
**Code and results:** https://github.com/monadhika/hybrid-search-benchmark

## Summary

A benchmark on [[WANDS Dataset|WANDS]] asking whether one [[Late Interaction|late-interaction]] model can stand in for a [[Hybrid Search|hybrid]] of [[BM25]] plus a single-vector embedding. On average, an off-the-shelf [[ColBERT]] model alone ties the usual RRF hybrid, and adding BM25 to it gains nothing. A well-built hybrid still wins, mostly on attribute queries, and the best score comes from blending all three signals. The author's summary: late interaction replaces your second retriever, not your hybrid design.

## Setup

- **Data:** WANDS: 42,994 products, 480 queries, about 233,000 human labels (Exact, Partial, Irrelevant). Unlabelled products count as irrelevant.
- **Late-interaction model:** `lightonai/GTE-ModernColBERT-v1` from [[LightOn AI]], via PyLate, no fine-tuning, scored with exact MaxSim against every product, with no [[PLAID]] approximate index.
- **Single-vector model:** `BAAI/bge-base-en-v1.5` ([[Bi-Encoder]]).
- **Product text:** name, class, category path and description, cut at 256 tokens for both models.
- **Metric:** [[NDCG|nDCG@10]] (Exact = 2, Partial = 1), ×100. Fusion weights and the learned ranker are tuned on four folds and tested on the fifth; differences carry paired bootstrap 95% intervals ([[Statistical Significance in Search Evaluation]]).

## Results

| Setup | nDCG@10 |
|---|---|
| BM25 only | 68.9 |
| bge-base only | 71.2 |
| ColBERT only | 73.5 |
| BM25 + bge, [[Reciprocal Rank Fusion\|RRF]] | 73.6 |
| BM25 + bge, single-pass weighted blend | 74.1 |
| BM25 + bge, learned ranker | 74.8 |
| BM25 + bge + ColBERT, single-pass blend | 74.9 |

- **One ColBERT model ties the RRF hybrid.** ColBERT vs bge +2.3 (1.1 to 3.5); vs BM25 +4.6 (3.0 to 6.2); vs the RRF hybrid −0.2 (−1.4 to 1.0).
- **Adding BM25 to ColBERT adds nothing on average.** Single-pass +0.1 (−0.5 to 0.8), RRF −0.3 (−1.3 to 0.7). 54% of ColBERT's top 100 overlaps BM25's top 100, against 44% for bge. On 239 queries where BM25's first result is an Exact match, ColBERT keeps it at #1 on 74, bge on 58, but ColBERT still pushes it out of the top 10 on 90 of them. The author still advises keeping keyword matching for identifiers and model numbers, which WANDS has few of.
- **A tuned hybrid still wins, mostly on attributes.** ColBERT trails the single-pass hybrid by 0.6 (−1.7 to 0.5) and the learned ranker by 1.3. By [[Query Types|query type]]:

| Query type (n) | bge | ColBERT | BM25 + bge single-pass |
|---|---|---|---|
| Named products and brands (121) | 79.0 | 82.2 | 82.6 |
| Numbers and sizes (44) | 67.1 | 72.1 | 71.0 |
| Short, 1–2 words (132) | 77.5 | 78.8 | 79.0 |
| Long, 5+ words (80) | 69.4 | 71.3 | 71.8 |
| Attributes: colour, material, size (144) | 64.5 | 64.9 | 67.4 |

  On attribute queries ColBERT is 2.4 behind the hybrid (−4.9 to −0.1): a product described as "charcoal" or "slate" has no "gray" token, and colour is one token among many in a long description. Single queries swing both ways — *dark gray dresser* 72 vs 8 for bge, *nectar queen mattress* 57 vs 93.
- **All three signals together score best.** The blend (weights about 0.2 BM25, 0.4 bge, 0.4 ColBERT, stable across folds) beats BM25 + bge single-pass by +0.8 (0.1 to 1.5) and BM25 + ColBERT by +1.3 (0.5 to 2.0). Using ColBERT as a [[Reranking|reranker]] over BM25 + bge candidates gave only 73.7: it works better as one more score than as the final judge.

## Cost

ColBERT stores about 111 vectors per product, 4.78 million in all. Uncompressed fp16, that is 1,166 MB against 63 MB for single vectors (about 18×). ColBERTv2-style residual compression (20 or 36 bytes per token vector) would bring it to an estimated 91–164 MB (1.5–2.6×), before index overhead. Encoding took about 6 minutes against 3 on an M3 Max laptop. The author treats the operational cost of running and updating a less common index as the bigger obstacle than storage.

## Recommendations

- **Keyword search only:** try late interaction before adding a separate vector retriever.
- **Already running a good hybrid:** add late interaction as a third score, not a replacement, and expect a small gain.
- **Attribute-heavy queries:** give attributes their own fields (structured filters or per-field embeddings) and let a ranker trained on your data decide which attributes matter.
- **Always:** slice evaluation by query type, since the average hides a 2.4-point loss on about 30% of queries.

## Limits

The numbers are the author's own runs. One dataset and one off-the-shelf late-interaction model; a fine-tuned ColBERT or bi-encoder could do better. Only the hybrids get tuned fusion weights or a learned ranker, and that ranker uses a handful of features and no engagement data. Unlabelled products count as irrelevant, which can understate newer models ([[Unjudged Documents]]). WANDS has almost no negation queries, per-field embeddings were not tested, and brute-force scoring says nothing about production latency. Per-query-type results carry no confidence intervals.

## References

- Multi-word Term Embeddings Improve Lexical Product Retrieval (ECNLP 2024): https://aclanthology.org/2024.ecnlp-1.12/
- Negative Data Mining for Contrastive Learning in Dense Retrieval at IKEA.com: https://arxiv.org/abs/2605.00353
- ColBERTv2: https://arxiv.org/abs/2112.01488
- PLAID: https://arxiv.org/abs/2205.09707
- WANDS: https://github.com/wayfair/WANDS

## Related Concepts

- [[Late Interaction]] · [[ColBERT]] — the model under test
- [[Hybrid Search]] · [[Reciprocal Rank Fusion]] · [[Linear Score Combination]] · [[Learning to Rank]] — the designs it is compared against
- [[Bi-Encoder]] · [[BM25]] — the two retrievers a hybrid usually combines
- [[Query Types]] — where the average hides the attribute-query loss
- [[Unjudged Documents]] — the label-coverage caveat

## Related Notes

- [[WANDS Dataset]] — the corpus
- [[LightOn AI]] — GTE-ModernColBERT and PyLate
- [[Improving Zero-Shot Ranking with Vespa Hybrid Search - part two]] — a distilled ColBERT that lost to BM25 alone yet still lifted a hybrid
- [[How to Tune Hybrid Search in Qdrant]] — fusion tuning on WANDS
- [[E-commerce Search]]

## People

- [[Monadhika Sharma]]
