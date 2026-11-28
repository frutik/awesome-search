---
type: concept
title: "DealRank"
aliases: ["Deal Rank", "dealing", "dealt split", "round-robin dealing", "listwise reranking schedule"]
tags:
  - concept
  - reranking
  - llm
  - ranking
repo: "https://github.com/mixedbread-ai/dealrank"
related_concepts:
  - "[[BlitzRank]]"
  - "[[RankGPT]]"
  - "[[Reranking]]"
  - "[[Listwise Relevance Evaluation]]"
created: 2026-11-28
---

# DealRank

A two-round schedule for listwise LLM [[Reranking|reranking]] from [[Mixedbread]]. It **deals** the first-stage candidates into hands round-robin by retriever rank — like dealing cards — ranks all hands at once, and sends a fixed quota from each hand to one final ranking call. Introduced in [[Deal With It - On Better Schedules for Listwise Reranking]] (arXiv:2611.22392).

- Code: https://github.com/mixedbread-ai/dealrank

---

## Why a schedule needs a good split

A listwise ranker sees at most w passages per call, so long candidate lists need a schedule. Parallel schedules split candidates into groups and advance the top q of each; a true top passage is cut only when its group holds more than q of them. The split decides how often that happens:

| Split | Group i gets | Behaviour as the retriever improves |
|---|---|---|
| Contiguous chunks | ranks (i−1)w+1 … iw | top passages pile into the first chunk; cuts go **up** |
| Random partition | random ranks | constant expected loss; results depend on the seed |
| **Dealing** | ranks i, i+H, i+2H, … | each hand holds exactly q of the top Hq; cuts go **down** |

Under a simple retriever model, no split with equal quotas cuts fewer of the true top ten on average, and the only splits balanced at every depth are other deals (in any order, as in a snake draft). Dealing is a generalization of equal-gap seeding in knockout tournaments; the paper's contribution is the analysis of when it matters — only where a quota can bind.

## The schedule

With w = 20 and 100 candidates: deal into five hands of twenty (each presented in retriever order), rank them concurrently, advance the top four of each to one final call. Two rounds, six calls, no repair round. For 1,000 candidates it becomes hierarchical: 50 hands keep two each, the survivors are re-dealt into five hands keeping four, then a final call — three rounds. For 500: 25 hands keep three, then four hands keep five. Eliminated candidates are ordered by the round they fell in, then position in hand, then retriever rank.

The round count is fixed by the number of candidates alone, which makes latency predictable — unlike schedules that add certification calls on some queries.

## Results in brief

On Gemini 3 Flash over [[BM25]] top 100 across [[TREC Deep Learning Track|TREC DL19/20]] and eight [[BEIR]] sets, DealRank scored 57.6 nDCG@10 in 2 rounds and 31k tokens, against 57.9 for the [[RankGPT]] sliding window (9 rounds, 46k) and 57.8 for [[BlitzRank]] with concurrent first calls (2.6 rounds, 34k). Median Gemini API latency: 3.4 s vs 13.4 s (sliding window) and 4.0 s (concurrent BlitzRank). Feeding BlitzRank dealt input instead of chunks cut its certification calls from 59% of queries to 14%. The paper's intervals support non-inferiority on average over six LLMs, not on every LLM alone.

## Related Concepts

- [[BlitzRank]] — tournament-graph schedule; on dealt input it is "essentially DealRank followed by an occasional certification round"
- [[RankGPT]] — the shared listwise prompt and the sliding-window baseline
- [[Listwise Relevance Evaluation]] · [[Pairwise Relevance Evaluation]] · [[NDCG]]

## Related Articles

- [[Deal With It - On Better Schedules for Listwise Reranking]]
- [[BlitzRank - Principled Zero-shot Ranking Agents with Tournament Graphs]]

## Topics

- [[Reasoning Reranking]]
