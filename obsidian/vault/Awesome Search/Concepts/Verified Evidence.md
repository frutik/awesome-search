---
type: concept
title: "Verified Evidence"
aliases: ["claim–evidence pair", "claim-evidence pairs", "claim–evidence compilation", "claim-leaf tree", "verbatim evidence", "evidence substitution", "compile evidence, not prose"]
tags:
  - concept
  - agentic-search
  - rag
  - provenance
related_concepts:
  - "[[Knowledge Compilation]]"
  - "[[Evidence Sufficiency]]"
  - "[[Atomic Claim Verification]]"
  - "[[Search Strategy Optimization]]"
  - "[[Hallucination Detection]]"
created: 2026-11-28
---

# Verified Evidence

Storing knowledge as **claim–evidence pairs**: a normalized, atomic claim plus the sentence or clause that supports it, copied verbatim from the source and checked to actually be there. A claim whose span cannot be located is not stored. The paper that frames it — [[Context as Infrastructure - Knowledge Compilation for Retrieval in Agentic Systems with Harnesses]] — puts the principle as "compile evidence, not prose": if compilation cannot add facts, it should not paraphrase them.

---

## The unit

A compiled unit is u = ⟨c, e, s, τ⟩:

- **c** — the normalized claim
- **e** — a verbatim evidence span supporting it
- **s** — the source chunk and character offsets
- **τ** — validity metadata such as document time

The representation is "lossy in prose and lossless in provenance": every unit can be checked, cited, highlighted in the original and audited. For a chunk of a few hundred tokens the pairs typically take a small fraction of the original, which is where the token savings come from.

## Small extractor, strict validator

Extraction is per-chunk and embarrassingly parallel; the paper uses glm-4-flash throughout. What makes a small model safe is validation, not model size — each evidence span is checked for exact presence in the source and discarded if it isn't found. "The model may propose, but the source disposes." Artifacts are incremental: when a document changes, only its chunks are re-extracted and its claim set replaced.

## Where it sits relative to answer-side verification

Evidence-centric QA and citation evaluation already pair answers with supporting spans, and [[Atomic Claim Verification]] checks generated text claim by claim after the fact. This approach moves that discipline from the answer to the index: claims are verified against their source once, at ingestion, before any question is asked.

## Serving modes

In [[RAGFlow]] the pairs sit as leaves of a navigation tree whose internal nodes are cluster labels, not summaries. The tree is a carrier and organizing device; retrieval stays lexical. Three ways to serve:

- **E1 Evidence-first** — [[BM25]] over claim text, anchored on chunks lexical search already ranks. Beat locate-document-then-descend-tree: the document was usually right, but the tree didn't pick the right chunk inside it and the extra hop cost a turn.
- **E2 Evidence substitution** (default) — the harness searches raw text as usual; when it localizes a chunk, the chunk's pairs replace it before anything enters the window, and a gate decides whether to answer from evidence or open the raw chunk.
- **E3 Decision-gated reading** — a small decision model decides whether a deep read is warranted. It controls reading depth, not candidate order, so it is not a reranker.

## What it bought on FRAMES

With the claim-leaf tree, on 200 [[FRAMES]] questions against a BM25/grep harness: −91% tokens when the evidence sufficed, +1.9% when it didn't, −38% on average, and no reliable accuracy change. The same carrier tree *without* claim leaves (RAPTOR-style summaries or PageIndex outlines) gave no accuracy gain — the evidence at the leaves, not the hierarchy, carries the effect. When the gate accepts and how the economics work out: [[Evidence Sufficiency]].

The saving is not free: a smaller page needs more retrieval rounds, and on a small paired subset latency roughly tripled while tokens halved.

## Related Concepts

- [[Knowledge Compilation]] — the pipeline these pairs come out of
- [[Evidence Sufficiency]] — deciding whether the pairs are enough
- [[Atomic Claim Verification]] — the same atomic-claim idea applied to generated answers
- [[Hallucination Detection]] · [[Search Strategy Optimization]] · [[Prompt Compression]]

## Related Articles

- [[Context as Infrastructure - Knowledge Compilation for Retrieval in Agentic Systems with Harnesses]]
- [[FActScore - Fine-grained Atomic Evaluation of Factual Precision]]
