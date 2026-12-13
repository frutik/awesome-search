---
title: "How Conversational AI Changes E-commerce Search (Series)"
type: article
aliases: ["Extracting usage intents from customer reviews", "From finding products to finding solutions"]
tags: [article, ecommerce-search, conversational-search, usage-intent, customer-reviews, information-extraction, knowledge-graph, series]
source:
  - "https://awesomesearch.substack.com/p/how-conversational-ai-changes-e-commerce"
  - "https://awesomesearch.substack.com/p/extracting-usage-intents-from-customer"
author:
  - "[[Andrew Kornilov]]"
published: 2026-12-12
created: 2026-12-13
series: "How Conversational AI Changes E-commerce Search (Parts 1–2)"
concepts:
  - "[[Usage Intent]]"
  - "[[Search Intent]]"
  - "[[Conversational Search]]"
  - "[[Listwise Relevance Evaluation]]"
  - "[[NDCG]]"
  - "[[BlitzRank]]"
  - "[[Knowledge Graph Search]]"
topics:
  - "[[E-commerce Search]]"
  - "[[Conversational and Agentic Search]]"
companies:
  - "[[Shopify]]"
datasets:
  - "[[Amazon Reviews 2023]]"
---

# How Conversational AI Changes E-commerce Search (Series)

**Author:** [[Andrew Kornilov]] (Awesome Search newsletter)
**Published:** 2026-12-12
**Part 1:** [How Conversational AI Changes E-commerce Search — From finding products to finding solutions](https://awesomesearch.substack.com/p/how-conversational-ai-changes-e-commerce)
**Part 2:** [Extracting usage intents from customer reviews — experiments and findings](https://awesomesearch.substack.com/p/extracting-usage-intents-from-customer)

## Summary

A two-part series. Part 1 argues that conversational interfaces change the question e-commerce
search has to answer — from *which product is the customer looking for* to *what is the customer
trying to accomplish* — and that catalogs, retrieval and evaluation are not built for the second
question. Part 2 tests one source of the missing knowledge: it extracts [[Usage Intent|usage
intents]] from [[Amazon Reviews 2023|Amazon customer reviews]] with a small local language model
and reports what comes out.

---

## Part 1 — From finding products to finding solutions

### What changes when search becomes a conversation

- Papenmeier et al. ([CHIIR 2021](https://arxiv.org/abs/2302.06349), 139 participants): a
  chat-style interface raised product attributes mentioned by 84% and natural-language phrasing by
  139% compared with a standard search bar.
- Papenmeier, Frummet and Kern ([CHIIR 2022](https://andrea.papenmeier.io/res/papers/2022_CHIIR_Mhm.pdf)):
  in recorded sales conversations, many shoppers did not know which technical features their use
  case needed.
- [Google, 2026](https://blog.google/products-and-platforms/products/search/ai-mode-us-insights/):
  queries in AI Mode are on average three times as long as traditional queries.

### The problems it brings

1. **Catalogs describe what a product is, not what it is for.** Even the
   [Shopify Standard Product Taxonomy](https://github.com/Shopify/product-taxonomy) ([[Shopify]])
   carries usage only as thin attributes — Activity, Best uses, Age group.
2. **Suitability depends on properties, not categories.** Whether clothing works for winter hiking
   depends on thermal insulation, moisture management, wind resistance and breathability.
3. **Category-first retrieval hides alternative solutions.** "Improve my sleep during hot summer
   nights" spans cooling pillows, breathable bedding, fans, air conditioners, blackout curtains and
   mattress toppers.
4. **Relevance becomes a property of the result set.** Pointwise [[NDCG]] scores ten near-identical
   products the same as ten different solutions; [[Listwise Relevance Evaluation|listwise LLM
   judging]] and [[BlitzRank]] are the newer line of work, with Godfrey et al.
   ([2025](https://arxiv.org/abs/2505.19334)) finding fine-grained pointwise scoring closes much of
   the gap on standard benchmarks. See [[Frontier of Search 2026 Part 2]].
5. **A language model on top does not fill the gap** — it cannot recommend relationships the
   catalog never recorded.

### Directions

- **[[Usage Intent]] as its own catalog dimension**, building on FolkScope
  ([Findings of ACL 2023](https://aclanthology.org/2023.findings-acl.76), purchase-intention graph
  from co-purchase data), Amazon's COSMO ([SIGMOD 2024](https://doi.org/10.1145/3626246.3653398),
  reported to run in Amazon search), Zhou et al. ([EMNLP 2024](https://arxiv.org/abs/2402.14901),
  intent as how a customer uses a product), and review-mining work by Lahiri et al.
  ([2017](https://aclanthology.org/I17-1040/)) and Suryadi and Kim
  ([2019](https://doi.org/10.1017/DSI.2019.257)).
- **Linking intents to properties** — illustrative relations such as merino wool *provides* thermal
  insulation, thermal insulation *supports* cold-weather activities, winter hiking *requires*
  thermal protection. A [[Knowledge Graph Search|knowledge graph]] shape.
- **Cross-category discovery through shared intents.** A plain text match on "camp" over 500
  reviews each of 250 product types finds camping mentions in tents and sleeping bags (120 each),
  chairs (56), hunting knives (25), coolers (19) and down to slippers and string lights — noisy
  ("summer camp", a brand name) but already crossing categories.
- **Infrastructure has to evolve layer by layer** — enrichment, extraction, representation, query
  understanding, retrieval, ranking, evaluation — with lexical, vector, hybrid retrieval and
  reranking still essential underneath.

---

## Part 2 — Extracting usage intents from customer reviews

### Setup

[[Amazon Reviews 2023]] (McAuley Lab; about 571 million reviews, metadata for 48 million
products). The broad sample takes the 50 product types with the most products per category and 500
random reviews each, 125,000 reviews in all. The usage-intent experiment uses 10 outdoor types from
Sports & Outdoors — tents, sleeping bags, daypacks, hydration packs, coolers, jackets, gloves, water
bottles, chairs, fishing hats — 5,000 reviews.

### Why reviews

Metadata says what a product is; reviews record what people did with it — actual uses,
alternative applications, limitations, compatibility, conditions and failed attempts. The proposed
pipeline: extract product properties → extract intents, experiences and outcomes from reviews →
relate properties to outcomes → normalise → aggregate evidence → validate with confidence → build a
knowledge graph. Reviews are not objective truth, and repeated observations do not establish
causality.

### First attempt: c-TF-IDF

Class-based TF-IDF on one- and two-word phrases per product type. For tents it surfaced parts
("rain fly", "stakes", "vestibule"), brands and spelling variants; for water bottles, "straw",
"lid", "leak". Useful as a description of what reviews discuss, a failure as usage intent.

### Second attempt: a local language model

Qwen3.5-9B (4-bit) on vLLM, temperature 0, JSON-schema-constrained output, reasoning off, one GPU.
Each extracted use has a **kind** (activity, situation, problem, goal, user, compatibility), an
**outcome** (worked, failed, partly, unknown), the properties it held **because** of, a
**condition**, and a verbatim **quote**. Prompt rules forbid inferring use from product type alone
and ignore shipping, price and seller. A grounding check keeps a use only if its quote appears in
the review; it removed 9% of uses. About an hour for 5,000 reviews on a shared GPU.

### Results

- **58%** of the 5,000 reviews state at least one use; **91%** of 5,178 extracted uses pass the
  quote check.
- Tents: 316 of 500 reviews (63%) state a use. Camping appears in 70 reviews — worked 46, failed 15.
- **Camping crosses categories:** 230 products in nine of the ten types carry a camping use —
  tents, sleeping bags, chairs, coolers, daypacks and on to water bottles, gloves and a fishing hat.
- **Outcomes depend on the intent:** "stay warm" worked in 34 of 36 mentions; "beach" failed in 7 of
  21; "sleeping" failed in 10 of 41.
- **The raw list needs normalisation:** tents alone produced 173 distinct activity wordings and 82
  situations; "traveling" and "travel" are one intent; "setting up tent" (45 reviews) is an
  interaction, not an intent; "kids", "son", "husband" point to a family or gift intent.

### What it does and does not show

Qualifiers sit in the same sentence as the use, and failures are as informative as successes.
"Camping" is too coarse to retrieve on; normalisation is the next bottleneck. With 500 reviews per
type, most products have one to three reviews in the sample. A second run over all 125,000 reviews
added rules to count short positive reviews and never extract price, shipping or customer service —
price-like mentions still came to about 8,800, almost 4% of all mentions, so that rule now runs as a
code filter. The quote check confirms a quote exists, not that it was read correctly; human review
is still needed.

The next part is announced as covering storage and indexing — fields on each product versus a
separate intent index — and matching free-text needs to intents.

## Related Concepts

- [[Usage Intent]] — the dimension the series argues catalogs are missing
- [[Search Intent]] — the query-side notion usage intent extends
- [[Conversational Search]] — the interface shift that exposes the gap
- [[Listwise Relevance Evaluation]] · [[NDCG]] · [[BlitzRank]] — relevance as a property of the result set
- [[Knowledge Graph Search]] — the representation proposed for intent–property links

## Related Notes

- [[E-commerce Search]] · [[Conversational and Agentic Search]]
- [[Amazon Reviews 2023]] — the dataset
- [[Shopify]] — Standard Product Taxonomy
- [[Frontier of Search 2026 Part 2]]

## People

- [[Andrew Kornilov]]
