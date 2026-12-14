---
title: "Your judgment list has holes in it"
type: article
tags: [article, search-evaluation, judgment-lists, llm-judge, e-commerce, experiment]
source: "https://releval.co/blog/your-judgment-list-has-holes/"
author:
  - "[[Russ Cam]]"
published: 2026-12-14
created: 2026-12-14
concepts:
  - "[[Unjudged Documents]]"
  - "[[Judgment Lists]]"
  - "[[NDCG]]"
  - "[[LLM as Judge]]"
  - "[[Pooling]]"
  - "[[Reranking]]"
  - "[[BM25]]"
  - "[[Statistical Significance in Search Evaluation]]"
topics:
  - "[[Offline Search Evaluation Tools]]"
  - "[[E-commerce Search]]"
tools:
  - "[[Releval]]"
  - "[[Jev]]"
  - "[[Elasticsearch]]"
datasets:
  - "[[WANDS Dataset]]"
---

# Your judgment list has holes in it

**Source:** https://releval.co/blog/your-judgment-list-has-holes/
**Author:** [[Russ Cam]] ([[Releval]]) · 2026-12-14

## Summary

A worked case study in how [[Unjudged Documents|unjudged results]] ("holes") distort an offline comparison. A tuned product search lifted [[NDCG|NDCG@10]] from 0.58 to 0.68 on [[WANDS Dataset|WANDS]], but top-10 judgment coverage rose at the same time, from 74% to 89%. The post asks how much of the 0.10 was better search and how much was better luck with the labels, and ends with the lift shrinking to 0.032 once the holes are graded.

## Setup

- **Corpus and labels:** WANDS, about 43,000 Wayfair products with three-level labels (Exact / Partial / Irrelevant), indexed in [[Elasticsearch]].
- **Four versions:** V0 plain [[BM25]]; V1 a tuned lexical query (field weights, phrase boost); V2 V1 plus a boost on matching product attributes; V3 V2 with a neural [[Reranking|reranker]] over the top results.
- **Protocol:** tuning on one query set, evaluation on 346 held-back queries, comparisons written down before running them.

## Two Treatments, Two Answers

[[Releval]] counts unjudged results as not relevant by default, so a version that pulls more labelled products into its top ten scores higher regardless of quality. The alternative is to drop unjudged results and score what remains — what Sakai called a **condensed list**. Across the 346 queries the two treatments disagree sharply:

| Comparison | Unjudged = irrelevant | Condensed list |
|---|---|---|
| V1 vs V0 | +0.0970 (95% CI +0.0702 to +0.1230) | +0.0043 (−0.0164 to +0.0229) |
| V3 vs V2 | +0.0527 (+0.0325 to +0.0723) | +0.0561 (+0.0389 to +0.0742) |

Single queries show why. For *chair pillow cushion*, five of V0's top ten were unlabelled: V0 vs V1 is 0.54 vs 1.00 with holes as irrelevant, 1.00 vs 1.00 condensed, 0.81 vs 1.00 with holes graded by an AI judge. For *pedistole sink*, V3 pulled three pedestal sinks from ranks 139–170 into its top three, all unlabelled — the reranker went from −0.19 (holes irrelevant) to +0.73 (holes graded). Holes also appear without any search change, when new products enter the top ten.

## What Was in the Holes

V0 had 880 unjudged top-ten results. An AI judge (median of three) graded 55% of them relevant, against 92% of human-labelled results. So neither default is right: counting holes as irrelevant undercounts them, dropping them overstates the system. For V3, 78% of its 364 unlabelled top-ten results were judged relevant, so both simple treatments undercount the reranker.

## Filling Only the Holes

The method keeps the human labels and has an AI judge grade only results without one. Releval's judgment precedence makes this explicit: a member's own grade first, then a people-made list, then an in-app AI judge, then a model-made list. The judge was [[Jev]], set to grade only results without a human grade: 1,461 of 7,709 results, for about eight cents.

- **V1 vs V0 fell to +0.032** (95% CI +0.007 to +0.057) — about a third of the original estimate. Queries where V1 looked worse went from 72 to 107; the P@10 gain fell from +0.137 to +0.043.
- **V3 vs V2 rose to +0.081** (+0.060 to +0.101), 165 queries improved, 75 regressed — at a p95 latency of about 830 ms with the reranker against under 30 ms without.
- **The choice of judge barely mattered.** Four judges — Jev and Luna (decision models), Sol (a chat model) and Qwen run on the author's own infrastructure — kept the V1 gain within +0.031 to +0.038 and the V3 gain within +0.072 to +0.087, every interval above zero. The human labels do most of the work.

Jev agreed with the WANDS label on 77% of results on the three-level scale; Luna agreed less often and was stricter.

## Filling Holes Is Not Replacing Labels

With Jev alone and the labels left out, V1 vs V0 became −0.0004 and V3 vs V2 +0.149, and Jev picked the opposite winner on 65 (V1) and 47 (V3) queries. Filling only the holes cut those flips to 7 and 4. An AI judge good enough to fill gaps is not necessarily good enough to replace the labels. The post contrasts this with Abbasiantaeb and colleagues ([arXiv 2405.05600](https://arxiv.org/abs/2405.05600)), who found on a conversational collection that hole-filling could favour or penalise a system and recommended grading the whole pool — the opposite direction from this result, so both are worth checking on your own data.

Reviewing five of the largest judge-vs-label disagreements among the 6,248 labelled results, the author sides with the judge on all five — two WANDS labels too harsh (a peel-and-stick wall panel for *wainscoting ideas*, a drum coffee table for *unique coffee tables*), three too generous (an area rug for *burnt orange curtains*, among others). So label noise cuts both ways ([[Inter-Annotator Agreement]]).

## Caveats the Author Gives

- The judge is trusted exactly where there is no label to check it, and its agreement figures come from labelled results that may be easier.
- The search was tuned on this catalogue, so the results may not transfer.
- All four judges used the same prompt and may share mistakes.

## References

- Buckley and Voorhees (2004), measures not robust to large judgment gaps: https://doi.org/10.1145/1008992.1009000
- Sakai, the condensed list: https://doi.org/10.1145/1277741.1277756
- Abbasiantaeb et al.: https://arxiv.org/abs/2405.05600
- WANDS: https://github.com/wayfair/WANDS
- Releval judged coverage: https://releval.co/docs/evaluations/running-evaluations/#judged-coverage
- Releval judgment precedence: https://releval.co/docs/judgment-lists/#precedence
- Releval AI judge agreement: https://releval.co/docs/ai-judges/agreement/

## Related Concepts

- [[Unjudged Documents]] — the problem the post measures
- [[Judgment Lists]] · [[Pooling]] — where the holes come from
- [[LLM as Judge]] — used to fill holes, not replace labels
- [[NDCG]] · [[Precision and Recall]] — the metrics that moved
- [[Statistical Significance in Search Evaluation]] — every comparison reported with a 95% interval
- [[Inter-Annotator Agreement]] — judge-vs-label disagreements where the label was wrong

## Related Notes

- [[Releval]] — the platform; its default and precedence rules
- [[Jev]] — the gap-filling judge
- [[WANDS Dataset]] — the corpus
- [[Search golden sets are anything but]] — [[Doug Turnbull]]; missing labels in golden sets, from the metric side
- [[Offline Search Evaluation Tools]]

## People

- [[Russ Cam]]
