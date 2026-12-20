# Product Search API Contract

This is a platform-neutral contract worksheet. Do not expose the search engine's raw DSL to clients.

## Endpoint
- Search: POST /v1/catalog/search
- Suggestions: GET or POST /v1/catalog/suggest
- API version:
- Authentication:
- Rate limit:
- Owner:

## Search request
| Field | Type | Required | Validation/allowlist | Meaning |
|---|---|---|---|---|
| query | string | yes/conditional | max length, normalise safely | User query |
| locale | locale code | | supported list | Language and formatting |
| store_id/region_id | stable ID | | server-authorised context | Availability context |
| filters | structured object | | field and value allowlists | Typed facet/range constraints |
| facets | array of keys | | configured facet allowlist | Facets to return |
| sort | enum/object | | configured options only | Relevance/price/newest/etc. |
| page_size | integer | | bounded server maximum | Result count |
| cursor | opaque string | | signed/context-bound/expiry | Pagination token |

## Response
- query_id/correlation_id:
- canonical or corrected query (where safe):
- results: product/variant/offer identifiers and display summary.
- result count and whether exact or approximate:
- applied filters and sort:
- facets with values and counts:
- suggestions/alternatives:
- next cursor:
- timing/config/index version metadata:
- partial availability/freshness warnings:

## Result card fields
- Product ID and canonical parent ID:
- Variant/SKU/offer ID as relevant:
- Title and brand:
- Image:
- Price/currency/validity:
- Availability/location:
- Key attributes:
- Rating/review count only where trustworthy:
- Promotion label and disclosure:

## Error contract
Define validation errors, unauthorised context, rate limit, timeout, engine unavailable, partial response, expired cursor, and retryable failures. Never expose internal index names, stack traces, credentials, or raw DSL.

## Security and consistency
- Server derives tenant and permissions.
- Filters and sort keys are allowlisted.
- Cursor is opaque, context-bound, and short-lived.
- Cache key includes all permission and locale context.
- Product detail/cart/checkout revalidate authoritative price and stock.
- Response fields are minimised to what the client needs.
