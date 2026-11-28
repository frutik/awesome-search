---
type: concept
title: "RankGPT"
aliases: ["RankGPT", "Rank GPT"]
tags:
  - concept
  - ranking
  - reranking
  - llm
  - neural-ir
created: 2026-06-11
---

# RankGPT

## Definition

RankGPT is a **listwise** LLM [[Reranking|reranker]] that prompts an instruction-tuned LLM (originally ChatGPT/GPT-4) to **reorder a candidate list directly** — generating a permutation of document identifiers rather than scoring documents one at a time. It requires **no fine-tuning**: the ranking ability comes from the base model's instruction following.

## How It Works

1. Pass the query plus a numbered list of candidate passages to the LLM.
2. Prompt it to output the candidates re-ordered by relevance (e.g. `[3] > [1] > [5] > ...`).
3. Because candidate lists usually exceed the context window, RankGPT uses a **sliding-window strategy**: rank a window of N candidates, carry the top survivors forward, slide, and repeat — progressively bubbling the best documents to the top.

Seeing the whole window at once lets the model use **cross-document context** (relative comparisons) that pointwise rerankers like [[MonoT5]] and [[RankLLaMA]] cannot.

## Pointwise vs Pairwise vs Listwise

| Style | Example | Sees |
|---|---|---|
| Pointwise | [[MonoT5]], [[RankLLaMA]] | One (query, doc) pair at a time |
| Pairwise | DuoT5 | Two docs compared |
| **Listwise** | **RankGPT** | A whole window of candidates |

This mirrors the classic [[Learning to Rank]] axis (see [[Pointwise vs Pairwise vs Listwise Learning to Rank]]), re-instantiated at the prompt level.

## Trade-offs

- **+** No training data or fine-tuning required; strong zero-shot quality; exploits cross-document comparison.
- **−** Expensive and slow (large-model inference over many windows); sensitive to prompt and document order; permutation outputs need parsing/validation.
- Often **distilled** into smaller specialized rerankers for production use.

## Related Concepts

- [[BlitzRank]] — reuses RankGPT's listwise prompt as its oracle, replacing the sliding window with a tournament graph that reads each answer as all its pairwise preferences; ~42k vs ~54k tokens per query at similar nDCG@10 (averaged over 14 TREC DL/BEIR sets, GPT-4.1 and Gemini-3-Flash)
- [[DealRank]] — keeps RankGPT's prompt but replaces the sliding window (9 sequential calls for 100 candidates) with two rounds over dealt hands; on Gemini 3 Flash, 57.6 vs 57.9 nDCG@10 at 3.4 s vs 13.4 s median API latency ([[Deal With It - On Better Schedules for Listwise Reranking]])

## Topics

- [[Reasoning Reranking]]
- [[Frontier of Search 2026]]
