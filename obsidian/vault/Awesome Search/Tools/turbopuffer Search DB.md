---
title: turbopuffer Search DB
type: tool
tags:
  - tool
  - vector-database
  - search-engine
  - object-storage
  - scalability
  - hybrid-search
website: https://turbopuffer.com/
docs: https://turbopuffer.com/docs/
maintainer: "[[turbopuffer]]"
created: 2026-08-05
---

# turbopuffer Search DB

Commercial, managed search engine built **object-storage-native**: the authoritative copy of the index
lives in S3 or GCS, and stateless query workers written in Rust hold a cache hierarchy over it
(NVMe SSD and RAM). It began as a vector database and has grown into a broader retrieval platform:
vector, full-text and filtered search, [[Hybrid Search]] with native [[Reciprocal Rank Fusion]],
managed embedding and reranking models, and aggregations. Maintained by [[turbopuffer]] (the company).
There is no open-source server; enterprise deployments can run bring-your-own-cloud (BYOC).

- Website: https://turbopuffer.com/
- Docs: https://turbopuffer.com/docs/

---

## What It Does

Retrieval over indexes whose durable storage is object storage rather than local disk. The design goal
is cost-per-query and elasticity at large corpus sizes rather than minimum achievable latency.

Key characteristics, as described in [[How to Build a 256 TB Search Index]] and turbopuffer's
documentation:

- **[[Compute-Storage Disaggregation]]** — object storage is authoritative; local NVMe is the lowest
  level of a cache hierarchy, and is **ephemeral**. Losing a node costs a cache refill, not a
  re-replication.
- **Namespaces** — the unit of an index: independent collections, each with its own object-storage
  prefix. As of the sharding release, a single namespace can reach **256 TB**, up from 1 TB on the
  SaaS product and 4 TB for custom deployments.
- **Cache-aware routing** — a worker loads a namespace's index data into SSD and memory, and later
  queries for that namespace are preferentially routed to the worker that already has it cached.
- **Object-backed write-ahead log** — writes commit to a WAL in object storage, so durability does not
  depend on any particular query node. The cost is higher write latency and slower first requests.
- **[[Sharding]] with a single WAL** — one write-ahead log per sharded namespace, each of N shards
  consuming 1/Nth of it. All writes land in one log with one sequence order; indexing and queries
  scale out across shards. Two-phase commit was explicitly rejected.
- **Query cost** — logarithmic within a shard, linear across shards.
- **Cache warming** — 2–4 GB/s from S3 on modern cloud VMs, with sub-file reads rather than whole-object
  copies. Prewarming a namespace, or pinning it (at extra cost), reduces cache-miss latency.
- **Consistency** — reads are consistent by default, which means checking object storage for newer
  writes and adds a baseline of roughly 10 ms. Applications that tolerate eventual consistency can skip
  the check.
- **Parallel indexing** across machines in the cluster.

## Vector Index: Clusters, Not a Graph

The [[Approximate Nearest Neighbor Search]] index is based on **SPFresh**, which groups vectors around
centroids. A query first picks the promising groups, then fetches and scores the vectors inside them.
This is the same centroid-partitioning idea as the [[IVF]] family. [[HNSW]], by contrast, walks a graph
of neighbouring vectors, and each hop is a read that depends on the one before it.

Grouping lets the engine issue large, parallel reads for whole candidate clusters. That suits storage
where every network round trip is expensive, and it limits the cost of maintaining the index as vectors
change. The storage medium shapes the choice of retrieval algorithm.

## Search Features

| Capability | Availability (public docs, December 2026) |
|---|---|
| Dense and sparse vector search | Supported; ANN for dense vectors |
| Full-text retrieval | [[BM25]], field weighting, text analysis and boosting |
| Hybrid retrieval | Multi-query with native [[Reciprocal Rank Fusion]] |
| Filtering and pattern matching | Metadata predicates, regex and fuzzy matching |
| Multiple vector fields | Subject to feature and schema limits |
| [[Late Interaction]] ([[ColBERT]]-style) | Private beta; requires enablement |
| Embeddings and [[Reranking]] | Managed models, or inference supplied by the application |
| Aggregations and attribute sorting | Supported; performance depends on the query and the storage version |
| Namespace branching | Copy-on-write clones for independent reads and writes |

**Hybrid queries.** `multi_query` runs a BM25 query and an ANN query against the same namespace in one
request and merges the two result lists with RRF (`rerank_by=("RRF",)`). Fusing by rank avoids
comparing BM25 scores with vector distances directly. Applications can also fuse or rerank the
candidates in their own code.

**Ranking philosophy.** The engine concentrates on efficient candidate generation. More elaborate
relevance logic is expected to live outside the database or go to a managed reranker. That keeps
application-specific logic out of the query language, but complex scoring and business rules take more
engineering than in an engine with a rich scoring DSL.

**Copy-on-write branching.** A namespace can be cloned without copying its data up front, and the
source and the branch then diverge independently. Uses include snapshots, experiments, isolated
environments and trying alternate index configurations, within the branching API's constraints.

## Performance

Vendor-reported figures, drawn from different test setups in turbopuffer's documentation. They are not
an independent benchmark:

| Metric | Reported |
|---|---|
| Warm query, p50 (1M documents) | 14 ms |
| Cold query, p50 (1M documents) | 874 ms |
| Cold query, p90 (1M documents) | 1,214 ms |
| Write latency, p90 (512 KB upsert) | 248 ms |
| ANN recall@10 | Typically above 90–95% in documented large-namespace scenarios |

The architecture makes warm and cold requests very different, so an evaluation has to look at the
whole latency distribution, not the median for a warmed namespace.

### The v3 storage engine

On **16 November 2026** turbopuffer announced a phased production rollout of v3. It replaces the
specialised storage layouts with a more unified column-oriented design and executes queries in
batched, vectorised form. The changes matter most for scans, filtering and aggregation. Speedups over
v2 on 10M-document internal benchmarks, comparing p90 latency:

| Operation | v3 vs. v2 |
|---|---|
| Grouped count, hot | 50× |
| Filtered attribute sorting, hot | 9.91× |
| Count, cold | 2.93× |
| Full-text search, cold | 1.19× |
| Vector search, hot | 1.15× |
| Full-text search, hot | 1.06× |

The large gains are in aggregation and sorting, while vector and full-text search change little. v3
extends the engine beyond its original vector-database positioning towards a general search engine.

## Pricing and Workload Shape

Consumption-based billing with monthly minimums, published December 2026. Storage, writes and queries
are metered in **logical bytes**, not in the physical size of the index structures. See
[[Economics of Search]].

| Plan | Monthly minimum |
|---|---|
| Launch | $16 |
| Scale | $256 |
| Enterprise | $4,096 or more, plus a 35% usage premium |

| Resource | Published base rate (up to) |
|---|---|
| Indexed storage | $0.33 per GB per month |
| Writes | $2 per GB |
| Data queried | $1 per PB |
| Non-indexed attributes | 50% discount on the applicable logical bytes |

- **Query charge scales with the namespace searched**, with a 1.28 GB minimum and marginal discounts
  above 32 GB and 128 GB. Returned data is billed separately. This rewards isolating the relevant
  collection instead of searching unrelated data, though too much partitioning adds fan-out overhead.
- **Batched writes** earn discounts of up to 50% at about 3.2 MB per batch. Small requests hit a 10 KB
  billing floor.
- Vector precision and multiple vector columns also change the bill.
- **Calculator example:** 1M documents (1,024-dimensional vectors, 512 bytes of attributes, ten
  namespaces of 100,000 documents), 1M writes and 1M queries a month come to $0.88 storage + $4.71
  writes + $1.31 search = $6.90 of usage. That is below the Launch minimum, so $16 is payable.

## Production Use

Customer-reported scale, which may be counted across many namespaces:

| Customer | Application | Reported documents |
|---|---|---|
| Notion | Workspace content | 10B+ |
| Cognition | Code retrieval | 300B+ |
| Linear | Issue search | 2B+ |
| Harvey | Legal retrieval | 50B+ |
| Superhuman | Email search | 10B+ |
| Atlassian | Knowledge retrieval | Billions |
| Mem0 | Agent memory | 400M+ |

Linear reports a 70% cost reduction and a 13 ms median latency. Atlassian reports a 19% improvement in
search quality. Neither result can be credited to the engine alone without controlling for the rest of
the retrieval stack.

## Where It Sits Among Engines

| | turbopuffer | [[Elasticsearch]] / [[OpenSearch]] | [[Qdrant Vector DB]] / [[Milvus Vector DB]] |
|---|---|---|---|
| Engine | Custom Rust engine | Lucene-based | Purpose-built vector engines |
| Durable index | Object storage | Local or attached disk (remote-storage variants exist) | Local disk |
| Node loss | Cache refill | Re-replicate shard | Re-replicate shard |
| ANN index | SPFresh-based clusters | [[HNSW]] and others, by engine and version | — |
| Lexical / hybrid | BM25 with native RRF fusion | Extensive lexical and hybrid retrieval | — |
| Analysis and scoring | Simpler configuration; external ranking encouraged | Rich analyzers, query composition, scoring options | — |
| Index branching | Copy-on-write namespaces | No direct equivalent | — |
| Deployment / license | Managed (enterprise BYOC); commercial, no open-source server | Managed and self-managed; OpenSearch is Apache 2.0 | — |
| Strength | Cost at large, partitioned corpora; elasticity | Mature full-text, aggregations, ecosystem | ANN features, filtered search |
| Floor latency | Bounded by cache hit rate | Local disk | Local disk / memory |

**Where it fits best:** naturally partitioned data with very large total volume but uneven access, such
as workspace search, enterprise knowledge, code repositories, email archives, legal corpora and agent
memory. Namespace isolation plus caching matches that shape (see [[Multi-Tenancy in Search]]). One
large collection that is hot all the time needs a separate cost and latency analysis.

**What to evaluate closely:** complex analyzer requirements, nested data, advanced scoring,
aggregation-heavy interfaces, frequent small updates, strict tail-latency targets, and any need to
self-host.

See [[Search Platforms]] for the broader comparison and [[Compute-Storage Disaggregation]] for when
this trade is the right one.

## Scale Calibration

The corpora the 256 TB ceiling is pitched against, from [[How to Build a 256 TB Search Index]]:

| Corpus | Approx. size |
|---|---|
| Wikipedia | 1 TB |
| SEC filings | 2 TB |
| U.S. case law | 5 TB |
| arXiv | 10 TB |
| Public web snapshot | 200 TB |

## Caveats for Evaluation

- **All latency, recall, speedup and customer figures are vendor- or customer-reported.** They come
  from different test setups and do not compare directly with measured numbers elsewhere, such as
  [[Vinted - Migrating Search from Elasticsearch to Vespa]] or
  [[BlockMax WAND - How Weaviate Achieved 10x Faster Keyword Search]]. Benchmark on representative data,
  including p95 and p99 cold and warm latency, throughput under concurrent writes, filter and
  aggregation performance, and total cost at realistic query volume.
- Performance depends on **working set**, not corpus size. A large index with concentrated query
  traffic behaves very differently from one with uniformly random access.
- Beta features such as late interaction are not equivalent to generally available ones, and the v3
  rollout is phased, so check availability for a given deployment.
- The comparative claim about competitors' ~50 GB shard limits is the vendor's, unsourced in the
  256 TB post.

## Related Notes

- [[Compute-Storage Disaggregation]] — the architecture pattern
- [[Sharding]] — the partitioning problem and its costs
- [[Hybrid Search]] · [[Reciprocal Rank Fusion]] · [[BM25]] — the lexical and fusion side
- [[HNSW]] · [[IVF]] · [[Approximate Nearest Neighbor Search]] — the ANN design choice
- [[Reranking]] · [[Late Interaction]] — second-stage ranking options
- [[Economics of Search]] — the pricing model
- [[Multi-Tenancy in Search]] — namespace-per-tenant workloads
- [[Extreme Search Systems]] — the scale dimensions this addresses
- [[Search Platforms]] — engine comparison
- [[Vector Search Tradeoffs]] — the index-level trades underneath
- [[Text, Filters, and Now Vectors in One Postgres Index]] — [[ParadeDB]] benchmarks against turbopuffer as the dedicated-engine bar, while stating the comparison is not apples-to-apples (different recall, unknown hardware, network latency)

## Sources

- [[How to Build a 256 TB Search Index]] — [[Nathan VanBenschoten]], 2026-08-05
- Turbopuffer technical overview (December 2026), compiled from the vendor's documentation and pricing
  as of 15 December 2026:
  [architecture](https://turbopuffer.com/docs/architecture) ·
  [concepts](https://turbopuffer.com/docs/concepts) ·
  [hybrid search](https://turbopuffer.com/docs/hybrid) ·
  [query API](https://turbopuffer.com/docs/query/) ·
  [reranking](https://turbopuffer.com/docs/reranking) ·
  [branching](https://turbopuffer.com/docs/branching) ·
  [design trade-offs](https://turbopuffer.com/docs/tradeoffs) ·
  [v3 engineering log](https://turbopuffer.com/v3) ·
  [Fully vectorized query execution](https://turbopuffer.com/blog/fully-vectorized-search-engine) (2026-10-26) ·
  [RIP, vector database](https://turbopuffer.com/blog/rip-vector-database) (2026-09-30) ·
  [pricing](https://turbopuffer.com/pricing) ·
  [customers](https://turbopuffer.com/customers)
