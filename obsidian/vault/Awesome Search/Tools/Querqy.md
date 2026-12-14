---
title: Querqy
type: tool
tags:
  - tool
  - query-rewriting
  - search-relevance
website: https://querqy.org/
repo: https://github.com/querqy/querqy
created: 2026-05-17
---

# Querqy

Open-source query rewriting library for Elasticsearch, OpenSearch, and Solr. Provides a structured framework for applying manual query rewriting rules (synonyms, boosts, filters, redirects) at query time.

---

## Overview

Maintained by [[Rene Kriegler]]. Querqy separates query rewriting rules from search engine configuration, making them manageable, testable, and version-controlled. It is the foundation for the [Chorus](https://github.com/querqy/chorus) e-commerce search reference stack and the [SMUI](https://github.com/querqy/smui) rules management UI.

- Website: https://querqy.org/
- GitHub: https://github.com/querqy/querqy

## Key Capabilities

- **Synonym rules** — managed multi-word synonym expansion
- **Boost/bury rules** — per-query result promotion or demotion
- **Filter rules** — add filters to specific queries
- **Delete terms** — remove terms from queries (query relaxation)
- **Redirect rules** — send specific queries to landing pages

## Querqy for OpenSearch 2.0

Version 2.0 of the OpenSearch plugin (December 2026, [[Querqy for OpenSearch plugin version 2.0]]) adds two deployment shapes:

- **Search pipeline processor.** Querqy can rewrite the request and also edit the response. That brings DECORATE payloads (redirect URLs, teaser IDs, and so on), previously only in Querqy for [[Solr]], to OpenSearch. The response can also report which rules fired, and query-dependent filters can now reach the vector leg of a [[Hybrid Search|hybrid query]] as well as the lexical one.
- **Amazon OpenSearch Service.** A "core" plugin without the rewriter REST API installs as a Custom Plugin. Rewriters are written to the index by a command-line tool with SigV4 signing.

Upgrading from 1.x means re-saving every rewriter: configurations moved to a new `opensearch-querqy-store` index and are not migrated.

## Related Ecosystem

- **SMUI** (https://github.com/querqy/smui) — UI for managing Querqy rules
- **Chorus** (https://github.com/querqy/chorus) — e-commerce search reference stack built on Querqy
- **[[Searchnik]]** (https://www.searchnik.com/) — [[OpenSource Connections]]' editor for creating, reviewing and approving Querqy rules

## Related Concepts
- [[Synonyms]] — Querqy's most common use case
- [[Query Relaxation]] — delete terms to increase recall
- [[Search Governance]] — Querqy as a governance layer for manual overrides
- [[Results Boosting]] — per-query boost rules

## Related Articles
- [[Rene Kriegler - Query Relaxation]] — talk by [[Rene Kriegler]], Querqy's maintainer
- [[Getting Started on Search Relevance for the Understaffed Search Team]]
- [[Real Talk About Synonyms and Search]]
- [[Querqy for OpenSearch plugin version 2.0]] — search-pipeline processor, Amazon OpenSearch Service core plugin, new config index
