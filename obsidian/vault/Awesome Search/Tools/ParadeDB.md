---
type: tool
title: "ParadeDB"
aliases: ["ParadeDB", "pg_search"]
website: "https://www.paradedb.com/"
repo: "https://github.com/paradedb/paradedb"
tags:
  - tool
  - search-engine
  - postgresql
  - bm25
  - full-text-search
  - open-source
created: 2026-06-11
---

# ParadeDB

Open-source [[PostgreSQL]] extension (and distribution) that brings Elasticsearch-style search to Postgres — most notably **[[BM25]] ranking**, which native Postgres [[Full-Text Search]] lacks.

- Website: https://www.paradedb.com/
- GitHub: https://github.com/paradedb/paradedb

## What it adds

- **BM25 ranking** — proper global corpus-based relevance (vs. `ts_rank`'s local term statistics)
- **Hybrid search** — BM25 + vector ([[pgvector]]) combined, fused via [[Reciprocal Rank Fusion|RRF]]
- **Faceting** and **search aggregations**
- **Search-oriented indexes** (built on a Tantivy/Lucene-style engine)
- **Native vector search (0.27.0+)** — vectors in the same index as text and filter fields; filters evaluated into a bitset before any vector is scored; a cluster-based (not HNSW) index with two 1-bit quantized layers and full-precision rescoring; streaming k-means for bounded build memory. Tested for mostly static datasets; continuous updates in development. See [[Text, Filters, and Now Vectors in One Postgres Index]]

```text
ParadeDB BM25  +  pgvector  +  RRF   →  relevance close to Elasticsearch/OpenSearch
```

## Role

The lexical/BM25 leg of a PostgreSQL search stack for product catalogs and e-commerce, where native FTS ranking is insufficient.

## Alternatives

- **[[psql_bm25s]]** — BM25 as a native WAL-logged Postgres index access method; benchmarks against ParadeDB's `pg_search`
- **vchord_bm25** — another Postgres BM25 extension

## Related

- [[Search using PostgreSQL]] · [[PostgreSQL]] · [[pgvector]]
- [[BM25]] · [[Full-Text Search]] · [[Hybrid Search]] · [[Reciprocal Rank Fusion]]
- Compare: [[Elasticsearch]] · [[OpenSearch]] · [[Manticore Search]] — a purpose-built engine that speaks SQL, versus reaching SQL by living inside Postgres
- Vectors: [[Vector Filtering]] · [[IVF]] · [[Full-Precision Rescoring]] · [[VectorChord]] · [[turbopuffer Search DB]] — compared in [[Text, Filters, and Now Vectors in One Postgres Index]]
