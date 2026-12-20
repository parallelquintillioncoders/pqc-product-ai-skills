# Product Search Event Specification

## Governance
- Product owner:
- Analytics owner:
- Privacy reviewer:
- Purpose:
- Applicable consent/notice:
- Retention:
- Access roles:
- Deletion/export process:

## Event dictionary
| Event | Trigger | Required properties | Optional properties | Personal-data risk | Validation |
|---|---|---|---|---|---|
| search_submitted | User submits query | query_id, event_time, locale, query_class, search_config_version | query text only if justified and protected | Free text may contain personal data | |
| search_results_impressed | Result list is actually displayed | query_id, product_ids, positions, result_count | device class, filter/sort state | Avoid direct identity unless needed | |
| search_result_clicked | User selects a result | query_id, product_id, position | result type, variant/offer ID | Usually low, still linkable | |
| facet_selected | User applies a facet | query_id, facet_name, selected value ID | result_count_after | May reveal sensitive interests in some domains | |
| search_zero_results | Query returns no eligible result | query_id, query_class, filter_state | redacted query | Free text risk | |
| add_to_cart_or_quote | Search journey leads to next action | query_id, product_id, action type | variant/offer ID | Transaction linkage risk | |

## Measurement definitions
- Search success window:
- CTR denominator:
- Conversion attribution window:
- Query/session boundary:
- Position-bias treatment:
- Segment/reporting thresholds:
- Guardrail metrics:

## Data minimisation
- Avoid email, phone, addresses, payment data, names, credentials, and unneeded user identifiers.
- Redact accidental personal data in free-text search.
- Prefer aggregate dashboards and short raw-log retention.
- Document any join from search to order/quote data and its purpose.
