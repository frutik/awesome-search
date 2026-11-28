---
type: dataset
title: "FRAMES"
aliases: ["Factuality, Retrieval, And Reasoning MEasurement Set", "FRAMES benchmark", "frames-benchmark"]
website: "https://huggingface.co/datasets/google/frames-benchmark"
paper: "https://arxiv.org/abs/2409.12941"
related_concepts:
  - "[[RAG]]"
  - "[[Agentic Search]]"
  - "[[Evidence Sufficiency]]"
tags:
  - dataset
  - benchmark
  - multi-hop-qa
  - rag
created: 2026-11-28
---

# FRAMES

**Factuality, Retrieval, And Reasoning MEasurement Set** — a multi-hop question-answering benchmark from Google whose answers require facts from several Wikipedia articles, with entity-linked evidence. Introduced by Krishna et al. in "Fact, Fetch, and Reason: A Unified Evaluation of Retrieval-Augmented Generation" (NAACL 2025). The released test split has 824 questions.

- Dataset: https://huggingface.co/datasets/google/frames-benchmark
- Paper: https://arxiv.org/abs/2409.12941

---

## Use in the vault

- **[[Context as Infrastructure - Knowledge Compilation for Retrieval in Agentic Systems with Harnesses]]** uses it as the main testbed for [[Knowledge Compilation]], with the official answer protocol and an LLM judge. A [[BM25]]-and-grep harness reaches 91% without any compiled index. The authors call it a hard setting for [[Evidence Sufficiency]], since many questions cannot be answered from one chunk; they also note that because it already supplies entity-linked evidence and few questions need a join, it cannot reward an entity graph.

## Related Concepts

- [[RAG]] · [[Agentic Search]] · [[Evidence Sufficiency]] · [[Verified Evidence]]

## Related Datasets

- [[BrowseComp-Plus]] · [[Natural Questions]]
