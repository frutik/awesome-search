---
title: "Vector Quantization in Qdrant: Which Method to Use and What You Trade"
type: article
aliases: ["Qdrant Vector Quantization Guide", "Qdrant quantization guide"]
tags: [article, vector-quantization, qdrant, turboquant, binary-quantization, scalar-quantization, product-quantization, rescoring, benchmark, company-blog]
source: "https://qdrant.tech/articles/vector-quantization-guide/"
author:
  - "[[Ewa Szyszka]]"
published: 2026-11-04
created: 2026-12-13
company: "[[Qdrant]]"
concepts:
  - "[[Vector Quantization]]"
  - "[[Scalar Quantization]]"
  - "[[Binary Quantization]]"
  - "[[TurboQuant]]"
  - "[[Full-Precision Rescoring]]"
  - "[[HNSW]]"
topics:
  - "[[Vector Search Tradeoffs]]"
tools:
  - "[[Qdrant Vector DB]]"
datasets:
  - "[[BEIR]]"
---

# Vector Quantization in Qdrant: Which Method to Use and What You Trade

**Author:** [[Ewa Szyszka]] ([[Qdrant]])
**Source:** https://qdrant.tech/articles/vector-quantization-guide/
**Published:** 2026-11-04
**Benchmark code:** https://github.com/qdrant-labs/quantization-comparison-bench · [Colab notebook](https://colab.research.google.com/github/qdrant/examples/blob/Quantization-experiments/quantization-guide/quantization_guide.ipynb)

## Summary

A decision guide to the four [[Vector Quantization|quantization]] methods in
[[Qdrant Vector DB|Qdrant]] — scalar, binary, product and [[TurboQuant]] — backed by a benchmark on
four [[BEIR]] datasets with two embedding models. The headline recommendation: **start with 4-bit
TurboQuant** for cosine, dot-product or Euclidean distance, and fall back to scalar for Manhattan
distance or when 4-bit misses the recall target. In the author's runs the best methods kept
rescored recall within 0.01 of float32 [[HNSW]].

## Why quantize

A 1,536-dimensional float32 vector is 6 KB, so 100M of them need 614 GB before the HNSW graph,
payloads or replicas. Quantization shrinks the search copy 4× to 64×: at that scale int8 scalar
needs 154 GB, 4-bit TurboQuant or product x8 77 GB, and 1-bit binary 19 GB.

## The four methods

| Method | Compression | Notes |
|---|---|---|
| [[Scalar Quantization\|Scalar]] | 4× | One int8 per coordinate, integer SIMD scoring, no balanced-sign requirement, supports Manhattan. `quantile` clips outliers. Stops at 4×. |
| [[Binary Quantization\|Binary]] | 32× (1-bit); ~21× (1.5-bit); 16× (2-bit) | XOR + popcount scoring. Recall depends on sign balance across coordinates; usually needs rescoring and oversampling. `query_encoding` can keep queries at 8 or 4 bits while storage stays binary. |
| Product | x4 – x64 | Each sub-vector replaced by a one-byte id into a 256-centroid codebook. Lookup-table distances cost search time and codebook training adds indexing work; for when nothing else fits the RAM budget. |
| [[TurboQuant]] | 8× at 4 bits; 1, 1.5, 2, 4 and (since v1.20) 8 bits | Rotates the vector and rounds to a predefined codebook — no training. Manhattan takes a slower path. |

## Rescoring and oversampling

Search fetches `limit × oversampling` candidates from the compressed HNSW index, then
[[Full-Precision Rescoring|rescores them with float32 originals]] and returns the top `limit`.
Rescoring can only reorder what was retrieved. The example configuration pins a 4-bit TurboQuant
copy in RAM, keeps originals cold, and queries with `hnsw_ef=256`, `rescore=True`,
`oversampling=2.0` — offered as starting settings to compare on your own data.

## Benchmark

- **Data:** [[BEIR]] SciFact, NFCorpus, FiQA and Quora (5K to 523K documents).
- **Models:** Cohere embed-english-v3.0 (1,024-d) and BGE-small-en-v1.5 (384-d).
- **Metrics:** Recall@10 against exact float32 search; nDCG@10 against BEIR judgments.
- **Protocol:** Qdrant v1.20.0 on an 8-vCPU, 32 GiB VM; HNSW m=16, ef_construct=100; three builds
  per configuration; 50 dev queries for tuning, 150 held-out for reporting.

### Results

- **Rescoring matters most at 2 bits and below.** On Quora with Cohere, rescoring lifts 2-bit
  TurboQuant from 0.93 to 0.99 recall, 1-bit TurboQuant from 0.86 to 0.98, and 1-bit binary from
  0.79 to 0.94. Scalar, 4-bit TurboQuant and product x8 reach 0.99 with rescoring and 0.93–0.99
  without. Rescoring added at most 0.04 ms to server p95 on Quora.
- **At equal compression TurboQuant beats binary on recall**: at 32× on Quora, 0.98 vs 0.94 with
  Cohere and 0.94 vs 0.84 with BGE. Binary scores faster.
- **Lowest effort to 0.95 recall:** scalar and 4-bit TurboQuant met the target on all eight
  workloads at `hnsw_ef` 64, with 4-bit at half of scalar's memory. Binary without oversampling sat
  at 0.82; product needed `hnsw_ef` 512 and 3.6 ms against 1.2 ms for TurboQuant.
- **8-bit TurboQuant** on NFCorpus/BGE: 0.988 recall without rescoring vs 0.938 for 4-bit; both
  0.996 with rescoring and oversampling 2.

### Stated limitations

One idle machine; few sign-imbalance observations; originals larger than RAM not measured; one of
three FiQA/BGE builds with turbo4 originals returned zero recall.

## Validate on your own collection

Held-out queries, a float32 baseline, tuning rescoring, oversampling and `hnsw_ef` only as far as
needed, warm and cold latency, total process memory and index-build memory.

## Related Concepts

- [[Vector Quantization]] — the family
- [[TurboQuant]] · [[Scalar Quantization]] · [[Binary Quantization]] — the methods compared
- [[Full-Precision Rescoring]] — the recall-recovery step measured here
- [[HNSW]] — the index the quantized copy serves

## Related Articles

- [[TurboQuant in Qdrant]] — the method's introduction in Qdrant
- [[Qdrant 1.19 - Turbo4 Datatype and Memory Tiers]] — the storage datatypes and memory tiers used in the configuration
- [[Elasticsearch BBQ Optimized Scalar Quantization vs TurboQuant]] — the comparable Elasticsearch-side comparison

## Related Notes

- [[Vector Search Tradeoffs]] — Axis 2, bytes per vector
- [[Qdrant]] · [[Qdrant Vector DB]]
- [[BEIR]]

## People

- [[Ewa Szyszka]]
