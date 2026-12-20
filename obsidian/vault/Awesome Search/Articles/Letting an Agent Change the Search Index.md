---
title: "Letting an Agent Change the Search Index: BM25, Analyzer and Reranker Experiments on WANDS"
type: article
tags:
  - article
  - search-evaluation
  - relevance-tuning
  - quepid
  - elasticsearch
  - agentic
source: https://frutik.nl/articles/letting-an-agent-change-the-search-index.html
author:
  - "[[Andrew Kornilov]]"
published: 2026-12-16
created: 2026-12-19
concepts:
  - "[[BM25]]"
  - "[[Stemming]]"
  - "[[Cross-Encoder]]"
  - "[[Reranking]]"
  - "[[NDCG]]"
  - "[[Unjudged Documents]]"
  - "[[Statistical Significance in Search Evaluation]]"
  - "[[Model Context Protocol]]"
  - "[[LLM as Judge]]"
topics:
  - "[[Tuning BM25 for E-commerce Search]]"
datasets:
  - "[[WANDS Dataset]]"
tools:
  - "[[Quepid]]"
  - "[[Jev]]"
  - "[[Elasticsearch]]"
  - "[[eland]]"
---

# Letting an Agent Change the Search Index

**Source:** https://frutik.nl/articles/letting-an-agent-change-the-search-index.html
**Author:** [[Andrew Kornilov]] · 2026-12-16
**Builds on:** [Automated Search Relevance Optimization on WANDS with Quepid and an AI Judge](https://frutik.nl/articles/automated-search-relevance-optimization-on-wands.html) (the first cycle)

## Summary

The second cycle of agent-driven relevance tuning on the [[WANDS Dataset|WANDS]] benchmark, run through [[Quepid]]. The first cycle could change only the query, because BM25 settings and analyzers live in the index; it ended by naming index-time stemming as the fix it could not make. This time the agent was given six new Quepid [[Model Context Protocol|MCP]] tools that copy, rebuild and delete [[Elasticsearch]]/[[OpenSearch]] indices, and made that fix.

Across both cycles nDCG@10 rose from 0.662 (Quepid's starter query) to 0.754 (+14.0%), all on the same 480 queries: query changes alone reached 0.712, index-time English [[Stemming|stemming]] 0.725, and a [[Cross-Encoder|cross-encoder]] reranker running inside Elasticsearch 0.754. [[BM25]] `k1`/`b` tuning, global and per field, produced only noise.

## New Index Tools in the Quepid MCP Server

Until now, changes that live in the index (analyzers, similarity, new subfields) needed a person with cluster access. The six tools, for Elasticsearch and OpenSearch:

| Tool | What it does |
|---|---|
| `clone_search_endpoint` | Copies an owned endpoint onto a new index name on the same cluster, with credentials and headers |
| `get_index_schema` | Returns an index's settings and mappings, minus what the cluster adds, ready to edit |
| `create_index` | Creates the index an endpoint names from an edited schema, marked as made by Quepid |
| `reindex` | Copies every document from one endpoint's index into another, in the background |
| `reindex_status` | Reports a reindex's progress, failures and final document count |
| `delete_index` | Deletes a Quepid-made index and archives its endpoint; tries and snapshots that used it are kept |

The agent never touches the live index: it builds a copy, fills it, points a new try at it, and deletes it when the experiment ends.

## Method

- **Data:** WANDS — 42,994 products, 480 queries, about 230,000 graded labels (exact / partial / irrelevant) — on a local Elasticsearch, scored with [[NDCG|nDCG@10]] in a Quepid case.
- **Baseline query:** two `cross_fields` clauses (one over title, brand, description and category; one over title and description with the `english` analyzer applied to the query), plus a title-phrase rescore of the top 50.
- **Loop per candidate:** clone the endpoint, edit the schema, `create_index`, reindex from the control (42,994 of 42,994 documents each time); create a try that differs only by endpoint and field names; run control and candidate; have [[Jev]] rate every top-10 result with no WANDS label; compare query by query. The control is itself a rebuilt copy of the unchanged schema.
- **Unlabelled results** are graded by the judge rather than counted as irrelevant, and WANDS labels always outrank Jev's verdicts ([[Unjudged Documents]]).
- **Is the gain real?** Queries were split at random into two halves, several times over. A change counts only if it wins on both halves of every split ([[Statistical Significance in Search Evaluation]]).

## Round 1: BM25 k1 and b

A 100-query pilot tested seven BM25 copies against the defaults (k1 1.2, b 0.75) on one fixed even/odd split. Title `b` 0.4 gained 3.1% on the tuning half and lost 1.1% on the held-out half; its three biggest gains had all landed in the tuning half by chance, and without two queries its gain was +0.06%.

Re-scored on all 480 queries (380 of them unseen by the pilot): title `b` 0.4 +0.4%, title `b` 0 −0.6%, description `b` 0.4 +0.4% after judging — none distinguishable from no change. **Verdict: no BM25 setting tried moves WANDS beyond noise.**

## Round 2: Analyzers

The schema showed a mismatch: the query was stemmed with the `english` analyzer, but the fields were indexed with the plain `standard` analyzer. "pillows" became "pillow", which cannot match a title indexed as "pillows"; "vanity" became "vaniti", which matched nothing.

- **Index-time English stemming (the winner):** `title.en` and `description.en` subfields with the `english` analyzer, with the stemmed clause pointed at them. nDCG@10 0.712 → 0.725 (+1.9%), spread across many queries; 248 of 480 did not change. Biggest gains were plural/singular mismatches ("mission double vanity" +0.91); biggest losses were queries the baseline got right by accident and brand/product names. "bathroom vanity knobs" fell from 1.0 to 0: once stems matched, "bathroom vanity" outweighed "knobs".
- **Stemmed category:** +0.2% over stemming, noise; "bathroom vanity knobs" still 0.
- **Word delimiter** (splitting sizes and letter-number tokens): +0.1%, a coin flip. It fixed its targets ("7qt slow cooker" 0.49 → 0.90) but hyphen splitting hurt others, and only 15 of 480 queries contain sizes.
- **Synonyms** were deliberately not tried: the only list at hand would have been built from the failing test queries.

## Round 3: A Cross-Encoder Reranker Inside Elasticsearch

The constraint was to use nothing outside Elasticsearch. One-off manual setup: a trial license (the reranker is a paid feature), `cross-encoder/ms-marco-MiniLM-L-6-v2` imported from Hugging Face with [[eland]] and deployed in the cluster (the larger `BAAI/bge-reranker-base` crashed on start in Elasticsearch 8.15), and an inference endpoint of type `rerank`. The try wraps the stemming query in a `text_similarity_reranker` retriever that re-sorts the top 50 hits by the model's score on title. The title-phrase rescore had to go, because Elasticsearch does not allow rescore together with a retriever.

- nDCG@10 0.725 → 0.754 (+4.0% over stemming): 199 queries improved, 117 hurt, ahead on both halves of every split tried.
- Not the judge grading its own picks: only 8.7% of its top 10 rests on Jev's ratings alone, against 17% for the original query.
- Most of the gain is the reranker: on the unstemmed index the same reranker scored 0.744 vs 0.712; stemming underneath adds the last 0.010.
- Biggest gains were queries with the right product type in the top 50 but ranked low ("donaldson teak couch" +0.89); "bathroom vanity knobs" still scored 0 — the model too prefers the vanity sets.
- **Cost:** about 35 ms per title on CPU, about 2 seconds per query for 50 titles on the first run.

## Results

| Change | Compared with | Δ nDCG@10 | Likely range |
|---|---|---|---|
| Title b 0.4 | control, unlabelled = irrelevant | +0.0029 | −0.0035 to +0.0097 |
| Title b 0 | control, unlabelled = irrelevant | −0.0038 | −0.0157 to +0.0087 |
| Description b 0.4 | control | +0.0027 | −0.0009 to +0.0062 |
| English stemming | control | +0.0135 | +0.0024 to +0.0248 |
| + stemmed category | stemming | +0.0013 | −0.0006 to +0.0032 |
| + word delimiter | stemming | +0.0011 | −0.0017 to +0.0043 |
| + cross-encoder rerank, top 50 | stemming | +0.0287 | +0.0138 to +0.0444 |

| Series | nDCG@10 | Gain over starter |
|---|---|---|
| Quepid starter query | 0.662 | — |
| Query only (first cycle) | 0.712 | +0.050 (+7.6%) |
| + English-stemmed subfields | 0.725 | +0.064 (+9.6%) |
| + cross-encoder rerank | 0.754 | +0.092 (+14.0%) |

Query changes alone improved 199 queries and hurt 127; with the index change and the reranker, 240 improved and 76 got worse. To get one total, the starter query was re-run on the 480 queries and Jev rated the 359 of its results that had no label.

## Conclusion

The author reads the two cycles as showing that an automated "search relevance factory" is possible on Quepid: the agent proposed each change, built it, ran it, had unlabelled results judged, and checked whether the gain was real, while the person set the goal, approved the riskier steps and reviewed the results. The next family named is [[Hybrid Search]] — dense vectors alongside BM25, combined via [[Reciprocal Rank Fusion]], a weighted score mix, [[ELSER]]-style sparse expansion, or a vector stage followed by the reranker — all buildable from Elasticsearch's own features.

The Quepid changes used are open pull requests: [Quepid PR 1953 — Add an MCP server](https://github.com/o19s/quepid/pull/1953) and [Add MCP index tools for Elasticsearch and OpenSearch](https://github.com/frutik/quepid/pull/27).

## Related Concepts

- [[Stemming]] — the analyzer mismatch and its index-time fix
- [[BM25]] · [[Tuning BM25 for E-commerce Search]] — `k1`/`b` tuning that came out as noise
- [[Cross-Encoder]] · [[Reranking]] — the in-cluster reranker
- [[Unjudged Documents]] · [[LLM as Judge]] — filling label holes with Jev
- [[Statistical Significance in Search Evaluation]] — the split-half check
- [[Model Context Protocol]] — the agent's tool surface

## Related Notes

- [[Calibrate Before You Trust]] — the author's case for measuring the judge first
- [[Your judgment list has holes in it]] — the same WANDS label-coverage problem, measured
- [[Quepid]] · [[Jev]] · [[Elasticsearch]] · [[eland]] · [[WANDS Dataset]]

## People

- [[Andrew Kornilov]]
