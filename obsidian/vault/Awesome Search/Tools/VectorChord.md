---
type: tool
title: "VectorChord"
aliases: ["VectorChord", "vchord"]
repo: "https://github.com/tensorchord/VectorChord"
tags:
  - tool
  - postgresql
  - vector-search
  - ann
  - open-source
created: 2026-06-12
---

# VectorChord

[[PostgreSQL]] extension for high-performance vector search by TensorChord. Uses RaBitQ quantization for compressed ANN indexes. Also ships **vchord_bm25**, a companion [[BM25]] extension (dual-licensed AGPLv3/ELv2), used as a benchmark baseline against [[ParadeDB]] and [[psql_bm25s]].

- GitHub: https://github.com/tensorchord/VectorChord

## Related

- [[pgvector]] — the standard alternative it benchmarks against
- [[Search using PostgreSQL]] — architectural context
- [[Dense Vector Retrieval]] · [[Binary Quantization]] · [[BM25]]
- [[Text, Filters, and Now Vectors in One Postgres Index]] — benchmarked by [[ParadeDB]]: 0.12 QPS on a 0.01% text filter over 28M Hacker News rows, a 70× throughput drop under a 1% filter on Cohere 10M, and out of memory building MS MARCO with 8 GB unless the k-means sampling rate is lowered (vendor benchmark)
