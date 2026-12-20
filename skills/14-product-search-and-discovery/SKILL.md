---
name: 14-product-search-and-discovery
description: Design and improve product-catalogue search, query understanding, autocomplete, relevance ranking, facets, filters, inventory freshness, analytics, and search QA. Use for e-commerce, marketplaces, B2B catalogues, spare parts, distributors, or internal inventory systems.
---

# Skill 14 — Product Search and Product Discovery

## Purpose
Design, specify, implement, evaluate, and continuously improve a searchable product catalogue. This applies to e-commerce, marketplaces, B2B catalogues, spare parts, distributors, internal inventory, product comparison sites, and any application where users must find products in structured records.

Product search is not merely a text box connected to a database query. It is a complete capability made of catalogue data, query understanding, retrieval, relevance ranking, autocomplete, facets, filters, sorting, product/variant presentation, availability freshness, analytics, operations, privacy, accessibility, and quality gates.

## Trigger
Use when a product or catalogue needs search by name, description, brand, category, SKU, barcode, model/part number, or product attributes; autocomplete; typo correction; synonyms; natural-language search; faceted navigation; availability; multiple stores/sellers; search tuning; or search analytics.

## Scope assumptions
Default scope is a searchable catalogue of physical or digital products. Adapt fields and behaviours for services, spare parts, industrial components, medicines, subscriptions, or internal inventory. Do not assume every product needs personalization, semantic AI, sponsored placements, multiple sellers, or a dedicated search engine. Decide from requirements and evidence.

## Non-negotiable principles
1. The product catalogue or commerce system remains the source of truth. A search index is a derived, rebuildable projection.
2. Exact identifiers such as SKU, GTIN/UPC/EAN, MPN, or model numbers need high-precision matching and must not be corrupted by aggressive fuzzy matching.
3. Hard constraints such as tenant access, legal eligibility, publication status, region, and permissions must be enforced as filters, not soft ranking boosts.
4. Relevance comes before arbitrary business promotion. Paid or sponsored placement must be clearly labelled and governed.
5. Availability and price must be fresh enough for the transaction risk. Checkout must revalidate authoritative price, stock, eligibility, and offer validity.
6. Search results, facets, counts, sort options, and pagination must describe the same filtered result set.
7. Do not use sensitive personal data or inferred vulnerability to manipulate rankings or prices.
8. AI/semantic retrieval is optional. It does not replace exact matching, structured filters, catalogue quality, evaluation, or clear fallbacks.
9. Search quality is measured with representative queries and relevance judgements, not only by whether the API returns HTTP 200.
10. Every important behaviour has requirement IDs, test cases, evidence, owners, and release gates.

---

## Phase 1 — Clarify the search problem
1. Identify the catalogue type: retailer, marketplace, B2B parts, internal stock, service catalogue, or mixed.
2. Identify primary user tasks: discover, locate a known item, compare, replenish, configure, check availability, or source a part.
3. Separate known-item search (user knows a SKU/model/name) from exploratory discovery (user knows a need or category). They have different relevance expectations.
4. Identify entry points: global search, category/listing page, admin catalogue, barcode scanner, voice/image entry, or API.
5. Identify who can search which products. Capture tenant, seller, store, region, role, channel, and publication constraints.
6. Define catalogue size, product/variant count, update rate, languages, query volume, peak traffic, and availability requirements. Mark estimates and evidence sources.
7. Define user and business outcomes: successful product finding, qualified product-detail engagement, add-to-cart/quote/order, fewer zero-result searches, reduced support contacts, or faster parts identification.
8. Record excluded search modes and non-goals.

Output: product-search brief with user jobs, catalogue scope, constraints, scale assumptions, and measurable outcomes.

## Phase 2 — Audit the catalogue before choosing an engine
1. Identify canonical sources: PIM, ERP, commerce database, supplier feed, inventory system, or a controlled combination.
2. Define product, variant, SKU/offer, seller, store/location, category, brand, attribute, price, stock, media, and compliance entities.
3. Decide parent-product versus sellable-variant behaviour. Colour/size may be one product card with selectable options, while each sellable SKU remains individually addressable.
4. Define canonical identifiers and their authority: internal product ID, SKU, GTIN/UPC/EAN, MPN, manufacturer, barcode, and supplier code.
5. Normalise data: whitespace, case, Unicode, punctuation, units, dimensions, currency, locale, identifiers, and arrays. Preserve original display values.
6. Give attributes explicit types and semantics. Price is numeric plus currency; brand is a stable identifier; stock is a boolean or derived availability; colour may be a facet. Do not store numbers and booleans as arbitrary strings.
7. Separate searchable, filterable/facetable, sortable, display-only, and ranking-only attributes.
8. Record missingness, duplicates, stale prices, stale stock, inconsistent categories, invalid identifiers, and conflicting supplier records.
9. Define lifecycle rules: draft, pending approval, published, paused, discontinued, deleted, restricted, and regionally unavailable.
10. Define freshness targets per field. Stock and price may require faster updates than long descriptions.
11. Define data ownership, update permissions, audit history, and correction workflows.
12. Create a catalogue quality report before building a search index.

Output: approved product data contract, data-quality baseline, identifier strategy, variant model, and source-of-truth map.

## Phase 3 — Define query understanding

| Query type | Example | Required behaviour |
|---|---|---|
| Exact identifier | SKU-AX91, barcode, MPN | Exact/high-confidence result first; avoid fuzzy false positives |
| Exact product name | iPhone 16 Pro | Strong exact and phrase matches |
| Partial name | iph 16 pr | Prefix/partial matching where useful |
| Brand + category | Samsung monitor | Match both concepts; avoid unrelated Samsung items |
| Attribute query | black 2TB SSD | Match typed attributes, not only description text |
| Natural-language need | quiet laptop for office | Optional semantic interpretation with reviewable query logic |
| Typo | iphnoe charger | Tolerate likely typos without flooding results |
| Synonym/domain term | sofa/couch, bearing 6204 | Controlled, domain-reviewed mapping |
| Numeric/specification | M8 x 20 bolt, 1.5 ton AC | Preserve numbers, units, model tokens, and order where meaningful |
| Local-language/mixed | supported languages or transliteration | Respect configured language, tokenisation, and catalogue coverage |
| Ambiguous | apple, jaguar | Do not silently assume one intent; use result relevance or clarifying cues |

Query pipeline:
1. Validate length and reject malformed or abusive input safely.
2. Preserve the raw query only for permitted debugging; create a normalised representation.
3. Detect locale/language only when supported and useful. Do not infer sensitive traits.
4. Parse exact identifiers, model codes, dimensions, units, and explicit constraints.
5. Apply approved query rewrites and synonyms.
6. Choose retrieval: exact identifier, lexical full-text, prefix/autocomplete, attribute match, and optionally semantic/hybrid retrieval.
7. Apply hard eligibility and access filters.
8. Score and rank results.
9. Build facets, counts, sorting, pagination, and highlights from the same constrained result set.
10. Return safe query suggestions and enough metadata for debugging/analytics without exposing secrets or sensitive ranking details.

Never pass raw user text as an unrestricted query-language expression. Use parameterised queries or safely escaped structured query APIs.

## Phase 4 — Specify the search experience

### Search entry and autocomplete
- Provide an accessible label, clear action, keyboard support, visible focus, and mobile-friendly touch target.
- Define minimum characters, debounce, cancellation of stale requests, maximum suggestions, and timeout behaviour from measured latency.
- Suggestions may include query completions, categories, brands, products, and recent searches. Distinguish their types.
- Highlight matched text without changing the real product name.
- Support up/down/enter/escape and screen-reader announcements.
- Recent searches should be optional, clearable, appropriately scoped, and privacy-aware.
- Do not send a request for every keystroke without debounce/cancellation and rate limits.
- Do not show unavailable or permission-restricted products in suggestions.

### Results page
- Preserve submitted query, filters, sort, and page/cursor in a shareable URL when appropriate.
- Show result count or explain when approximate.
- Show active filters as removable chips and provide clear-all.
- Use a responsive grid/list appropriate to product complexity.
- Product cards should present decision-critical fields: image, title, brand, variant/size, price/currency, availability, key attributes, and ratings only when trustworthy.
- Do not display stale or misleading discounts, stock counts, delivery promises, or ratings.
- Define whether variants appear as separate cards or one parent card with selectable options.
- Preserve sort and filter state on back navigation.

### Filters and facets
- Select facets from real user tasks and reliable catalogue data, not every database field.
- Common facets include category, brand, price, size, colour, material, rating, availability, seller, location, compatibility, and technical attributes.
- Define OR/AND behaviour. A common default is OR among values within one facet and AND across different facets, unless domain logic differs.
- Return counts for each facet value. Specify disjunctive counts (ignoring the current facet's own selection) or conjunctive counts, and keep that behaviour consistent.
- Avoid showing hundreds of values. Use search-within-facet, grouping, or show-more.
- Hide or disable impossible choices consistently; explain when active filters cause zero results.
- Price facets must define currency, tax/shipping assumptions, inclusive boundaries, and rounding.
- Ensure products, counts, and facets reflect the same filter state.

### Sorting and merchandising
Support only meaningful options: relevance, price ascending/descending, newest, popularity/best-selling, rating (only with sufficient trustworthy data), or availability/delivery (only when source data supports it).
Sorting is distinct from filtering and ranking. Explicit sort must be predictable. A selected non-relevance sort should not be silently overridden by a promotion rule. Paid placements must be labelled and separated from organic ranking policy.

### Empty, error, and edge states
- No query: show useful browse entry points, not an enormous unfiltered catalogue by default.
- No results: echo the query, preserve it for correction, offer likely spelling/category alternatives, and explain active filters.
- Partial results: disclose when inventory, a feed, or backend is unavailable if it affects interpretation.
- Timeout/error: retain query and filters; provide retry and safe fallback.
- Restricted products: do not disclose existence to unauthorised users.
- Stale index: product detail/checkout must revalidate current price, stock, eligibility, and offer validity.

## Phase 5 — Define retrieval and relevance
1. Build a representative query set from research, permitted search logs, support tickets, sales questions, and domain experts.
2. Assign relevance grades to candidate products. Suggested scale: 0 irrelevant, 1 weak/related, 2 good match, 3 exact/best match.
3. Define per-field importance. Typical starting priority: exact SKU/barcode/model > exact title/brand > title tokens/attributes > category > description. Adjust by domain.
4. Use lexical relevance as a strong baseline. BM25 is a common lexical retrieval/ranking approach; validate its behaviour against the catalogue and query set.
5. Add exact-field boosts for identifiers and names. Prevent long descriptions from outweighing exact product/part matches.
6. Add controlled typo tolerance. Reduce fuzziness for short tokens, identifiers, and numeric codes.
7. Add approved synonym groups and one-way mappings only where meaning is equivalent. Avoid broad mappings that mix incompatible items.
8. Add language-specific analyzers, stemming, transliteration, compound splitting, or diacritic folding only after testing target languages and product tokens.
9. Consider hybrid lexical + vector retrieval only when research shows conceptual/natural-language needs. Keep exact identifiers and structured filters deterministic.
10. Merge/deduplicate candidates, retain provenance, and evaluate reranking separately.
11. Add business boosts only after relevance constraints: availability, freshness, popularity, quality, margin, campaign, or seller rules. Keep formula and owners explicit.
12. Do not hide a highly relevant in-stock result behind arbitrary margin or paid promotion.
13. Run offline relevance evaluation before production tuning; use controlled experiments and live guardrails.
14. Keep rollback for analyzers, synonyms, ranking rules, and index mappings.

## Phase 6 — Select implementation architecture
Choose after catalogue, workload, relevance, and operational needs are understood:
- Relational database full-text search for small/simple catalogues and modest query patterns.
- Database-native full-text/trigram search for moderate applications that benefit from staying near operational data.
- OpenSearch/Elasticsearch for advanced analyzers, facets, aggregations, custom ranking, and larger/complex catalogues.
- Managed search platforms when managed relevance, merchandising, analytics, and faster operations justify vendor cost and lock-in.
- Hybrid architecture where the search index is separate but canonical product and transactional data remain in the application database.

Define index build/rebuild and incremental updates, reconciliation, dead-letter/retry handling, event ordering/idempotency, freshness per field, versioned indices/aliases for safe reindexing, API/cache boundaries, tenant and regional isolation, availability, latency, throughput, costs, operating ownership, data residency, and vendor exit/export.

## Phase 7 — API contract
Request should define query, locale/language, page size and cursor/page, sort, typed structured filters, requested facets, and authorised context such as region/store/channel.

Response should define canonical query, safe suggestions, result IDs and display summary fields, total count or approximate-count indicator, applied filters, sort, facet values/counts, next cursor/page, spell alternatives, query timing, correlation ID, and any freshness/partial-availability warning.

Do not accept arbitrary index names, field names, raw scripts, unrestricted sort expressions, or raw query DSL from clients. Validate field allowlists and value types server-side.

## Phase 8 — Search analytics and feedback
With a clear purpose and privacy-safe schema, consider events for search submitted, suggestion shown/selected, results shown with query ID and positions, facet selected/removed, sort selected, result clicked, product detail viewed, add-to-cart/quote/order, zero results, and query reformulation.

Monitor search task success, CTR with position context, add-to-cart/quote/order conversion after search, qualified revenue/leads per search where appropriate, zero-result rate, reformulation, suggestion selection, filter usage/abandonment, latency p50/p95/p99, timeout/error rate, index freshness, catalogue coverage, irrelevant-result reports, and support contacts.

CTR alone is not search quality. High CTR may coexist with poor conversion, misleading titles, or accidental clicks. Include downstream outcomes and guardrails; account for position bias. Do not use sensitive traits or unnecessary raw personal data for targeting.

## Phase 9 — Test and release
1. Create search requirements and test cases before implementation.
2. Maintain a golden query set across query classes, languages, categories, tail queries, and difficult cases.
3. Evaluate offline relevance with human judgements and metrics such as Precision@k, Recall@k, MRR, and NDCG@k. Use multiple measures.
4. Test facets/counts, filters, sort, pagination, variants, availability, and source freshness.
5. Test relevance regressions after data, analyzer, synonym, ranking, model, or engine changes.
6. Test security isolation, authorisation, injection, query abuse, and data leakage.
7. Test keyboard, screen-reader, mobile, empty/error, and slow-network experience.
8. Benchmark realistic query/catalogue distributions and concurrency. Define SLOs from product requirements; do not copy a benchmark blindly.
9. Test full rebuild, incremental update, failed event replay, alias swap, rollback, and source reconciliation.
10. Release gradually, compare guardrails, and retain feature/index/ranking rollback.

Release blockers include cross-tenant/unauthorised result leakage; material price/stock corruption; broken exact identifier search for a core workflow; critical index data loss; unbounded query abuse; missing required accessibility/security controls; or inability to complete a primary search task.

## Outputs
Product-search brief/PRD section; search journey and states; catalogue data contract and indexing plan; query taxonomy and synonym/analyzer rules; relevance and ranking policy; API contract; golden query set and judged relevance data; test suite; analytics spec; risk register; rollout/rollback plan; release report.

## Human gates
Product owner approves goals, scope, and commercial rules. Catalogue/data owner approves data meaning and freshness. Search/engineering lead approves retrieval and index design. QA approves evidence and release recommendation. Security/privacy owner reviews data and abuse controls. Domain/legal specialists review regulated or restricted product categories.
