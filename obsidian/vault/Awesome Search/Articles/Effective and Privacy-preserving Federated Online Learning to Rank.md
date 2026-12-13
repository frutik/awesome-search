---
title: "Effective and Privacy-preserving Federated Online Learning to Rank"
type: article
aliases: ["FPDGD paper", "Wang et al. 2021 FPDGD"]
tags: [article, paper, online-learning-to-rank, federated-learning, differential-privacy, privacy, click-models]
source: "https://ielab.io/publications/wang-2021-FPDGD.html"
author:
  - "Shuyi Wang"
  - "Bing Liu"
  - "Shengyao Zhuang"
  - "[[Guido Zuccon]]"
published: 2021-07-11
created: 2026-12-13
venue: "ICTIR 2021"
doi: "https://doi.org/10.1145/3471158.3472236"
concepts:
  - "[[Federated Online Learning to Rank]]"
  - "[[Online Learning to Rank]]"
  - "[[Differential Privacy]]"
  - "[[Learning to Rank]]"
  - "[[Click Models]]"
  - "[[NDCG]]"
---

# Effective and Privacy-preserving Federated Online Learning to Rank

**Authors:** Shuyi Wang, Bing Liu, Shengyao Zhuang, [[Guido Zuccon]] (The University of Queensland — ielab)
**Venue:** ICTIR 2021 · [DOI 10.1145/3471158.3472236](https://doi.org/10.1145/3471158.3472236)
**Links:** [paper page](https://ielab.io/publications/wang-2021-FPDGD.html) · [PDF](https://ielab.io/publications/pdfs/wang2021fpdgd.pdf) · [code](https://github.com/ielab/fpdgd-ictir2021) · [talk](https://youtu.be/akT2EFBTs3g)

## Summary

[[Online Learning to Rank]] (OLTR) learns a ranker from live user interactions such as clicks
instead of editorial labels — but in its usual centralised form the search service holds the
index, the queries and the clicks, so it cannot protect user privacy. This paper proposes
**FPDGD**, a [[Federated Online Learning to Rank|federated OLTR]] method: search and learning
happen on the user's device, and only model updates go to a server. It adapts Pairwise
Differentiable Gradient Descent (PDGD) to the Federated Averaging framework and adds a
[[Differential Privacy|differential-privacy]] noise-adding clipping step.

---

## Method

- **PDGD on each client.** Each client holds a copy of the global linear ranker, processes its
  own batch of B queries, and updates locally with PDGD gradients from its clicks.
- **Federated Averaging.** Clients send updated weights, not data; the server averages them into
  the next global ranker and sends it back.
- **ε-differential privacy.** Because PDGD's sensitivity is unknown, weights are clipped to a bound
  set by a sensitivity hyper-parameter Δ, then Laplace noise (scale Δ/ε) is added. The noise is
  split across clients: each adds the difference of two Gamma random variables, so the sum over all
  clients is Laplace. Lower ε means stronger privacy.

## Setup

- **Datasets:** MQ2007 (small, three relevance levels) and MSLR-WEB10k (larger, 136 features).
- **Simulation:** clicks from [[Click Models|cascade click models]] in perfect, navigational and
  informational variants; SERPs of 10 documents.
- **Federation:** 1,000 clients. MQ2007 — 4 queries per client per update, 4 million queries,
  1,000 global updates. MSLR-WEB10k — 2 queries per client, 400,000 queries, 200 global updates.
- **Privacy:** ε ∈ {1.2, 2.3, 4.5, 10}, with Δ chosen by grid search.
- **Baselines:** centralised PDGD, and FOLtR-ES — at the time the only other federated OLTR
  method, which uses evolution strategies and was previously shown to work mainly on small
  datasets.
- **Metrics:** offline [[NDCG|nDCG@10]] and online (discounted cumulative) nDCG; MaxRR also
  reported for comparability with FOLtR-ES.

## Findings

- **FPDGD beats FOLtR-ES on offline performance across datasets, click models and privacy
  levels.** On MSLR-WEB10k online performance the gap is large at every ε — e.g. 54.6 vs 39.4–41.1
  under perfect clicks. On MQ2007 online performance the result is mixed: FOLtR-ES wins under
  navigational clicks and at the strictest ε.
- **Federation costs learning speed, not the ceiling.** With the same number of updates FPDGD trails
  centralised PDGD, because PDGD updates after every query while FPDGD waits for clients × batch
  interactions (2,000 per update on MSLR-WEB10k).
- **More robust to privacy settings** than FOLtR-ES.
- **Differential privacy needs enough clients.** With 10 clients (20 queries per update) the noise
  stops the global model converging; with 100 or 1,000 clients it has little to no effect. Beyond
  a point, adding clients changes little.
- **Larger local batches help** offline performance, with models converging after enough updates.

## Related Concepts

- [[Federated Online Learning to Rank]] — the setting this paper defines a method for
- [[Online Learning to Rank]] — the centralised starting point
- [[Differential Privacy]] — the privacy guarantee added to the updates
- [[Learning to Rank]] · [[Click Models]] · [[NDCG]]

## People

- [[Guido Zuccon]]
