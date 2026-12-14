---
title: "Querqy for OpenSearch plugin version 2.0"
type: article
tags: [article, query-rewriting, opensearch, release]
source: "https://www.searchnik.com/articles/querqy-for-opensearch-plugin-2-0.html"
author:
  - "[[OpenSource Connections]]"
published: 2026-12-14
created: 2026-12-14
concepts:
  - "[[Query Rewriting]]"
  - "[[Synonyms]]"
  - "[[Hybrid Search]]"
  - "[[Search Governance]]"
topics: []
tools:
  - "[[Querqy]]"
  - "[[OpenSearch]]"
  - "[[Searchnik]]"
companies:
  - "[[OpenSource Connections]]"
  - "[[Amazon Web Services]]"
---

# Querqy for OpenSearch plugin version 2.0

**Source:** https://www.searchnik.com/articles/querqy-for-opensearch-plugin-2-0.html
**Publisher:** Searchnik ([[OpenSource Connections]]) · 2026-12-14 · no individual byline

## Summary

Release announcement for version 2.0 of the [[Querqy]] plugin for [[OpenSearch]]. Two capabilities justify the major version: Querqy can now run as a processor in an OpenSearch **search pipeline**, and it can now be deployed to **Amazon OpenSearch Service** ([[Amazon Web Services]]). A new storage index for rewriter configurations is the third reason for the bump, and the one that needs action on upgrade.

## Querqy as a Search Pipeline Processor

The article contrasts the pipeline with the existing query-builder form (a `querqy` query with `matching_query`, `query_fields` and `rewriters`). As a pipeline processor Querqy can also touch the **response**, which unlocks three things:

- **DECORATE instructions** in the Common Rules Rewriter — query-dependent payloads attached to results, such as redirect URLs, teaser IDs or page-type information. These were previously available only in Querqy for Solr.
- **Which rules fired.** The response can carry the rewriters and rules that applied to the query, which used to require parsing Log4j logs. The article's example use: skip a spellcheck pass if synonyms were already applied.
- **[[Hybrid Search|Hybrid search]].** Querqy used to apply only to the lexical leg; through the pipeline, query-dependent filters can also reach the vector (k-NN / neural) leg.

Setup is one pipeline (`PUT /_search/pipeline/querqy_pipeline`) with a `querqy_rewrite` request processor and, only when DECORATE or rule logging is wanted, a `querqy_rewrite` response processor with `info_logging` (`detail` lists applied rules and instructions; `rewriter_id` names only the rewriters that changed the query). The search request keeps its body and adds `?search_pipeline=querqy_pipeline`. The response gains an `ext.querqy` object with `rewriteChain`, `decorations` and `decorationsByKey`; each rule's message comes from its `@_log` property.

The article's example rule:

```
notebook =>
  SYNONYM: laptop
  DECORATE: on-sale
  DECORATE(banner): free-shipping
  @_log: "notebook: laptop synonym and promotions"
```

Rewriter configurations are the same in both modes, except the Word Break Rewriter, which needs a dictionary file instead of an index field in the pipeline.

## Amazon OpenSearch Service

Querqy installs there as a Custom Plugin. That required splitting the release into two artifacts:

| Artifact | Contents |
|---|---|
| `opensearch-querqy-<version>.zip` | full plugin, including the REST API for managing rewriters |
| `opensearch-querqy-core-<version>.zip` | everything except that REST API; the one for Amazon OpenSearch Service, usable on any cluster |

With the core plugin, rewriter configurations are written straight to the index by a Java command-line tool (`opensearch-querqy-config-cli-<version>.jar`, subcommands `put|get|list|delete`). It validates configurations before sending, supports AWS request signing (`--sigv4`, optionally `--aws-profile`) and uploads Word Break dictionaries. Deployments not on Amazon OpenSearch Service are unaffected.

## Upgrading from 1.x

Rewriter configurations now live in the `opensearch-querqy-store` index instead of `.opensearch-querqy`, and they are **not migrated**. Every rewriter has to be saved again (via `PUT /_plugins/_querqy/rewriter/{id}` or the CLI) before the old index is deleted; until then the plugin logs a warning. Clusters with fine-grained access control must grant roles access to the new index.

## Links

- Release notes: https://github.com/querqy/querqy-opensearch/tree/main/release-notes
- Releases (plugin zips and CLI): https://github.com/querqy/querqy-opensearch/releases
- Search pipeline docs: https://docs.querqy.org/querqy/opensearch-search-pipeline.html
- Core plugin and config CLI: https://docs.querqy.org/querqy/opensearch-core-plugin.html#config-cli
- DECORATE rules: https://docs.querqy.org/querqy/rewriters/common-rules.html#decorate-rules
- Amazon OpenSearch Service custom plugins: https://docs.aws.amazon.com/opensearch-service/latest/developerguide/custom-plugins.html

## Related Concepts

- [[Query Rewriting]] — what Querqy does
- [[Synonyms]] — the rule type in the example
- [[Hybrid Search]] — rule filters now reach the vector leg
- [[Search Governance]] — rules as a managed override layer

## Related Notes

- [[Querqy]] · [[OpenSearch]] · [[Searchnik]]
- [[OpenSource Connections]] · [[Amazon Web Services]]
