---
type: dataset
title: BrowseComp-Plus
aliases:
  - BrowseComp Plus
  - BCP
related_concepts:
  - "[[Agentic Search]]"
  - "[[Agentic Query Workload]]"
  - "[[Direct Corpus Interaction]]"
tags:
  - dataset
  - benchmark
  - agentic-search
  - multi-hop-qa
created: 2026-11-28
website: https://texttron.github.io/BrowseComp-Plus/
repo: https://github.com/texttron/BrowseComp-Plus
---

# BrowseComp-Plus

An agentic-search benchmark of 830 riddle-like, multi-hop queries drawn from BrowseComp, over a fixed, curated corpus of about 100K human-verified web documents — billed as a fairer, more transparent evaluation of deep-research agents. Introduced by Zijian Chen, Xueguang Ma, Shengyao Zhuang and colleagues (the texttron group; ACL 2026 Main). In the setup analyzed in [[This Is What Agentic Retrieval Looks Like]], accuracy with evidence pre-loaded is 93% against 14% with a weak BM25 tool — a 79-point gap attributed to retrieval quality.

- Project page: https://texttron.github.io/BrowseComp-Plus/
- Repo: https://github.com/texttron/BrowseComp-Plus
- Paper: https://arxiv.org/abs/2508.06600

---

## Use in the vault

- **[[This Is What Agentic Retrieval Looks Like]]** — [[Jo Kristian Bergum]] analyzes 19,279 search calls GPT-5 made during BrowseComp-Plus runs: median ~24 search calls per question, and phrase quotes in 98% of sessions. See [[Agentic Query Workload]].
- **[[Beyond Semantic Similarity - Rethinking Retrieval for Agentic Search via Direct Corpus Interaction]]** — [[Direct Corpus Interaction]] (grep and shell tools over the raw corpus) beats sparse, dense and reranking baselines by 11.0%.
- **[[Context as Infrastructure - Knowledge Compilation for Retrieval in Agentic Systems with Harnesses]]** — a harness with only [[BM25]], grep and MiniMax M3 answers 85% at roughly three million tokens per question. Used as a scale check for the harness, not for the compilation experiments, since its size limits what a compile-once experiment can show.

## Related Concepts

- [[Agentic Search]] · [[Agentic Query Workload]] · [[Direct Corpus Interaction]] · [[Search Strategy Optimization]]

## Related Datasets

- [[FRAMES]] · [[BRIGHT]] · [[BEIR]]
