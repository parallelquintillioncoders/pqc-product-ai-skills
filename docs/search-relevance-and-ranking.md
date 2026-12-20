# Search Relevance and Ranking

## 1. Separate retrieval, filtering, ranking, and merchandising

- **Retrieval:** find a candidate set that may satisfy the query.
- **Hard filtering:** remove records the caller cannot or should not see (tenant, permissions, region, publication, compliance, selected facets).
- **Relevance ranking:** order candidates by how well they match the user's intent.
- **Business ranking:** apply explicitly approved boosts such as availability, quality, popularity, or freshness.
- **Merchandising:** apply campaigns, pinned results, banners, or sponsored placements with governance and disclosure.

Do not combine these concerns into one opaque score. Keep hard eligibility rules deterministic and auditable.

## 2. Recommended matching tiers

A useful baseline for catalogues:

1. Exact canonical product ID / SKU / GTIN / UPC / EAN / MPN.
2. Exact model number or exact normalized title.
3. Phrase match across title/brand/model.
4. Strong token match across title, brand, category, and curated attributes.
5. Exact attribute match for size, colour, capacity, material, compatibility, and specifications.
6. Controlled prefix/partial match.
7. Typo-tolerant lexical match.
8. Approved synonyms and domain aliases.
9. Optional semantic/hybrid retrieval for vague need-oriented queries.
10. Description-only or broad category results as lower-priority fallbacks.

The order is a starting policy, not a universal scoring formula. A spare-parts catalogue, grocery store, fashion catalogue, and marketplace require different weighting.

## 3. Field weighting

Create a searchable-field policy:
- Identifiers: exact-first and high precision.
- Product title: high weight.
- Brand/manufacturer and model: high weight.
- Category path: medium/high, depending on taxonomy quality.
- Structured technical attributes: high where they define compatibility or specifications.
- Curated keywords: medium/high when governed.
- Description: lower weight to prevent verbose copy from dominating.
- Seller/offer text: only when user intent and marketplace rules justify it.

Do not search every field by default. Noisy fields degrade precision and performance.

## 4. Exactness and typo tolerance

- Prefer exact identifier/title matches over fuzzy matches.
- Use fuzziness carefully for short words, numeric strings, model numbers, and identifiers.
- Consider transpositions, missing spaces, hyphens, plurals, and common spelling errors.
- Preserve meaningful punctuation in part numbers and model codes.
- Test corrections that change product meaning (for example, a model suffix or capacity).
- Show "Did you mean" as a suggestion; do not silently replace a query when confidence is low.
- Keep a record of original query and chosen correction for quality analysis, with privacy-safe handling.

## 5. Synonyms and query rewrites

Synonyms need a governed dictionary:
- Equivalent terms can be bidirectional only when truly interchangeable.
- One-way mappings should be used when a broader/narrower or brand/product relationship is not symmetric.
- Do not map merely related terms as synonyms.
- Maintain language, category, locale, status, owner, rationale, and examples.
- Require approval and regression tests for changes.
- Avoid expanding identifiers, model codes, or numeric tokens as ordinary synonyms.

OpenSearch has synonym and synonym-graph token filters, including support for multiword relationships: https://docs.opensearch.org/latest/analyzers/token-filters/synonym/ and https://docs.opensearch.org/latest/analyzers/token-filters/synonym-graph/.

## 6. Facets and filters

A facet is a navigational summary of available values and counts; a filter is the constraint applied to results. They are related but not the same thing.

- Define filter type: exact value, multi-select, numeric range, date range, boolean, hierarchical category, geo/location, or compatibility.
- Define AND/OR behaviour and count semantics.
- Use disjunctive counts when users should see alternative values within the active facet; document the policy.
- Avoid facets with low-quality or excessively high-cardinality values.
- Return counts consistent with hard filters, tenant/region, and the selected query.
- Test the combination of multiple facets; single-facet tests are insufficient.

OpenSearch bucket aggregations can power faceted navigation: https://docs.opensearch.org/latest/aggregations/bucket/. Algolia's faceting guide describes value lists, counts, and searching within large facet value sets: https://www.algolia.com/doc/guides/managing-results/refine-results/faceting.

## 7. Ranking features and guardrails

Possible ranking features include:
- lexical match quality and exactness;
- title/brand/model/attribute match;
- availability, region, and delivery eligibility;
- product quality signals with adequate data;
- popularity or sales recency, with bot and position-bias controls;
- product freshness and catalogue completeness;
- user-selected context, only where permitted and transparent;
- sponsored campaign, separately labelled.

Avoid:
- margin-only rankings that bury the best match;
- stale popularity signals;
- ratings with tiny or manipulated sample sizes;
- stock boosts that expose unavailable products as purchasable;
- undisclosed paid placement;
- personalisation from sensitive traits or inferred vulnerabilities.

## 8. Semantic and hybrid search

Use semantic retrieval when users describe an intended use or concept that is not reliably captured by exact words. Keep lexical and structured search as baseline. Hybrid methods can combine independent retrieval signals; Elasticsearch documents Reciprocal Rank Fusion as one method for combining ranked result sets: https://www.elastic.co/docs/reference/elasticsearch/rest-apis/reciprocal-rank-fusion.

Before adopting semantic search:
1. Build a judged query set of descriptive/ambiguous queries.
2. Compare lexical-only, vector-only, and hybrid outcomes.
3. Test hallucinated attributes and unsupported compatibility claims.
4. Keep price, stock, permissions, and compliance filters deterministic.
5. Measure latency and cost.
6. Provide a fallback to lexical search and an understandable no-result path.

Do not let a semantic model invent that a product has a feature, certification, or compatibility not present in trusted catalogue data.

## 9. Relevance evaluation

Maintain a golden set with query, user intent, locale, important constraints, candidate product IDs, graded relevance, and reviewer rationale. Include head, torso, tail, exact ID, typo, brand, attribute, numeric, multilingual, ambiguous, and zero-result queries.

Suggested metrics:
- Precision@k: fraction of top-k results judged relevant.
- Recall@k: fraction of known relevant items retrieved in top k.
- MRR: reciprocal rank of first relevant result, averaged across queries.
- NDCG@k: graded relevance with higher weight for results near the top.
- Zero-result rate and reformulation rate.
- Human task success for query-to-product finding.

No single metric is enough. Use segment-level analysis and manually inspect regression cases. Elasticsearch's rank evaluation API describes metrics such as MRR, precision, and discounted cumulative gain: https://www.elastic.co/docs/reference/elasticsearch/rest-apis/search-rank-eval.

## 10. Change control

Every analyzer, synonym, stopword, query rewrite, field boost, ranking weight, model, and merchandising change must:
- have an owner and rationale;
- be versioned;
- run through the same golden set;
- report metric deltas and important query regressions;
- receive approval;
- support rollback.

Do not promote a configuration solely because one metric improved while critical-query relevance or guardrails deteriorated.
