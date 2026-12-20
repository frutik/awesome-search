---
title: eland
aliases:
  - eland
  - Eland
website: https://eland.readthedocs.io/
repo: https://github.com/elastic/eland
maintainer: "[[Elastic]]"
tags:
  - tool
  - elasticsearch
  - machine-learning
  - learning-to-rank
  - python
type: tool
created: 2026-06-13
---

# eland

Elastic's Python client for loading and managing machine-learning models in [[Elasticsearch]]. A pandas-like DataFrame API over Elasticsearch indices, plus helpers for importing trained models for in-cluster inference.

- Docs: https://eland.readthedocs.io/
- GitHub: https://github.com/elastic/eland

## Role in LTR

In [[Elasticsearch Learning to Rank|native Elasticsearch LTR]] (8.12+), the GBDT model is trained outside the cluster — typically an [[XGBoost]] `XGBRanker` ([[LambdaMART]]). eland provides the helpers that serialize that trained ranker and upload it into Elasticsearch as a deployed model, where it is then applied by the `learning_to_rank` rescorer.

## Related

- [[Elasticsearch]] · [[XGBoost]] · [[Elasticsearch Learning to Rank]] · [[LambdaMART]]

- [[Cross-Encoder]] — also used to import cross-encoder rerankers from Hugging Face

## Articles

- [[Learning To Rank (LTR) - Elasticsearch Native]] — names eland as the model-upload path

- [[Letting an Agent Change the Search Index]] — importing the Hugging Face `cross-encoder/ms-marco-MiniLM-L-6-v2` into Elasticsearch for in-cluster [[Reranking|reranking]] (the larger `BAAI/bge-reranker-base` crashed on start in Elasticsearch 8.15)
