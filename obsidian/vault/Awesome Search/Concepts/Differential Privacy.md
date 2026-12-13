---
title: Differential Privacy
type: concept
aliases:
  - DP
  - ε-differential privacy
  - epsilon-differential privacy
  - Laplace mechanism
  - privacy budget
  - Local Differential Privacy
  - LDP
tags:
  - concept
  - privacy
  - federated-learning
created: 2026-12-13
---

# Differential Privacy

## Definition

A randomised mechanism is **ε-differentially private** if, for any two datasets that differ in a
single record, the probability of any output changes by at most a factor of e^ε. The parameter ε
is the **privacy budget**: the lower it is, the stronger the guarantee, and the more noise must be
added.

---

## The Laplace mechanism

A function's **global sensitivity** Δ is the largest change one record can cause in its output.
Adding noise drawn from a zero-mean Laplace distribution with scale Δ/ε to the output gives
ε-differential privacy. When Δ is not known in advance, outputs can be **clipped** to a chosen
bound so that the sensitivity holds by construction.

## In search and ranking

- **Federated learning to rank** — model updates shared by clients can leak information about the
  training data, so noise is added before they leave the device. In
  [[Federated Online Learning to Rank]] each client adds part of the Laplace noise (a difference of
  Gamma variables) so the aggregate is Laplace-distributed; the noise has little effect with
  hundreds of clients and prevents convergence with ten.

- **Local differential privacy (LDP)** — the noise is added on the user's device before anything is
  sent, so the collector never sees the original data and estimates population statistics from many
  randomized reports; Google's RAPPOR (2014) is the early deployment. Applied to search, noisy query
  embeddings hide the very details relevance depends on and are bypassed by any lexical or
  cross-encoder stage that sees the raw query, which makes search **analytics** and aggregate
  [[Learning to Rank|LTR]] features the more promising target — see
  [[Local Differential Privacy for Search]].
- **Embeddings are not private by themselves** — a 2023 study reconstructed 92% of 32-token inputs
  exactly from their embeddings under specific conditions.

## Related Concepts

- [[Federated Online Learning to Rank]]
- [[Online Learning to Rank]]

## Related Articles

- [[Effective and Privacy-preserving Federated Online Learning to Rank]]

- [[Local Differential Privacy for Search]] — [[Andrew Kornilov]]; LDP for retrieval vs analytics vs LTR, prompted by [[Jeff Zemerick]]'s prototype
