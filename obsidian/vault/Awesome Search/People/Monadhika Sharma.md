---
type: person
title: "Monadhika Sharma"
aliases: []
tags:
  - person
  - search-relevance
  - query-understanding
  - late-interaction
affiliation: "InferSense Labs"
website: https://infersense-labs.ai/
repo: https://github.com/monadhika
created: 2026-12-21
---

# Monadhika Sharma

Search and retrieval practitioner who founded InferSense Labs, an AI, search and retrieval consulting practice, in 2026. Named inventor on two Walmart Apollo patents in [[Query Understanding|query understanding]] and author of a public hybrid-search benchmark on [[WANDS Dataset|WANDS]].

- Website: https://infersense-labs.ai/
- GitHub: https://github.com/monadhika
- Benchmark repo: https://github.com/monadhika/hybrid-search-benchmark

## Patents

- **US10339165B2**, generating [[Synonyms|synonyms]] of a search query. Filed 2015-02-27, granted 2019-07-02; assignee Walmart Apollo; co-inventors Andrei Lopatenko and Seshadri Sridharan. https://patents.google.com/patent/US10339165B2
- **US10339134B2**, generating normalization candidates for a search query. Filed 2015-09-30, granted 2019-07-02; assignee Walmart Apollo; sole inventor. https://patents.google.com/patent/US10339134B2

## Work in the Graph

- [[Late interaction vs hybrid search - does ColBERT replace BM25 and embeddings]] — on WANDS, an off-the-shelf [[ColBERT]] model alone ties a BM25 + embedding [[Reciprocal Rank Fusion|RRF]] hybrid (73.5 vs 73.6 nDCG@10), trails a tuned hybrid on attribute queries, and adds +0.8 as a third signal in a blend.

## Other Writing

- [Why embeddings don't work for your search: 7 failure modes and how to fix them](https://infersense-labs.ai/blog/why-embeddings-dont-work/) (2026-10-28) — exact identifiers, negation, numbers, multi-constraint queries, query–document asymmetry, domain vocabulary and chunking, drawing on NevIR, [[BEIR]] and LIMIT.

## Related Concepts

- [[Query Understanding]] · [[Synonyms]] — the patents
- [[Late Interaction]] · [[Hybrid Search]] — the benchmark

## Related Notes

- [[WANDS Dataset]]
