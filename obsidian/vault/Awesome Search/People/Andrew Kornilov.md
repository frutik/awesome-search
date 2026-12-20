---
type: person
title: Andrew Kornilov
aliases:
  - Kornilov
  - frutik
tags:
  - person
  - search-practitioner
blog: https://frutik.medium.com/
created: 2026-06-28
website: https://frutik.nl/
---

# Andrew Kornilov

Search practitioner and writer focused on e-commerce search, retrieval, and relevance evaluation. Blogs at [frutik.medium.com](https://frutik.medium.com/) and maintains the *Awesome Search* knowledge base. Known for a hands-on, "what actually breaks" style — documenting the hacks and dead ends involved in bending evaluation tooling like [[Quepid]] toward vector and image search, and more recently for survey work that takes an evaluation question apart rather than answering it as posed.

## Known For
- The four-level framing of judge agreement — label, score, ranking, decision — in [[Do LLM Judges Actually Agree With Us]], arguing that "do LLM judges agree with humans" is a malformed question because the levels do not move together
- A multi-part, hands-on series on adapting [[Quepid]] for [[Vector Search Evaluation]]
- Building [quepid-api-unofficial](https://github.com/frutik/quepid-api-unofficial) — an unofficial stateless HTTP API wrapper for Quepid
- Building [[django-dice]] — a Python/Django implementation of [[DICE]] for e-commerce preference inference, extending it toward implicit behavioural signals and user-inspectable preferences
- Contributing fixes to Quepid

- Arguing, in reply to [[Andreas Wagner]]'s critique of [[NDCG]] ([[Why nDCG Misleads eCommerce Search]]), that teams adopt nDCG not because of papers but because no clear, implementable alternative exists

- Building an [[Model Context Protocol|MCP]] server for [[Quepid]] and six index tools that let an agent copy, rebuild and delete Elasticsearch/OpenSearch indices (open pull requests [o19s/quepid#1953](https://github.com/o19s/quepid/pull/1953) and [frutik/quepid#27](https://github.com/frutik/quepid/pull/27)), and using them for agent-driven relevance tuning on [[WANDS Dataset|WANDS]] ([[Letting an Agent Change the Search Index]])

## Articles
- [[Letting an Agent Change the Search Index]] — second cycle of agent-driven tuning on [[WANDS Dataset|WANDS]] through new [[Quepid]] MCP index tools: BM25 `k1`/`b` came out as noise, index-time [[Stemming|stemming]] and an in-[[Elasticsearch]] [[Cross-Encoder|cross-encoder]] took nDCG@10 from 0.662 to 0.754

- [[Local Differential Privacy for Search]] — where local [[Differential Privacy]] fits in search: weak for live hybrid retrieval, promising for analytics and aggregate LTR features

- [[How Conversational AI Changes E-commerce Search (Series)]] — two-part series: why conversational shoppers need [[Usage Intent]] in the catalog, and an experiment extracting it from [[Amazon Reviews 2023|Amazon reviews]] with a local language model

- [[LLM as Judges - A Vocabulary]] — nine judge-evaluation terms (agreement, inter-judge and ordinal/binary agreement, self-consistency, qrels, adjudication, distilled student, calibration, jury) and the narrower claim each one makes; written from his AI-as-judge work in [[Quepid]]

- [[Calibrate Before You Trust]] — the case for [[Judge Calibration]]: measure an AI judge against a reference on frozen pairs, at both pair and rank level, before trusting it, and chain the measurement through escalating judges

- [[Do LLM Judges Actually Agree With Us]] — landscape survey of LLM-judge agreement evidence, from Voorhees (2000) through 2026 multilingual and product-search results
- [[Why Setting Up Quepid for Vector Search Evaluation Went Wrong]]
- [[Oops, I Did It Again]]
- [[How to Evaluate Image Search in Qdrant Using Quepid Part 1]]
- [[How to Evaluate Image Search in Qdrant Using Quepid Part 2]]

## Key Concepts
- [[Judge Calibration]]

- [[Levels of Judge Agreement]]
- [[LLM as Judge]]
- [[Inter-Annotator Agreement]]
- [[Vector Search Evaluation]]
- [[Quepid]]
- [[Judgment Lists]]
- [[Search Evaluation]]
- [[Multimodal Embeddings]]
- [[Hybrid Search]]

## Tools Built
- [[django-dice]] — LLM preference inference for Django, following [[DICE]]

- [[Quepid]] MCP server and index tools — lets an agent tune search through Quepid, including index changes on a copy

## Tools Used
- [[Quepid]] · [[Qdrant Vector DB]] · [[Elasticsearch]]
