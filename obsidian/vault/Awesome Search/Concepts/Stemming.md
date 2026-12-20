---
type: concept
aliases: ["stemmer", "index-time stemming", "English stemming", "analyzer mismatch"]
tags:
  - concept
  - text-analysis
  - lexical-search
created: 2026-12-19
---

# Stemming

Reducing inflected words to a common stem so that variants match each other — "pillows" and "pillow". It is one of the token filters in a lexical analyzer chain ([[Tokenization]]), and in engines like [[Elasticsearch]] it is applied through an analyzer such as `english`, at index time, at query time, or both.

---

## The Analyzer Mismatch

Stemming only helps when the query and the indexed field are analyzed the same way. In the [[Letting an Agent Change the Search Index|second WANDS tuning cycle]], the baseline query stemmed the query text with the `english` analyzer but searched fields indexed with the plain `standard` analyzer. So "pillows" became "pillow", which could not match a title indexed as "pillows", and "vanity" became "vaniti", which matched nothing.

The fix was index-side: add `english`-analyzed subfields (`title.en`, `description.en`) and point the stemmed query clause at them. That requires a new index and a reindex — which is why a query-only tuning agent could name the fix but not make it.

## Measured Effect on WANDS

On 480 [[WANDS Dataset|WANDS]] queries, index-time English stemming raised [[NDCG|nDCG@10]] from 0.712 to 0.725 (+1.9%, likely range +0.0024 to +0.0248), with the gain spread across many queries rather than a lucky few and 248 queries unchanged. The two analyzer add-ons tried on top of it — a stemmed category field and a word-delimiter filter — were indistinguishable from no change.

- **Gains** were plural/singular mismatches ("mission double vanity" +0.91, "outdoor privacy wall" +0.72).
- **Losses** were brand and product names, and queries the unstemmed baseline had got right by accident: "bathroom vanity knobs" fell from 1.0 to 0, because once "vanity" matched, "bathroom vanity" outweighed "knobs" and the results became vanity sets.
- A [[Cross-Encoder|cross-encoder]] reranker mattered more: on the unstemmed index it alone added +0.032 (0.712 → 0.744), and stemming underneath it added the last 0.010 (to 0.754).

## Related Concepts

- [[Tokenization]] — the analyzer chain stemming sits in
- [[BM25]] — the lexical scoring that stemmed tokens feed
- [[Query Understanding]] — query-side normalization
- [[Synonyms]] — the other vocabulary-mismatch fix, deliberately not tried in the WANDS study to avoid tuning to the test set

## Related Articles

- [[Letting an Agent Change the Search Index]] — [[Andrew Kornilov]]; the analyzer mismatch, its fix and its measured effect on WANDS

- [[Query Understanding - Stemming and Lemmatization]] — stemming and lemmatization as query-understanding steps

## People

- [[Andrew Kornilov]]
