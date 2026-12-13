---
type: concept
title: "Learning to Rank"
aliases: ["LTR", "machine learned ranking", "MLR", "supervised ranking", "lambdaMART", "LambdaRank"]
tags:
  - concept
  - ranking
  - machine-learning
  - search
created: 2026-05-16
---

# Learning to Rank

## Definition

Learning to Rank (LTR) is the application of machine learning to the ranking problem in information retrieval — training models to produce optimal rankings given a query and a set of candidate documents, using labeled (query, document, relevance) training data.

## Why LTR?

Hand-tuned ranking formulas (BM25 weights, field boosts) are:
- Brittle: require manual adjustment for new query types
- Suboptimal: can't model complex non-linear feature interactions
- Domain-specific: no transfer across product categories or query types

LTR learns the ranking function from data, capturing complex signals (TF-IDF × freshness × popularity × semantic similarity) that are impossible to tune manually.

## LTR Formulations

### Pointwise
Score each document independently. Treat as regression/classification.
- Loss: MSE on relevance grade
- Simple but ignores relative ordering

### Pairwise
For each query, learn that doc A should rank above doc B.
- Input: (query, doc_A, doc_B, which_is_better)
- Loss: hinge loss / logistic loss on pairwise preferences
- **[[RankNet]]** (2005): foundational pairwise approach

### Listwise
Optimize a ranking metric directly (NDCG, MAP) over the full ranked list.
- Loss: gradient of NDCG (tricky — NDCG is non-differentiable)
- **LambdaMART** (2010): dominant practical algorithm
- Uses NDCG gain as gradient weighting

## LambdaMART

LambdaMART is the dominant LTR algorithm in production:
1. **MART** (Multiple Additive Regression Trees) = gradient boosted decision trees (GBDTs)
2. **Lambda** = gradient weighting by NDCG improvement of swapping two documents

```python
from lightgbm import LGBMRanker

model = LGBMRanker(
    objective="lambdarank",
    metric="ndcg",
    ndcg_eval_at=[5, 10],
    num_leaves=31,
    n_estimators=100
)
model.fit(X_train, y_train, group=query_sizes)
```

Features used:
- BM25 score (title, body, description)
- Semantic similarity (embedding cosine)
- Popularity (click rate, sales)
- Freshness (recency)
- Price, rating
- User features (if personalized)

## Two-Phase: Retrieval → Ranking

LTR is almost always the second stage in a [[Retrieval Pipeline]]:
```
Fast first-stage (BM25 or bi-encoder) → top-1000
    ↓
LTR reranker (LambdaMART or neural) → top-20
```

The first stage uses simple fast signals; LTR adds expensive-to-compute features.

## Where LTR Runs: In-Engine vs External Re-ranker

Independent of the algorithm, a learned ranker can be served in two architectures:

- **In-engine LTR** — the model runs *inside* the search engine as a rescore phase over the top-N, with features computed from the engine's own queries and fields. Examples: Solr LTR, [[Elasticsearch Learning to Rank]] (both the OSC plugin and Elastic's native module), [[OpenSearch]], [[Vespa Learning to Rank|Vespa]]. Lighter integration, no extra service — but tied to a single engine's index.
- **External secondary re-ranker** — the model runs as a *separate service downstream* of the engine: the application retrieves candidates, then calls the re-ranker. Engine-agnostic, so it can fuse results from multiple independent retrievers and ingest behavioral events directly — at the cost of an extra network hop and a stateful service to operate. Canonical example: [[Metarank]].

| | In-engine LTR | External re-ranker |
|---|---|---|
| Where it runs | Inside the search cluster, as a rescore phase | Separate service downstream of the engine |
| Feature computation | The engine's own query/field signals | Own feature pipeline + [[Feature Store]] |
| Retriever scope | Tied to one engine's index | Retrieval-agnostic — can fuse multiple retrievers ([[Hybrid Search]]) |
| Behavioral events | You build [[Judgment Lists]] / [[Implicit Judgments]] yourself | Ingests clicks/impressions directly; synthesizes negatives |
| Network hops | None — single search request | Extra hop; app multi-queries then calls the re-ranker |
| Ops cost | No new service | A stateful service to run and scale |
| Examples | Solr LTR, [[Elasticsearch Learning to Rank]], [[OpenSearch]], [[Vespa Learning to Rank|Vespa]] | [[Metarank]] |

Rule of thumb: in-engine LTR is the lighter integration when all candidates live in one engine's index; an external re-ranker earns its keep for real-time personalization from behavioral events or fusing multiple independent retrievers. See [[Learn-to-Rank with OpenSearch and Metarank]] (the OpenSearch Remote Ranker Plugin RFC is a convergence point between the two) and [[Reranking]].

## Neural LTR

More recent: neural rerankers replace LambdaMART:
- [[Cross-Encoder]]: joint query-document encoding, listwise softmax loss
- [[MonoT5]]: T5-based pointwise ranker
- [[RankLLaMA]]: LLaMA fine-tuned for ranking
- [[RankGPT]]: listwise LLM permutation reranker

## Training Data

LTR requires labeled data:
- **Explicit judgments**: [[Judgment Lists]] with annotated (query, doc, grade) triples
- **Click data**: position-debiased click labels from query logs ([[Click Signals]])
- **Conversion data**: purchase signals for e-commerce

## What the Model Optimizes Is a Business Decision

The "perfect ranking" that NDCG (and hence LambdaMART's lambdas) is computed against is *constructed* from interaction weights — and that construction encodes a business goal. Training on raw clicks optimizes for curiosity, not value: in [[Roman Grebennikov]]'s Findify war story, a giant bong shot to the top of a collection because everyone clicked it out of curiosity and nobody bought it. Weighting purchases far above clicks in the label construction sent it back down — and the same lever can optimize for margin instead of purchases. Decide the target metric before training; see [[Roman Grebennikov - Personalizing Search Results in Real-Time]].

[[Andreas Wagner]] questions the per-item framing itself: in his 2019 LTR work, products with high CTR and low CVR coincided with the products shown next to them being more likely to be purchased — the latest iPhone making cheaper phones look appealing. If that spillover holds up under controlled experiments, optimizing each product's own conversion probability could make the whole ranking worse. See [[Why nDCG Misleads eCommerce Search]].

The same choice decides whether LTR optimises behaviour or content match. Semantic signals enter as features and outcome signals as labels, or the reverse with human judgment lists. See [[Outcome-Based vs Semantic Relevance]].

## Position Bias in LTR Training

Click data has position bias — documents at rank 1 get many clicks regardless of quality. Must correct with:
- **IPS** (Inverse Propensity Scoring): weight clicks by inverse position probability
- **Counterfactual evaluation**: compare click rates controlling for position

Unbiased training data → significantly better LTR models.

### Feedback Loops: Don't Train on Data Your Model Produced

A model trained on clicks over its own rankings eats its own output: users click top positions regardless of quality, so the model reinforces whatever it already ranks highly. Symptom (Findify): A/B metrics improve after launch, then slowly degrade (+8% → +6%). Fix: an [[Exploration vs Exploitation]] traffic split — a small (~1%) segment serves the first page shuffled, and *only* that segment feeds training, so position cancels out over impressions. IPS is the statistical alternative when you can't afford exploration traffic. See [[Roman Grebennikov - Personalizing Search Results in Real-Time]].

## Related Concepts

- [[Retrieval Pipeline]] — LTR is the reranking stage
- [[NDCG]] — metric LTR directly optimizes
- [[Cross-Encoder]] — neural LTR alternative
- [[Judgment Lists]] — training data source
- [[Click Signals]] — implicit training signal
- [[BM25]] — feature in LTR model
- [[Dense Vector Retrieval]] — embedding cosine as LTR feature
- [[Personalization]] — personalized LTR uses user features
- [[LambdaMART]] — dominant production LTR algorithm
- [[RankNet]] — foundational pairwise approach
- [[Ranking Objectives]] — pointwise/pairwise/listwise losses
- **Implementations**: [[LightGBM]], [[XGBoost]], [[CatBoost]], [[RankLib]]
- **Serving**: [[Metarank]] — open-source LambdaMART secondary re-ranker
- [[Feature Store]] — where ranking features are persisted/served
- [[Implicit Judgments]] — behavioral labels for training
- [[Elasticsearch Learning to Rank]] — in-engine LTR in Elasticsearch; the OSC-plugin-vs-native split
- [[Vespa Learning to Rank]] — in-engine LTR in Vespa; phased ranking with native GBDT/ONNX models

- [[LTR Feature Engineering]] — taxonomy of ranking features (product attributes, query×doc interactions, personalization signals, behavioral features) and selection strategy
- [[Kendall Rank Correlation]] — diagnostic for how much a reranker changed the candidate order, distinct from NDCG-style quality metrics

- [[Online Learning to Rank]] — learning from live clicks instead of labels; its privacy-preserving form is [[Federated Online Learning to Rank]]

## Articles

- [[What AI Engineers Should Know about Search]] — [[Doug Turnbull]]; accessible LTR primer covering SVMRank, LambdaMART, feature orthogonality, multi-stage reranking
- [[Learn-to-Rank with OpenSearch and Metarank]] — [[Roman Grebennikov]]; LambdaMART secondary re-ranking on OpenSearch
- [[Hybrid Search and Learning-to-Rank with Metarank]] — [[Vsevolod Goloviznin]]; LTR as multi-retriever fusion
- [[Metarank - Personalized Ranking That Actually Reads Your Clicks]] — [[Florian Narr]]; Metarank repo review
- [[We're Bringing Learning to Rank to Elasticsearch]] — [[OpenSource Connections]]; the 2017 RankLib-based ES plugin
- [[Learning To Rank (LTR) - Elasticsearch Native]] — Elastic native LTR (8.12+); GBDT/XGBoost via eland
- [[Search using LTR - Elastic Docs]] — native LTR as rescorer / retriever

- [[Roman Grebennikov - Personalizing Search Results in Real-Time]] — 🎥 LTR across ~1,500 merchants at Findify: two-phase ranking, the feedback-loop degradation from training on own clicks (fix: exploration segments), and the bong story — the target metric is a business decision

- [[Why nDCG Misleads eCommerce Search]] — [[Andreas Wagner]]; part 3 argues product value depends on neighbours, a limit of per-item LTR objectives

- [[LTRR - Learning To Rank Retrievers for LLMs]] — LTR applied to ranking *retrievers* per query for RAG; pairwise XGBoost best

## People

- [[Doug Turnbull]] — [[How LambdaMART Works]]; LTR in production
