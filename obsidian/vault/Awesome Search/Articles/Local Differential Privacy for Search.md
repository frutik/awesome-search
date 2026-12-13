---
title: "Local Differential Privacy for Search: Can We Improve Search Without Knowing Who Searched for What?"
type: article
aliases: ["LDP for Search", "Local Differential Privacy for Search"]
tags: [article, privacy, differential-privacy, local-differential-privacy, vector-search, search-analytics, learning-to-rank, linkedin]
source: "https://www.linkedin.com/pulse/local-differential-privacy-search-can-we-improve-without-kornilov-6iwye/"
author:
  - "[[Andrew Kornilov]]"
published: 2026-12-13
created: 2026-12-13
concepts:
  - "[[Differential Privacy]]"
  - "[[Federated Online Learning to Rank]]"
  - "[[Learning to Rank]]"
  - "[[Click Signals]]"
  - "[[Hybrid Search]]"
  - "[[Dense Vector Retrieval]]"
tools:
  - "[[User Behavior Insights]]"
  - "[[Metarank]]"
  - "[[Quepid]]"
datasets:
  - "[[WANDS Dataset]]"
  - "[[Amazon ESCI Dataset]]"
people:
  - "[[Jeff Zemerick]]"
---

# Local Differential Privacy for Search: Can We Improve Search Without Knowing Who Searched for What?

**Author:** [[Andrew Kornilov]]
**Source:** https://www.linkedin.com/pulse/local-differential-privacy-search-can-we-improve-without-kornilov-6iwye/
**Published:** 2026-12-13
**Prompted by:** [[Jeff Zemerick]]'s [Local Differential Privacy for Search](https://github.com/jzonthemtn/ldp-for-search) project, presented at OpenSearchCon North America 2026

## Summary

An essay asking whether search relevance can keep improving without accumulating sensitive data
about individual users. It separates three problems — privacy-preserving **retrieval**,
**analytics** and **[[Learning to Rank]]** — and concludes that
[[Differential Privacy|local differential privacy]] (LDP) is a poor fit for live retrieval in a
hybrid system but a promising one for search analytics, [[User Behavior Insights]] and LTR
features. The author notes the piece surveys existing research and possible applications rather
than reporting reproduced experiments.

---

## Embeddings are not anonymous

Swapping query text for dense vectors does not buy privacy: embeddings preserve meaning by design.
[Text Embeddings Reveal (Almost) As Much As Text](https://aclanthology.org/2023.emnlp-main.765/)
(EMNLP 2023) reconstructed 92% of 32-token inputs exactly from their embeddings, under specific
experimental conditions. Even ordinary e-commerce queries can reveal health, finances,
relationships or purchase plans.

## What local differential privacy changes

Central differential privacy trusts a collector to add noise before publishing aggregates. **Local**
differential privacy adds the randomness on the user's device, so the collector never receives the
original data; with enough randomized reports it can still estimate population-level statistics.
The trust boundary moves. Google applied the idea in 2014 with
[RAPPOR](https://research.google/pubs/rappor-randomized-aggregatable-privacy-preserving-ordinal-response/).

## LDP applied to vector search

Zemerick's prototype: embed the query locally, reduce its dimensionality, add calibrated noise, send
the noisy vector to an unmodified engine for ordinary [[Dense Vector Retrieval|vector retrieval]].

The catch is that what is hidden from the engine is often what it needs. Noise may keep "bed" but
lose "solid oak platform bed with storage"; an iPhone 17 and an iPhone 17 case are different
intents. Adding random noise is also not the same as a formal differential-privacy guarantee, and
the prototype's noise calibration deserves further scrutiny.

## Why hybrid search undoes it

A real e-commerce pipeline also runs lexical retrieval, query understanding, attribute extraction,
cross-encoder reranking, LTR and personalization — most of which need the original query. Sending it
for [[BM25]] or a cross-encoder bypasses the noise on the embedding, and clicks, purchases, session
ids, logs and monitoring can each reveal intent on their own. LDP is a mechanism, not a privacy
architecture. See [[Hybrid Search]].

## Where it fits: search analytics

Engines need individual queries to serve individuals; relevance engineers mostly need aggregates —
query frequency, product and category popularity, CTR and conversion, query–product interactions.
Independent noise cancels out over enough observations, which favours high-traffic sites, but long
tail queries and products may never collect enough. Categorical signals suit dedicated
frequency-estimation protocols
([Wang et al., USENIX Security 2017](https://www.usenix.org/conference/usenixsecurity17/technical-sessions/presentation/wang-tianhao))
better than embeddings.

## Privacy-preserving learning to rank

Could tools like [[Metarank]] build ranking features from privatized aggregates — query–product
affinity, category engagement, popularity and its trend, click and conversion probabilities —
instead of individual histories? What gets harder: session features, individual personalization,
impression–click attribution and position-bias correction, and joint relationships between signals
(how often a product was clicked *for a given query*). Federated work such as
[[Effective and Privacy-preserving Federated Online Learning to Rank]] suggests the direction is
worth pursuing.

## A proposed architecture

Split the system in two. **Live retrieval** receives the original query and uses every retrieval and
ranking mechanism. **Behavioural collection** applies privacy mechanisms on the client to selected
signals and sends them to separate analytics infrastructure that produces aggregate ranking
features without individual histories. This protects the analytics pipeline, not the live request,
so logging, monitoring and retention still need control.

## How it could be evaluated

- **Retrieval quality** under dimensionality reduction and noise, on [[WANDS Dataset|WANDS]] or
  [[Amazon ESCI Dataset|Amazon ESCI]].
- **Privacy** — how much can be recovered from randomized embeddings and repeated observations.
- **Signal recovery** — accuracy of aggregate statistics across traffic volumes and privacy settings.
- **LTR** — conventional vs privacy-preserving behavioural features, compared in [[Quepid]].

## Further reading (from the article)

- [LDP for Search](https://github.com/jzonthemtn/ldp-for-search) — Jeff Zemerick
- [Text Embeddings Reveal (Almost) As Much As Text](https://aclanthology.org/2023.emnlp-main.765/)
- [RAPPOR](https://research.google/pubs/rappor-randomized-aggregatable-privacy-preserving-ordinal-response/) — Google Research
- [Locally Differentially Private Protocols for Frequency Estimation](https://www.usenix.org/conference/usenixsecurity17/technical-sessions/presentation/wang-tianhao)
- [Sanitizing Sentence Embeddings (and Labels) for Local Differential Privacy](https://doi.org/10.1145/3543507.3583512)
- [Private Web Search with Tiptoe](https://github.com/ahenzinger/tiptoe)
- [[Effective and Privacy-preserving Federated Online Learning to Rank]]

## Related Concepts

- [[Differential Privacy]] — the local variant is the subject
- [[Federated Online Learning to Rank]] — the federated alternative for LTR
- [[Learning to Rank]] · [[Click Signals]] — the behavioural data at stake
- [[Hybrid Search]] · [[Dense Vector Retrieval]] — why noisy embeddings alone do not protect the query

## Related Notes

- [[User Behavior Insights]] · [[Metarank]] · [[Quepid]]
- [[WANDS Dataset]] · [[Amazon ESCI Dataset]]

## People

- [[Andrew Kornilov]]
- [[Jeff Zemerick]]
