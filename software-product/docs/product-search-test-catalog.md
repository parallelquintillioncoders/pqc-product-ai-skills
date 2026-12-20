# Product Search Test-Case Catalog

This is a baseline catalogue. Add domain-specific cases for actual product types, stock rules, seller models, languages, regulations, and user permissions. Every test must reference a catalogue snapshot, search configuration, and build/index version.

## Catalogue and indexing
| ID | Test | Expected result |
|---|---|---|
| SRCH-DATA-001 | Canonical product record is indexed | Eligible source product appears with correct canonical ID and fields |
| SRCH-DATA-002 | Variant model is respected | Variants appear as separate items or grouped parent cards according to approved policy |
| SRCH-DATA-003 | Unpublished/deleted product | Product is absent from results and suggestions within the defined freshness target |
| SRCH-DATA-004 | Duplicate supplier feed | Duplicate feed does not create duplicate sellable records |
| SRCH-DATA-005 | Out-of-order updates | Older event cannot overwrite newer price/stock/status |
| SRCH-DATA-006 | Full reindex | New index reconciles to source counts and critical field samples before alias swap |
| SRCH-DATA-007 | Failed event replay | Dead-letter event can be safely replayed without duplication or stale overwrite |

## Query understanding and relevance
| ID | Test | Expected result |
|---|---|---|
| SRCH-QUERY-001 | Exact SKU search | Exact SKU appears first or as an unambiguous primary match |
| SRCH-QUERY-002 | Exact barcode/GTIN/MPN | Correct identifier match; no fuzzy competing item outranks it |
| SRCH-QUERY-003 | Product title/phrase | Exact title and strong phrase matches rank above description-only matches |
| SRCH-QUERY-004 | Partial/prefix query | Expected products appear without broad unrelated result flooding |
| SRCH-QUERY-005 | Typo tolerance | Common typo retrieves intended product while exact spellings remain stronger |
| SRCH-QUERY-006 | Synonym | Approved synonym retrieves intended items; unrelated terms do not |
| SRCH-QUERY-007 | Numeric/model token | Capacity, dimension, voltage, model suffix, and part number retain meaning |
| SRCH-QUERY-008 | Attribute query | Structured attribute match is reflected in relevant results |
| SRCH-QUERY-009 | Ambiguous query | Results remain defensible or UI provides useful disambiguation |
| SRCH-QUERY-010 | Zero-result query | Query is preserved and helpful correction/category alternatives are shown |

## Filters, facets, sort, and pagination
| ID | Test | Expected result |
|---|---|---|
| SRCH-FACET-001 | Single filter | Every returned product satisfies selected filter |
| SRCH-FACET-002 | Multiple facets | AND/OR semantics match documented rule |
| SRCH-FACET-003 | Facet counts | Counts match documented conjunctive/disjunctive behaviour and current context |
| SRCH-FACET-004 | Price range | Boundaries, currency, and rounding are correct |
| SRCH-FACET-005 | High-cardinality facet | Search/show-more works without unbounded response |
| SRCH-SORT-001 | Price ascending/descending | Results are numerically sorted, not lexicographically |
| SRCH-SORT-002 | Explicit sort | Merchandising does not silently override selected sort |
| SRCH-PAGE-001 | Stable pagination | No duplicated or skipped records under the documented snapshot/cursor behaviour |
| SRCH-PAGE-002 | Invalid/expired cursor | Safe error or restart; internal query state is not exposed |

## UX and accessibility
| ID | Test | Expected result |
|---|---|---|
| SRCH-UX-001 | Autocomplete keyboard | Suggestions can be navigated, selected, and dismissed without a pointer |
| SRCH-UX-002 | Autocomplete race | Slow earlier request cannot overwrite newer query suggestions |
| SRCH-UX-003 | Mobile search | Search, facets, clear filters, and product cards are usable at supported viewport sizes |
| SRCH-UX-004 | Active filter state | URL/back navigation and chips remain consistent |
| SRCH-UX-005 | Screen reader | Search status, suggestions, result count, and errors are meaningfully announced |
| SRCH-UX-006 | Empty/error/slow network | Query state is preserved and user can recover |

## Catalogue truth and business integrity
| ID | Test | Expected result |
|---|---|---|
| SRCH-BIZ-001 | Stock freshness | Search status respects freshness target and detail/checkout revalidates |
| SRCH-BIZ-002 | Price freshness | Stale price is not represented as guaranteed checkout price |
| SRCH-BIZ-003 | Region/store eligibility | Product is shown only for authorised/eligible context |
| SRCH-BIZ-004 | Sponsored placement | Paid/promoted placement is clearly disclosed and governed |
| SRCH-BIZ-005 | Variant selection | Selected option maps to correct SKU/offer and inventory |

## Security and privacy
| ID | Test | Expected result |
|---|---|---|
| SRCH-SEC-001 | Cross-tenant query | User cannot see another tenant's product, facet count, suggestion, or metadata |
| SRCH-SEC-002 | Restricted product | Unauthorised user cannot discover existence or attributes |
| SRCH-SEC-003 | Query injection | Query cannot execute arbitrary DSL, SQL, scripts, or expose index internals |
| SRCH-SEC-004 | Query abuse | Oversized, wildcard-heavy, or high-cardinality query is bounded/rate-limited |
| SRCH-PRIV-001 | Query logs | Personal data is minimised/redacted and access/retention controls work |
| SRCH-SEC-005 | Cache isolation | Cached response never crosses tenant, user permission, store, or region boundary |

## Relevance and performance
| ID | Test | Expected result |
|---|---|---|
| SRCH-REL-001 | Golden query set | Relevance metrics meet approved baseline and critical queries do not regress |
| SRCH-REL-002 | Configuration change | Analyzer/synonym/ranking update passes regression judgement set |
| SRCH-PERF-001 | Search latency | p95/p99 meet workload-specific approved SLO |
| SRCH-PERF-002 | Peak load | Search remains within error/latency budgets at expected peak and stress margin |
| SRCH-OPS-001 | Index outage | User receives a safe fallback/error; no unsafe or unauthorised data is exposed |
| SRCH-OPS-002 | Rollback | Previous index/ranking configuration can be restored within the defined recovery objective |

## Test execution fields
Record test ID, requirement ID, query/input, catalogue snapshot, locale/context, index/config version, build/environment, expected result, actual result, evidence, status, severity, owner, reviewer, defect, and retest result.
