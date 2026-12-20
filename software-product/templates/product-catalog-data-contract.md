# Product Catalogue Data Contract

## Data ownership
- Canonical source:
- Source owner:
- Index owner:
- Update mechanism: API / event / CDC / feed / batch / other
- Full reconciliation cadence:
- Freshness objective by field:
- Deletion/unpublish propagation objective:

## Indexed entity choice
- Indexed document: parent product / variant SKU / seller offer / other
- Rationale:
- Grouping/collapse policy:
- Canonical parent ID:
- Canonical sellable ID:

## Field contract
| Field | Type | Required | Canonical source | Searchable | Facetable/filterable | Sortable | Display | Ranking | Normalisation/validation |
|---|---|---|---|---|---|---|---|---|---|
| product_id | string ID | yes | | no | exact | no | optional | no | Stable ID |
| sku | string ID | depends | | exact | exact | no | yes | exact boost | Preserve punctuation/model tokens |
| title | text | yes | | yes | no | no | yes | high | Locale-aware |
| brand_id | keyword/ID | | | yes | yes | optional | yes | boost | Canonical brand |
| category_path | hierarchical IDs | | | yes | yes | no | yes | boost | Controlled taxonomy |
| price_amount | decimal | depends | | no | range | yes | yes | optional | Currency required |
| currency | ISO currency code | depends | | no | exact | no | yes | no | Never infer |
| availability | enum/boolean | | | no | yes | optional | yes | optional | Define per location |
| updated_at | timestamp | yes | | no | range | yes | no | freshness | UTC/timezone policy |

Add domain-specific fields; do not blindly copy this example. Numbers, dates, booleans, IDs, text, and nested collections must use appropriate types.

## Entity relationships
- Product:
- Variant/SKU:
- Offer/seller:
- Inventory/location:
- Attribute definitions:
- Category/brand:
- Compliance/visibility:
- Media assets:

## Data quality rules
- Missing required fields:
- Duplicate identifiers:
- Invalid price/currency:
- Invalid stock state:
- Invalid or stale category:
- Product lifecycle visibility:
- Variant-parent consistency:
- Supplier conflict resolution:

## Update/reconciliation behaviour
- Full rebuild:
- Incremental update:
- Event ordering/idempotency:
- Delete/unpublish:
- Dead-letter/retry:
- Reconciliation and alert:
- Rollback/alias strategy:
