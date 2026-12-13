---
title: "FlashRetrieve"
type: tool
aliases: ["flash-retr", "flash_retr", "Flash Retrieve"]
tags: [tool, sparse-retrieval, gpu, efficiency, dynamic-pruning, open-source]
website: "https://pypi.org/project/flash-retr/"
repo: "https://github.com/seanmacavaney/flash-retr"
created: 2026-12-13
---

# FlashRetrieve

A GPU engine for **exact top-k retrieval over sparse vectors** — [[BM25]] and [[SPLADE]] — from
[[Sean MacAvaney]], Maik Fröbe, Ferdinand Schlatt, Antonio Mallia, Benno Stein and
[[Nicola Tonellotto]] (University of Glasgow, Bauhaus-Universität Weimar, Seltz, University of Pisa).
It moves block-based dynamic pruning, the family of [[Block-Max WAND]] and BMP, from the CPU to the
GPU.

- Repo: https://github.com/seanmacavaney/flash-retr
- Package: https://pypi.org/project/flash-retr/ (`pip install flash_retr`)
- Paper: [FlashRetrieve: Ultrafast and High-Throughput Sparse Retrieval using GPU Acceleration](https://arxiv.org/abs/2612.04332) (arXiv 2612.04332, 2026)
- Prebuilt indexes: [Hugging Face Hub, PyTerrier artifacts](https://huggingface.co/datasets?other=pyterrier-artifact.sparse_index.flash)

---

## How it works

- **Index:** a block-max inverted index, blocks of 64 documents, each with per-term block maxima.
  About 213 bytes per document for BM25 and 859 for SPLADE-v3 on [[MS MARCO]].
- **Stage 1:** compute an upper bound for every block in parallel from block maxima and query
  weights.
- **Stage 2:** GPU thread blocks score blocks highest-bound first in shared memory, emit only
  documents above the threshold, and raise a global top-k threshold via a score histogram.
- **Termination:** blocks whose bound is below the threshold are never scored, so results stay
  exact.

## Reported performance

- 134M MS MARCO v2 passages, BM25, one RTX PRO 6000: **56 µs** mean latency vs 4,121 µs for PISA
  MaxScore (73×); over 30,000 QPS batched.
- MS MARCO v1 (9M documents): over 200k QPS.
- Ahead of SPARe, GPUSparse, PISA, BMP and SEISMIC on mean latency, P99 latency and throughput on
  MS MARCO dev, per the authors.
- Main limit is GPU memory; postings can be offloaded to host memory at some speed cost.

## Related Concepts

- [[Block-Max WAND]] · [[WAND]] — the CPU pruning lineage
- [[Sparse Vector Retrieval]] · [[Learned Sparse Retrieval]]
- [[BM25]] · [[SPLADE]] — supported scoring models
- [[Agentic Query Workload]] — the high-volume demand it targets

## Related Articles

- [[FlashRetrieve - Searching 100M+ Documents in 56 Microseconds]] — the announcement post

## People

- [[Sean MacAvaney]]
- [[Nicola Tonellotto]]
