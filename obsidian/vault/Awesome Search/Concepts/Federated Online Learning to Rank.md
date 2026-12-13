---
title: "Federated Online Learning to Rank"
type: concept
aliases: ["FOLTR", "federated OLTR", "FPDGD", "FOLtR-ES", "federated learning to rank"]
tags: [concept, learning-to-rank, federated-learning, privacy, differential-privacy]
created: 2026-12-13
---

# Federated Online Learning to Rank

## Definition

**Federated Online Learning to Rank (FOLTR)** is [[Online Learning to Rank]] in which the
searchable data, the user's queries and their clicks never leave the user's device. Search runs
locally; each client improves its copy of the ranker from its own interactions and sends only the
model update to a central server, which aggregates updates from many clients into a global ranker
and sends it back. It is distinct from [[Federated Search]], which merges results from several
search backends.

---

## Methods

- **FOLtR-ES** — the first federated OLTR method; uses evolution strategies to make client rankers
  explore, with a parametric privacy mechanism. Shown to work mainly on small datasets such as
  MQ2007.
- **FPDGD** — Pairwise Differentiable Gradient Descent run under Federated Averaging, with
  [[Differential Privacy|ε-differential-privacy]] noise added to clipped weights. Outperforms
  FOLtR-ES, most clearly on the larger MSLR-WEB10k.

## Trade-offs

- **Slower learning per interaction.** The global model updates only after clients × batch
  interactions, so a federated ranker trails a centralised one at the same number of updates.
- **Privacy noise needs scale.** Differential-privacy noise barely matters with 100–1,000 clients
  but stops convergence when only a handful contribute.
- **Model updates are not automatically private.** Parameters can be attacked to reveal training
  data, which is why the noise is added.

## Related Concepts

- [[Online Learning to Rank]] · [[Learning to Rank]]
- [[Differential Privacy]]
- [[Click Models]]

## Related Articles

- [[Effective and Privacy-preserving Federated Online Learning to Rank]] — Wang, Liu, Zhuang, [[Guido Zuccon]]; FPDGD

- [[Local Differential Privacy for Search]] — [[Andrew Kornilov]]; cites FPDGD as evidence that privacy-preserving LTR is worth pursuing

## People

- [[Guido Zuccon]]
