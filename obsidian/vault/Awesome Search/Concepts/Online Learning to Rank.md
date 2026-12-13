---
title: "Online Learning to Rank"
type: concept
aliases: ["OLTR", "online LTR", "PDGD", "Pairwise Differentiable Gradient Descent"]
tags: [concept, learning-to-rank, ranking, implicit-feedback, clicks]
created: 2026-12-13
---

# Online Learning to Rank

## Definition

**Online Learning to Rank (OLTR)** trains a ranker in production from users' queries and their
interactions with result pages — usually clicks — iteratively updating it as interactions arrive,
instead of training offline on editorial relevance labels. It sidesteps the cost and time of
annotation, the mismatch between an editor's reading of intent and the user's, and intents that
shift over time.

---

## Methods

- **PDGD (Pairwise Differentiable Gradient Descent)** — infers pairwise preferences from clicks
  and updates the ranker with a differentiable pairwise gradient; reported to learn faster and
  converge to higher effectiveness than earlier OLTR methods.
- **Federated OLTR** — moves search and learning onto user devices so the server never sees
  queries or clicks. See [[Federated Online Learning to Rank]].

## Evaluation

Research OLTR uses standard [[Learning to Rank]] datasets with simulated users: [[Click Models]]
generate clicks, and both **offline** performance (nDCG@10 of the learned ranker on held-out
queries) and **online** performance (discounted cumulative nDCG of the rankings shown during
training) are reported.

## Privacy

In the usual centralised form the search service holds the index, the queries and the clicks, so
user privacy is limited. Federated OLTR with [[Differential Privacy]] is the response studied in
[[Effective and Privacy-preserving Federated Online Learning to Rank]].

## Related Concepts

- [[Learning to Rank]] — the offline, label-trained counterpart
- [[Click Models]] — simulate users in OLTR experiments
- [[Interleaving]] — online comparison from the same click signal
- [[Federated Online Learning to Rank]] · [[Differential Privacy]]

## Related Articles

- [[Effective and Privacy-preserving Federated Online Learning to Rank]]
