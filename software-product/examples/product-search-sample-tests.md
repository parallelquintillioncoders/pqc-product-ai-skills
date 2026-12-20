# Example Product Search Tests — Fictional Electronics Catalogue

These examples demonstrate the format. They are not universal expected rankings; actual expected products and rules must come from the project's catalogue and user research.

## Example catalogue
- Parent product: P-100, "Acme Pro Laptop"
- Variants: SKU-100-16-512 (16 GB/512 GB), SKU-100-32-1T (32 GB/1 TB)
- Brand: Acme
- Category: Computers > Laptops
- Offer O-100: INR price, Store-A, in stock
- Offer O-101: different INR price, Store-B, out of stock
- MPN: AC-PRO-16
- Access: tenant T-01 only

## Test cases

| ID | Query/action | Context | Expected behaviour |
|---|---|---|---|
| EX-001 | Search exact SKU-100-32-1T | Store-A | Correct 32 GB/1 TB variant is the primary result |
| EX-002 | Search exact MPN AC-PRO-16 | Store-A | Matching model is ranked above broad description matches |
| EX-003 | Search "Acme Pro Laptop" | Store-A | Parent/variant grouping follows the approved card policy |
| EX-004 | Search "acme lapotp" | Store-A | Typo tolerance returns relevant Acme laptops; exact queries still rank higher |
| EX-005 | Search "work laptop 32gb" | Store-A | Variant with 32 GB is preferred; unsupported specifications are not invented |
| EX-006 | Filter brand=Acme and category=Laptops | Store-A | All products satisfy both filters |
| EX-007 | Filter capacity=1 TB | Store-A | Only variants/offers with matching typed capacity remain |
| EX-008 | Sort price ascending | Store-A | Numeric price order is correct for the same currency and offer context |
| EX-009 | Select Store-B | Store-B | Availability reflects Store-B and does not inherit Store-A stock |
| EX-010 | Product is unpublished in source | Any | Product disappears from results/suggestions within its freshness objective |
| EX-011 | Search "Acme" with no filters | Tenant T-02 | T-01-only catalogue items, counts, and suggestions do not leak |
| EX-012 | Query contains wildcard-like and script-like characters | Any | Input is safely treated as data; no arbitrary query execution occurs |
| EX-013 | Change synonym mapping | Golden set | Intended query improves without critical false positives |
| EX-014 | Request page 2 after new items are indexed | Any | Pagination follows documented cursor/snapshot semantics without unexplained duplicates |
| EX-015 | Source price changes during search session | Any | Detail/cart/checkout revalidate the latest authoritative price |

## Relevance review example
For query "work laptop 32gb", reviewers should specify whether the primary intent is capacity, portability, office use, or brand. Grade actual matching product IDs with the relevance judgement template. Do not assume natural-language interpretation if the catalogue lacks reliable attributes.

## Pass evidence
Record catalogue snapshot, index/config version, locale/store/tenant, full query request, result IDs/order, facet counts, timing, logs, and retest outcome. Mask any personal data in test logs.
