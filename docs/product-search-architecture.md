# Product Search Architecture

## 1. Reference data flow

A robust catalogue-search system commonly follows this flow:

1. **Canonical catalogue:** PIM/ERP/commerce database owns product identity, variants, price, stock, status, and permissions.
2. **Change capture:** transactional outbox, CDC, or reliable domain events publish changes.
3. **Ingestion:** validate, normalise, enrich, deduplicate, and transform records.
4. **Search projection:** write a denormalised read model/index optimised for retrieval, facets, and sorting.
5. **Search API:** authenticate the caller, validate structured query parameters, resolve allowed context, and call the search engine.
6. **Search engine:** retrieve candidates, apply hard filters, score, aggregate facets, sort, and paginate.
7. **Response enrichment:** attach only safe display fields; do not create an N+1 database lookup for every result.
8. **Transactional validation:** product detail, cart, quote, and checkout revalidate current authoritative price, stock, eligibility, and offer terms.
9. **Observability:** correlate query, index version, result IDs/positions, timings, errors, and downstream outcomes.

The search index is a read model. It must be possible to delete and rebuild it from canonical sources.

## 2. Product document granularity

Choose the indexed unit based on what the user can actually buy or select.

### Parent product document
Use when variants share price/availability and users choose options on the product-detail page. Advantages: fewer duplicate cards and simpler browsing. Disadvantages: variant-specific availability and price filters become difficult.

### Sellable variant/SKU document
Use when each size, colour, storage capacity, compatibility, price, or inventory state can differ. Advantages: accurate filtering and stock. Disadvantages: several variants may appear as duplicate cards unless results are grouped/collapsed by parent product.

### Offer document
Use for marketplaces or multi-seller catalogues where each seller offer has its own price, condition, stock, delivery, or terms. Decide whether the UI shows offers separately, groups them under a canonical product, or chooses a default offer.

Document the choice and test the user-facing result. Avoid one giant document with ambiguous arrays when variant-specific filters and prices must be accurate.

## 3. Suggested logical data contract

Separate these concepts even if a first implementation stores some of them together:

- Product: canonical identity, title, description, brand, category, media, lifecycle status.
- Variant/SKU: identifier, option values, model/MPN, barcode, pack size, technical attributes.
- Offer: seller, price, currency, condition, valid dates, shipping promise, sales channel.
- Inventory: stock quantity/status, location, reservation policy, updated time.
- Taxonomy: category hierarchy, labels, aliases, and allowed navigation paths.
- Attribute definition: name, type, units, allowed values, searchable/filterable/sortable flags.
- Access policy: tenant, region, role, channel, legal/restricted status.
- Search metadata: normalised fields, keywords, synonym groups, popularity signals, freshness, source version.

Never treat a display string as the canonical identity. Use stable IDs and preserve raw source fields for audit/debugging.

## 4. Search-index pipeline

### Initial build
1. Freeze or record a consistent source snapshot/version.
2. Extract eligible catalogue records.
3. Validate identifiers, types, required fields, and lifecycle status.
4. Transform to the agreed search document schema.
5. Bulk index into a new versioned index.
6. Run document counts, sampled field checks, identifier lookups, and relevance smoke tests.
7. Compare source and index counts by status/category/tenant/region.
8. Atomically switch the read alias/configuration to the new index.
9. Monitor query errors, latency, no-results, and freshness.
10. Retain the previous index until rollback criteria expire.

### Incremental updates
- Use an outbox/CDC or durable event stream so source commits and search updates cannot silently diverge.
- Make handlers idempotent. Replayed events must not create duplicate offers or stale state.
- Include source version/updated timestamp and reject older updates arriving after newer ones.
- Handle deletes, unpublishing, access-policy changes, price changes, inventory changes, and taxonomy changes explicitly.
- Retry transient errors with backoff; route poison events to a dead-letter process with alerting and replay.
- Reconcile periodically against the source of truth.
- Define separate freshness objectives for title/description, price, stock, status, and permissions.

For volatile stock or price, consider a live validation or short-lived offer cache at product detail/checkout. Search should never be the final authority for a transaction.

## 5. Query-service boundaries

Expose a narrow application API. Example contract (illustrative, not a required technology):

- POST /v1/catalog/search
- GET /v1/catalog/suggest

The API accepts structured fields: query, locale, permitted region/store context, filters, facets, sort, page size, and cursor. It must not accept raw search-engine DSL, scripts, arbitrary index names, or arbitrary field names from the browser.

The backend resolves caller identity, permissions, tenant/region context, allowed filter fields, page-size limits, and sort allowlists. The client can request a sort or facet only from the configured product-search schema.

## 6. Filters, facets, sorting, and pagination

- Enforce visibility, tenancy, publication, compliance, and regional eligibility as hard query filters.
- Compute facets from the same constrained query as the hits. Define whether counts are conjunctive or disjunctive.
- Use typed fields for numeric, date, boolean, and keyword facets.
- Use an explicit unique tie-breaker for stable sorting.
- For shallow pages, offset pagination may be sufficient. For deep/large result sets, consider a cursor/search-after design; for a consistent snapshot, use a point-in-time mechanism where supported.
- Treat cursor tokens as opaque and validate their lifetime and context. Do not let clients alter internal sort state.

OpenSearch supports offset, search_after, scroll, and point-in-time approaches. Its documentation explains the trade-offs and stable tie-breaking concerns: https://docs.opensearch.org/latest/search-plugins/searching-data/paginate/ and https://docs.opensearch.org/latest/search-plugins/point-in-time/.

## 7. Caching

Cache only when the query context is part of the cache key. Consider query, locale, tenant, store/region, filters, sort, currency, user permission scope, and index/ranking version. Never serve one tenant's result to another.

- Use shorter TTL or explicit invalidation for price and stock.
- Avoid caching personalised results under a shared key.
- Do not cache private or restricted search results in a public CDN.
- Include index/rule version in cache keys or invalidate on relevant configuration changes.
- Define stale-while-revalidate behaviour and whether stale data can be shown safely.

## 8. Engine selection

Evaluate options against catalogue size, update frequency, query complexity, language support, facets, relevance controls, operational skill, vendor lock-in, data residency, latency, total cost, and exportability.

- Database-native search: simple operations and fewer components; may be enough for modest catalogues.
- OpenSearch/Elasticsearch: advanced analyzers, keyword/lexical search, facets/aggregations, ranking controls, and hybrid retrieval.
- Managed search: less operational burden and often strong merchandising/analytics; evaluate cost, portability, and data governance.

OpenSearch documents lexical BM25, vector, and AI search as different retrieval approaches: https://docs.opensearch.org/latest/search-plugins/. Do not choose vector/AI retrieval merely because it exists.

## 9. Performance and resilience

Define product-specific budgets for autocomplete, submitted search, facet calculation, index freshness, and availability. Measure p50/p95/p99 at the API boundary and include network/client latency where user experience depends on it.

Protect the system with:
- query length and complexity limits;
- result/page-size and facet-count caps;
- request timeouts and cancellation;
- rate limiting and abuse detection;
- bounded concurrency and backpressure;
- circuit breakers/fallback for unavailable enrichment services;
- index health monitoring and search API load shedding;
- progressive degradation (for example, skip optional semantic reranking before losing baseline lexical results).

## 10. Architecture decision record checklist

Record: indexed entity granularity; source of truth; ingestion mechanism; field freshness; full rebuild strategy; engine choice; analyzers; retrieval/ranking stages; hard filters; pagination; caching; data isolation; performance targets; cost; monitoring; rollback; vendor exit; and owner.
