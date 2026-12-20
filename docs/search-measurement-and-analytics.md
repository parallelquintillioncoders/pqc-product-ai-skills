# Search Measurement and Analytics

## 1. Measurement model

Measure whether users find the right product and can proceed with confidence. Use a combination of:
- search relevance (offline judged quality);
- task completion (can a user find the intended product?);
- behavioural signals (clicks, filters, product details, cart/quote/order);
- operational quality (latency, errors, freshness, coverage);
- guardrails (irrelevant results, misleading availability, privacy, accessibility, and support burden).

## 2. Core metrics

| Metric | Definition | Interpretation and caution |
|---|---|---|
| Search success rate | Searches followed by a defined success event within a stated window | Define success for the product; do not assume every click is success |
| Zero-result rate | Submitted searches returning no eligible results / all searches | Segment by query type, locale, filters, and catalogue coverage |
| Reformulation rate | Searches followed by a materially changed query | May indicate poor relevance, but can also be normal refinement |
| Search CTR | Result clicks / eligible result impressions | Position bias and accidental clicks distort it |
| Add-to-cart/quote rate | Search sessions producing a qualified next-step event | More meaningful than CTR for commerce but affected by price/stock |
| Purchase conversion | Search sessions producing a completed order | Define attribution window and avoid false causal claims |
| Facet usage | Searches using a facet or filter | Usage is not inherently positive; high usage may indicate weak initial relevance |
| Suggestion acceptance | Autocomplete selections / suggestion impressions | Validate suggestion quality and not just click frequency |
| Latency | p50/p95/p99 at API and client | Separate network, backend, engine, aggregation, and enrichment time |
| Index freshness | Delay between authoritative change and searchable representation | Measure by field: stock, price, status, title, description |
| Catalogue coverage | Eligible source records represented in index | Segment by tenant, store, category, and lifecycle status |

## 3. Event model

Use a query/session correlation ID and stable product IDs. Typical events:
- search_submitted
- suggestion_impressed
- suggestion_selected
- search_results_impressed
- search_result_clicked
- facet_selected / facet_removed
- sort_changed
- product_detail_viewed
- add_to_cart / quote_started / order_completed
- search_zero_results
- search_reformulated

Event properties should include only what is needed: query ID, query class, locale, filter/sort state, result IDs and positions, index/ranking version, category, timestamp, outcome, and performance. Avoid raw personal data and redact email addresses, phone numbers, account numbers, payment data, tokens, and other accidental identifiers from free-text queries. Consider hashed/aggregated query analysis only where appropriate; hashing does not make sensitive data automatically anonymous.

## 4. Attribution and bias

- Define session boundaries and attribution windows before computing search conversion.
- Separate product clicks from completed user tasks.
- Account for result position, device, channel, promotions, stock, pricing, and seasonality.
- Monitor results by query class and important catalogue segments.
- Avoid conclusions from tiny samples.
- Do not infer that a ranking change caused conversion lift without a controlled design.
- Keep guardrail metrics alongside commercial metrics.

## 5. Relevance evaluation loop

1. Collect a privacy-safe sample of real queries and curate test queries from user research.
2. Remove, redact, or separately handle sensitive free-text.
3. Have qualified reviewers grade candidate results against explicit user intent.
4. Run offline Precision@k, Recall@k, MRR, and NDCG@k.
5. Inspect regressions by class: exact identifier, title, brand, attribute, typo, synonym, numeric, multilingual, tail, and ambiguous.
6. Test configuration changes in a controlled staging or A/B environment.
7. Monitor live quality, operational, privacy, and business guardrails.
8. Roll back if critical query quality or trust deteriorates.

## 6. Governance

Define the analytics owner, event dictionary, access groups, retention period, deletion route, consent/notice requirement, and purpose. Restrict access to raw query logs. Aggregated dashboards should be the default for routine product decisions.
