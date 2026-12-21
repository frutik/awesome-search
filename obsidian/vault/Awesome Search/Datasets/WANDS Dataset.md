---
title: "WANDS Dataset"
aliases: ["WANDS", "Wayfair ANnotation Dataset", "Wayfair search dataset"]
tags:
  - dataset
  - search-evaluation
  - e-commerce
  - benchmark
type: dataset
source: Wayfair
domain: e-commerce product search (home goods)
repo: https://github.com/wayfair/WANDS
---

# WANDS Dataset

## Overview

WANDS (Wayfair ANnotation Dataset) is a search relevance annotation dataset released by Wayfair. It provides human-annotated query–product relevance judgments for the home goods / furniture domain, designed to support search evaluation and ranking research.

## Dataset Structure

- ~42,000 annotated query–product pairs
- Queries drawn from real Wayfair search traffic
- Products: furniture, home décor, and home goods
- Relevance labels: 3-class (Exact, Partial, Irrelevant)

## Label Schema

| Label | Meaning |
|---|---|
| **Exact** | Product directly satisfies the query intent |
| **Partial** | Product is related but doesn't fully satisfy intent |
| **Irrelevant** | Product is not relevant to the query |

## Domain Characteristics

Home goods search has distinct challenges compared to general e-commerce:
- Highly visual product categories (color, style, material matter)
- Queries often blend attribute combinations ("mid-century modern sofa gray")
- Long-tail product variants (same item in 20 finishes)
- Style and taste are subjective — relevance judgments can be noisy

## Use Cases

- Benchmarking lexical vs. semantic retrieval in a vertical domain
- Training and evaluating [[Learning to Rank]] models
- Studying vertical domain transfer from general datasets like [[Amazon ESCI Dataset]]
- Evaluating [[Hybrid Search]] systems in e-commerce contexts

## Comparison with Other Datasets

| Dataset | Domain | Scale | Label type |
|---|---|---|---|
| [[Amazon ESCI Dataset]] | General e-commerce | Very large | 4-class (ESCI) |
| WANDS | Home goods | ~42K pairs | 3-class |
| [[Home Depot Product Search Relevance]] | Home improvement | ~74K pairs | Continuous 1–3 |

## Related Concepts

- [[Judgment Lists]] — WANDS is a publicly released judgment list
- [[NDCG]] — graded labels directly support NDCG computation
- [[Learning to Rank]] — primary use case
- [[Hybrid Search]] — commonly evaluated against WANDS
- [[Amazon ESCI Dataset]] — larger counterpart for broader e-commerce domains
- [[Distribution-Based Score Fusion]] — its largest measured gain over default RRF among five fusion-tuning benchmark datasets was on WANDS
- [[E-commerce Search Evaluation Datasets]] — how WANDS compares with ESCI, ESCI-S and Home Depot

## Articles

- [[How to Tune Hybrid Search in Qdrant]] — [[Dylan Couzon]]; among five datasets used to compare [[Reciprocal Rank Fusion|RRF]] and [[Distribution-Based Score Fusion|DBSF]], WANDS (with 358.9 relevant products per query on average) favored high `k` (20–61) and showed [[Reciprocal Rank Fusion|RRF]] `k=2` vs. `k=61` picking a different top result for 42% of queries

- [[Bag of Decisions Reranker]] — [[Doug Turnbull]]; mean NDCG 0.5407 (BM25) → 0.574 (Jev reranker) → 0.610 (per-query rubric)
- [[Jevjitsu - How We Tried Generalized Classifiers on Everything]] — [[Qdrant]]; 240 held-out queries measuring relevance against near-duplicates and product-class variety
- [[Search golden sets are anything but]] — average NDCG-m@10 of about 0.77 here versus closer to 0.93 for ESCI, suggesting more queries with few relevant results

- [[Your judgment list has holes in it]] — [[Russ Cam]]; even WANDS's dense labels leave holes in a tuned system's top ten (coverage 74% → 89%), and grading them shrank a +0.097 NDCG@10 lift to +0.032 ([[Unjudged Documents]])

- [[Letting an Agent Change the Search Index]] — [[Andrew Kornilov]]; all 480 queries in [[Quepid]]: BM25 `k1`/`b` tuning stayed within noise, index-time [[Stemming|stemming]] gave +1.9% and an in-cluster [[Cross-Encoder|cross-encoder]] a further +4.0%, 0.662 → 0.754 nDCG@10 overall

- [[Late interaction vs hybrid search - does ColBERT replace BM25 and embeddings]] — [[Monadhika Sharma]]; all 480 queries: BM25 68.9, bge 71.2, [[ColBERT]] 73.5, RRF hybrid 73.6, BM25 + bge + ColBERT blend 74.9 nDCG@10; ColBERT weakest on attribute queries

## Source

- Repo: https://github.com/wayfair/WANDS
