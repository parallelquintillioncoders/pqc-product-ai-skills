# Product Search Security and Privacy

## 1. Access control and catalogue visibility
- Derive tenant, organisation, role, region, store, seller, and channel from authenticated server-side context.
- Enforce publication, legal, compliance, subscription, and user-level visibility as hard filters.
- Never trust client-provided tenant IDs or permission flags.
- Test direct product IDs, autocomplete, facets, counts, exports, caches, and suggestion endpoints for data leakage.
- Do not reveal the existence or attributes of restricted products to unauthorised users.

## 2. Query safety and abuse controls
- Treat query text as untrusted input.
- Use structured query builders or parameterised APIs; do not concatenate user input into raw query DSL, scripts, SQL, or expression languages.
- Allowlist filter fields, sort keys, facets, aggregations, and searchable fields.
- Limit query length, token count, page size, facet cardinality, wildcard/prefix patterns, and expensive operations.
- Apply rate limits, request timeouts, cancellation, concurrency limits, and abuse monitoring.
- Escape highlights and rendered query suggestions to prevent cross-site scripting.
- Test special characters, malformed Unicode, wildcard patterns, nested values, and injection attempts.

## 3. Personalisation
- Personalisation is optional and must have a clear product purpose and appropriate legal/privacy basis.
- Do not infer or use sensitive personal traits, financial distress, health, religion, political beliefs, sexuality, or vulnerability to manipulate search rankings, prices, or offers.
- Make material personalisation understandable where required and provide a reset/opt-out where appropriate.
- Avoid exposing one user's query history or saved searches to another user.

## 4. Query logs and analytics
- Free-text queries can contain emails, names, phone numbers, addresses, medical details, or other personal information.
- Minimise raw query retention; redact accidental personal data and restrict raw-log access.
- Define purpose, access, retention, deletion, export, and incident process.
- Do not put query text or identifiers into application error messages, public dashboards, URLs, or third-party analytics without review.
- Use aggregate metrics for routine relevance analysis where possible.

## 5. Index and infrastructure security
- Restrict search-engine network access and credentials to the search service, not browsers.
- Use separate credentials and least privilege for index build, read/search, admin, and observability roles.
- Protect index snapshots, synonym files, analyzers, ranking rules, and index aliases from unauthorised changes.
- Encrypt traffic and storage according to organisational policy.
- Audit admin changes and reindex/alias operations.
- Separate tenants in index design or enforce robust filtered access with tests and independent review.
- Keep catalogue source and index snapshots protected; search index data may still be confidential.

## 6. Integrity and transaction safety
- The search index is not the authority for checkout.
- Revalidate stock, price, seller, region, compliance, and offer validity in the transactional path.
- Detect stale events and reject older versions overwriting newer catalogue state.
- Protect bulk import and feed endpoints against malformed, oversized, or malicious records.
- Verify supplier/feed signatures or source authenticity where the integration supports it.

## 7. Incident conditions
Escalate immediately for cross-tenant result leakage, restricted product disclosure, query-log exposure, compromised search credentials, unauthorised ranking/index mutation, or price/stock manipulation. Preserve evidence, contain access, assess notification obligations with qualified owners, and record remediation.
