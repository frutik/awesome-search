---
type: article
created: 2026-11-28
title: "Deal With It: On Better Schedules for Listwise Reranking"
source: "https://arxiv.org/abs/2611.22392"
arxiv: "2611.22392"
author: ["Benjamin Clavié", "Herumb Shandilya", "Hanna Lichtenberg", "Aamir Shakir", "Makoto P. Kato"]
published: 2026-11-17
institution: "Mixedbread; National Institute of Informatics; University of Tsukuba"
company: "[[Mixedbread]]"
repo: "https://github.com/mixedbread-ai/dealrank"
datasets: ["[[TREC Deep Learning Track]]", "[[BEIR]]", "[[MS MARCO]]"]
concepts: ["[[DealRank]]", "[[BlitzRank]]", "[[RankGPT]]", "[[Reranking]]", "[[Listwise Relevance Evaluation]]", "[[NDCG]]", "[[BM25]]"]
topics: ["[[Reasoning Reranking]]"]
tags: [reranking, listwise, llm-reranker, scheduling, latency, dealrank, blitzrank, TREC-DL, BEIR]
---

# Deal With It: On Better Schedules for Listwise Reranking

A short arXiv preprint (cs.IR, 17 November 2026) from [[Mixedbread]], with an external collaborator at NII and the University of Tsukuba. Listwise LLM rerankers cannot order hundreds of documents in one call, so a **schedule** decides which windows get ranked and in what order. The paper shows that when a parallel schedule splits candidates into groups and advances a fixed quota from each, *how* the candidates are split matters — and that dealing them round-robin by retriever rank, like cards, is the best split under a simple retriever model. The resulting schedule is [[DealRank]].

Paper: https://arxiv.org/abs/2611.22392 · Code: https://github.com/mixedbread-ai/dealrank

---

## The problem: quotas cut good passages

A parallel round splits candidates into groups of at most w (here w = 20), ranks the groups at once, and advances the top q of each. If a group holds more of the true top passages than its quota, some are cut and a repair round is needed to recover them — [[BlitzRank]]'s certification call, TourRank's further stages. BlitzRank's released implementation ranks five *contiguous* chunks of the retriever's top 100 (ranks 1–20, 21–40, …) and sends the top four of each to a merge call; because the retriever puts relevant passages near the top, the first chunk holds many of them, and certification fires on 59% of queries.

**Dealing** gives hand i the retriever's ranks i, i+5, i+10, … so no hand holds more than four of the top twenty, and all twenty can advance. The authors are explicit that dealing is not new — it generalizes equal-gap seeding of knockout tournaments, and TourRank already deals — but that why the split matters had not been analyzed.

## What they prove

- **Proposition 1.** If the true top k is a uniformly random set within the retriever's top R (smaller R = better retriever), dealing minimizes the expected number of top-k passages cut, over all splits with equal quotas. Contiguous chunks cut *more* as the retriever improves; dealing cuts fewer. With five groups of twenty and k = 10: chunks lose 6, 2.9 and 1.1 passages at R = 20, 30, 50, against 0, 0.05 and 0.10 for dealing.
- A **random partition** loses 0.149 per list in expectation regardless of retriever quality — so even under a perfect retriever it cuts a top-ten passage on 12.7% of queries — rising to 0.69 at quota two and 1.68 at quota one.
- **Proposition 2.** Two rounds in H+1 calls return the true top q exactly on every list, the fewest calls any schedule needs to return even the best passage. This guarantee covers only the top four of the ten nDCG@10 scores; the rest rely on Proposition 1's expected cuts.
- The bound is on cuts of the ranker's own top ten, not on nDCG@10, which is measured separately.

## Setup

[[TREC Deep Learning Track|TREC DL19 and DL20]] on [[MS MARCO]] passages plus eight [[BEIR]] sets (COVID, NFCorpus, Signal, News, Robust04, Touché, DBPedia, SciFact) — 1,622 queries. First stage: [[BM25]] top 100 from Pyserini runs released with RankLLM; Qwen3-Embedding-4B as the dense comparison retriever. Shared [[RankGPT]] prompt, temperature 0, reasoning off. Gemini 3 Flash for the main table, six more LLMs for generalization. Macro-averaged nDCG@10 with paired 95% bootstrap intervals.

## Results

**Quality is close; cost is not.** On Gemini 3 Flash over BM25 top 100:

| Schedule | nDCG@10 | Calls | Rounds | Tokens (k) | p50 local latency (s) |
|---|---|---|---|---|---|
| DealRank | 57.6 | 6.0 | 2.0 | 30.9 | 2.88 |
| Sliding window (RankGPT) | 57.9 | 9.0 | 9.0 | 46.1 | 10.63 |
| BlitzRank w=20, concurrent first calls | 57.8 | 6.6 | 2.6 | 33.8 | 4.00 |
| TourRank, one tournament | 56.7 | 13.0 | 5.0 | 48.1 | 4.53 |
| DealRank on contiguous chunks | 54.9 | 6.0 | 2.0 | 30.8 | 2.88 |
| BM25 alone | 44.7 | — | — | — | — |

Every multi-round schedule except DealRank-on-chunks is within 0.9 points of DealRank, and only TourRank differs significantly. Across six LLMs (DealRank average 57.4), neither BlitzRank nor the sliding window is ahead by more than 0.09 points on average; the intervals support non-inferiority *on average over LLMs*, not for each LLM alone. JointRank's single round trails by 1.8.

**Dealing inside other schedules** helps wherever a quota can bind: in BlitzRank w=20, certification drops from 59% of queries to 14% (0.46–0.57 fewer calls per query) with no significant nDCG@10 change; contiguous groups would cost TourRank 2.2 points over BM25 and 4.5 over the dense retriever. Where no quota binds (TDPart, ListK, BlitzRank w=10, TourRank's first stage) it changes nDCG@10 by at most 0.6, never significantly. In DealRank itself, contiguous chunks cost 2.7 points over BM25 on the full benchmark set; on the subset with a dense pool (all but Signal and News) they cost 4.4 points over the dense retriever against 2.3 over BM25 — the gap widens as the retriever improves, as predicted.

**Latency.** Median Gemini API latency: DealRank 3.4 s, concurrent BlitzRank 4.0 s (3.5 s on dealt input), sliding window 13.4 s. DealRank always takes two rounds and its p90 stays within 0.36 s of its median; concurrent BlitzRank's runs up to 1.23 s above. Most of the gain comes from the split itself.

**Scaling to 1,000 candidates** (Qwen3.8-27B, local): hierarchical DealRank takes three rounds for both 500 and 1,000 candidates; concurrent BlitzRank averages 5.7 rounds and the sliding window 99 at 1,000. Quality stays within 0.4 nDCG@10 across the three. A DL19 query over 1,000 candidates takes DealRank 10.3 s, concurrent BlitzRank 1.26× as long, the sliding window 11.2×.

## Caveats the paper states

- The optimality proof holds under a simple retriever model, plus a noisy-ranker extension whose concavity condition was checked against 51,955 Gemini calls (concave up to seven top-ten passages held per call).
- Intervals rule out average deficits above 0.7 nDCG@10, but not differences of about a point on a single LLM.
- A random partition is roughly equivalent at quota four but ties results to the seed, and trails by 1.3 points at quota one over a dense retriever.
- Dealing lowered nDCG@10 in one schedule, JointRank, which has no quota.

## Related Concepts

- [[DealRank]] — the schedule and the dealing split
- [[BlitzRank]] — the tournament-graph schedule it is compared against and improves with dealt input
- [[RankGPT]] — the listwise prompt and the sliding-window baseline
- [[Listwise Relevance Evaluation]] · [[Reranking]] · [[NDCG]] · [[BM25]]

## Related Articles

- [[BlitzRank - Principled Zero-shot Ranking Agents with Tournament Graphs]]

## Topics

- [[Reasoning Reranking]]
