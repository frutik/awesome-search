---
type: concept
title: "Unjudged Documents"
aliases: ["unjudged results", "judgment holes", "holes in judgment lists", "condensed list", "judged coverage", "incomplete judgments"]
tags:
  - concept
  - search-evaluation
  - judgment-lists
created: 2026-12-14
---

# Unjudged Documents

**Unjudged documents** are results a system returns for a query that have no grade in the [[Judgment Lists|judgment list]] — "holes". Every offline metric has to assume something about them, and the assumption can move a comparison as much as the search change being tested. A new or changed ranker is exactly the system most likely to surface them, which is why the problem has followed [[Pooling]] since the early test collections.

---

## Where They Come From

- **Pooling.** Only the union of a few systems' top-K is judged; anything a later system retrieves outside that pool is a hole.
- **Ranking changes.** A tuned query or a [[Reranking|reranker]] pulls new candidates into the top K.
- **Catalogue changes.** New products enter the top ten even when the search itself is unchanged; a product that keeps its ID keeps its old grade.

## The Two Default Treatments

| Treatment | What it does | Bias |
|---|---|---|
| **Unjudged = irrelevant** | Scores holes as grade 0 | Rewards whichever system's top K happens to be better labelled; penalises a system that finds relevant unlabelled items |
| **Condensed list** (Sakai) | Drops holes and scores the judged results that remain | Treats a top ten with holes as if the holes did not exist; overstated the baseline in the measured case below |

Buckley and Voorhees (2004) showed measures are not robust to large judgment gaps ([doi](https://doi.org/10.1145/1008992.1009000)); Sakai named and studied the condensed list ([doi](https://doi.org/10.1145/1277741.1277756)). Most evaluation tooling silently applies the first — see the missing-value row in [[NDCG Variants]] and the unjudged-documents row in [[Offline Search Evaluation Tools]].

## How Much It Matters: One Measured Case

[[Your judgment list has holes in it]] ([[Russ Cam]], [[Releval]]) puts numbers on it with [[WANDS Dataset|WANDS]] and 346 held-out queries. A tuned lexical query beat [[BM25]] by +0.097 [[NDCG|NDCG@10]] with holes as irrelevant, but by only +0.004 (interval spanning zero) with condensed lists — while top-10 judged coverage had risen from 74% to 89%. An AI judge graded 55% of BM25's holes relevant against 92% of its labelled results, so the truth sat between the two treatments. For a reranker, 78% of the holes were relevant and both treatments undercounted it.

## Filling the Holes

The third option is to grade the holes, usually with an [[LLM as Judge|AI judge]], while keeping every human label:

- In that study, [[Jev]] filling only the unlabelled results (1,461 of 7,709, about eight cents) put the lexical gain at +0.032 — a third of the naive figure — and four different judges agreed within a few thousandths.
- **Filling is not replacing.** The same judge scoring everything with no labels flipped the winner on 65 and 47 queries; filling only holes cut that to 7 and 4.
- **The evidence is mixed.** Abbasiantaeb et al. ([arXiv 2405.05600](https://arxiv.org/abs/2405.05600)) found on a conversational collection that hole-filling could favour or penalise a system, and recommended judging the whole pool instead.
- **The check is circular in one place:** the judge is trusted exactly where no label exists to verify it.

## Practical Rule

Report **judged coverage** (share of top-K results with a grade) next to every metric delta. If coverage moved between the two systems, the delta is partly about the labels; grade the holes, or at least compare both treatments, before believing it.

## Related Concepts

- [[Judgment Lists]] — the thing with holes
- [[Pooling]] — the classic source of holes
- [[NDCG]] · [[NDCG Variants]] · [[NDCG-m]] — metrics whose value depends on the treatment
- [[LLM as Judge]] — the tool for filling holes
- [[Search Evaluation]] — incomplete judgments listed among its pitfalls
- [[Statistical Significance in Search Evaluation]] — a delta's interval can cross zero once holes are handled

## Related Articles

- [[Your judgment list has holes in it]] — the measured WANDS case above
- [[Search golden sets are anything but]] — [[Doug Turnbull]]; missing labels in golden sets
- [[Flavors of NDCG]] — unjudged-as-grade-0 biasing NDCG against new systems
- [[What Is a Judgment List]] — judging only the current system's results as a common mistake

- [[Letting an Agent Change the Search Index]] — [[Andrew Kornilov]]; WANDS tuning with [[Jev]] grading every unlabelled top-10 result and WANDS labels always outranking it; the winning reranker's top 10 rested only 8.7% on judge-only grades, against 17% for the original query

## People

- [[Russ Cam]]
