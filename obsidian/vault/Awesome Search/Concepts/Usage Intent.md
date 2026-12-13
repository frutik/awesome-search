---
title: "Usage Intent"
type: concept
aliases: ["usage intents", "usage-centric intent", "purchase intention", "product usage intent", "intent-centric discovery"]
tags: [concept, ecommerce-search, query-understanding, catalog-enrichment, knowledge-graph]
created: 2026-12-13
---

# Usage Intent

## Definition

**Usage intent** is what a customer intends to *do* with a product — the activity, situation,
problem or goal it is bought for — as opposed to what the product *is*. Where [[Search Intent]]
classifies a query (navigational, informational, transactional), usage intent describes a need
that may be served by products from several unrelated categories. Zhou et al.
([EMNLP 2024](https://arxiv.org/abs/2402.14901)) frame intent in e-commerce this way: as how a
customer uses a product.

---

## Why it matters for e-commerce search

- **[[Conversational Search]] surfaces it.** Shoppers talking to a chat interface describe goals
  and situations ("improve my sleep during hot summer nights") rather than product names.
- **Catalogs rarely carry it.** Product data describes categories and specifications; taxonomies
  such as Shopify's hold usage only as thin attributes like Activity or Best uses.
- **It crosses categories.** One intent (camping, staying warm, the beach) is served by tents,
  sleeping bags, chairs, coolers and clothing, so category-first retrieval hides alternatives.
- **Suitability runs through properties.** An intent is met through product properties (thermal
  insulation, moisture management), which suggests linking intents to properties in a
  [[Knowledge Graph Search|knowledge graph]].

## Sources of usage knowledge

- **Behavioural data** — FolkScope ([Findings of ACL 2023](https://aclanthology.org/2023.findings-acl.76))
  builds a purchase-intention graph from co-purchase data; Amazon's COSMO
  ([SIGMOD 2024](https://doi.org/10.1145/3626246.3653398)) scales it to search and purchase
  behaviour.
- **Customer reviews** — reviews record actual uses, outcomes and conditions. An experiment on
  [[Amazon Reviews 2023]] with a 9B local model found 58% of 5,000 outdoor-product reviews state at
  least one use, with outcomes (worked / failed) attached; the raw intents need heavy
  normalisation before they can be retrieved on.

## Related Concepts

- [[Search Intent]] — query-level intent classification
- [[Conversational Search]] · [[Conversational and Agentic Search]]
- [[Knowledge Graph Search]] — representing intent–property relations
- [[Listwise Relevance Evaluation]] — judging whether a result set covers different solutions
- [[Query Understanding]]

## Related Articles

- [[How Conversational AI Changes E-commerce Search (Series)]] — [[Andrew Kornilov]]; the case for usage intent as a catalog dimension, and extraction from reviews

## Topics

- [[E-commerce Search]]
