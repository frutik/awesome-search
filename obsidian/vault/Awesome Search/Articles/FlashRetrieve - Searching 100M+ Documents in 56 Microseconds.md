---
title: "FlashRetrieve: Searching 100M+ Documents in 56 Microseconds"
type: article
tags: [article, sparse-retrieval, gpu, efficiency, dynamic-pruning, bm25, splade]
source: "https://retrieval.blog/flash-retr/"
author:
  - "[[Sean MacAvaney]]"
  - "Maik Fröbe"
  - "Ferdinand Schlatt"
  - "Antonio Mallia"
  - "Benno Stein"
  - "[[Nicola Tonellotto]]"
published: 2026-12-10
created: 2026-12-13
concepts:
  - "[[Block-Max WAND]]"
  - "[[WAND]]"
  - "[[BM25]]"
  - "[[SPLADE]]"
  - "[[Sparse Vector Retrieval]]"
  - "[[Learned Sparse Retrieval]]"
  - "[[Agentic Query Workload]]"
topics:
  - "[[Extreme Search Systems]]"
tools:
  - "[[FlashRetrieve]]"
datasets:
  - "[[MS MARCO]]"
---

# FlashRetrieve: Searching 100M+ Documents in 56 Microseconds

**Authors:** [[Sean MacAvaney]] (University of Glasgow), Maik Fröbe (Bauhaus-Universität Weimar), Ferdinand Schlatt (Seltz), Antonio Mallia (Seltz), Benno Stein (Bauhaus-Universität Weimar), [[Nicola Tonellotto]] (University of Pisa)
**Source:** https://retrieval.blog/flash-retr/
**Published:** 2026-12-10
**Paper:** [FlashRetrieve: Ultrafast and High-Throughput Sparse Retrieval using GPU Acceleration](https://arxiv.org/abs/2612.04332) (arXiv 2612.04332)
**Code:** https://github.com/seanmacavaney/flash-retr · [PyPI `flash_retr`](https://pypi.org/project/flash-retr/)

## Summary

The announcement post for [[FlashRetrieve]], an engine for **exact top-k retrieval over sparse
vectors** — [[BM25]] and [[SPLADE]] — that runs on a GPU. The argument: GPUs transformed dense
retrieval, but [[Sparse Vector Retrieval|sparse retrieval]] stayed on the CPU, where decades of
dynamic-pruning work (MaxScore, [[Block-Max WAND]], BMP) skip documents that cannot reach the
top-k without changing the result. FlashRetrieve brings block-based pruning to the GPU.

Headline: **56 µs average BM25 latency over 134M MS MARCO v2 passages** on one RTX PRO 6000,
against **4,121 µs** for PISA's MaxScore — a 73× gap. With batching it passes 30,000 queries per
second on that collection, and 200k queries per second on the 9M-document MS MARCO v1.

## Why earlier GPU engines didn't stick

- The first GPU retrieval engines (2008, 2009) copied posting lists into GPU memory and found that
  brute-force scoring beat cleverer strategies.
- A 2017 GPU port of Block-Max WAND was held back by moving postings in and out of GPU memory.
- SPARe and GPUSparse keep the whole index on the GPU, but score every posting and hold the
  scores in global memory.

What changed, per the authors: a single RTX PRO 6000 carries 96 GB — enough for every BM25
posting over 100M+ documents — GPUs now have more shared memory, and block-based pruning in the
style of BMP branches far less than Block-Max WAND, which suits GPU execution.

## How it works

The index is a block-max inverted index: each term maps to its document list plus a per-block
maximum, with blocks of 64 documents. Query processing runs in two stages:

1. **Block upper bounds.** Per-block term maxima are combined with the query weights to give an
   upper bound for every block, computed in parallel.
2. **Scoring in priority order.** GPU thread blocks take the highest-bound remaining block,
   accumulate scores in shared memory, and write out only documents that beat the current
   threshold. Scored blocks feed a histogram that raises a global threshold — a safe lower bound on
   the k-th best score.

Once the next block's bound falls below the threshold, every remaining block is skipped
unscored. The result is exact, not approximate. Avoiding writes to global memory is the main
departure from SPARe and GPUSparse.

## Results

Evaluated on [[MS MARCO]] dev (8.8M documents) with BM25 and SPLADE-v3, against two GPU exact
engines (SPARe, GPUSparse), two CPU exact engines (PISA with two algorithms, and BMP) and two
approximate ones (approximate BMP, SEISMIC). The authors report FlashRetrieve on a single PRO 6000
ahead of every baseline on mean latency, P99 latency and throughput.

**Scaling.** Because the threshold rises as blocks are scored, a larger share of blocks becomes
non-competitive on bigger collections, so the method scales well with corpus size. The limit is
GPU memory; postings can be offloaded to host memory, which is slower but, the authors say, still
competitive.

## Index size

| Index | Bytes per document |
|---|---|
| FlashRetrieve, BM25 | 213 |
| FlashRetrieve, SPLADE-v3 | 859 |
| Dense, Qwen3-Embedding-0.6B (float16) | 2,048 |
| [[Late Interaction]], ColBERTv2 (2-bit compressed) | 2,433 |
| Dense, Qwen3-Embedding-8B (float16) | 8,192 |

A sparse index stays several times smaller per document than a small dense model's vectors.

## Why it matters here

The post ties its motivation to [[Agentic Query Workload|agents issuing many more queries]] than
human users, where raw per-query cost and throughput dominate. It is a counterpoint to
[[The Scaling Dimensions of Keyword Search]], which found CPU [[Block-Max WAND]] losing its
pruning advantage on long agent queries: FlashRetrieve keeps the block-max idea but changes the
traversal order and the hardware.

## Try it

Prebuilt indexes are published on the Hugging Face Hub as PyTerrier artifacts (e.g.
`macavaney/msmarco-passage.splade-v3.flash`), loaded with `pt.Artifact.from_hf(...)` after
`pip install flash_retr`; queries need a `query_toks` column, for example from a SPLADE query
encoder piped into the retriever.

## Related Concepts

- [[Block-Max WAND]] · [[WAND]] — the CPU dynamic-pruning lineage FlashRetrieve moves to the GPU
- [[Sparse Vector Retrieval]] · [[Learned Sparse Retrieval]] — the retrieval family
- [[BM25]] · [[SPLADE]] — the two scoring models evaluated
- [[Agentic Query Workload]] — the motivation for high-throughput retrieval
- [[Late Interaction]] — comparison point on index size

## Related Notes

- [[FlashRetrieve]] — the tool
- [[MS MARCO]] — evaluation collections (v1 and v2)
- [[Extreme Search Systems]] — query-rate and cost-efficiency dimensions
- [[The Scaling Dimensions of Keyword Search]] — CPU-side view of the same pruning problem

## People

- [[Sean MacAvaney]]
- [[Nicola Tonellotto]]
