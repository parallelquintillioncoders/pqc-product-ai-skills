---
name: 07-data-apis-and-integrations
description: Design data models, ownership, APIs, integrations, synchronisation, validation, and migrations. Use when systems exchange data, define contracts, or manage product information.
---

# Skill 07 — Data models, APIs, and integrations

## Purpose
Define reliable data ownership, schemas, API contracts, integration behaviour, and migration rules across product components and external systems.

## Trigger
Use when designing persistence, public/internal APIs, third-party integrations, imports/exports, synchronization, or data migration.

## Inputs
PRD, workflows, roles/permissions, architecture, data sensitivity, retention rules, external API documentation, and expected load.

## Workflow
1. Identify business entities, events, relationships, sources of truth, and ownership.
2. Classify data by sensitivity and define purpose, collection, validation, access, retention, export, deletion, and audit needs.
3. Define schema constraints, identifiers, uniqueness, timestamps, time zones, currency/locale handling, and lifecycle states.
4. Design API contracts with versioning, authentication, authorization, validation, pagination, filtering, rate limits, and error semantics.
5. Define idempotency, retries, timeouts, deduplication, ordering, and eventual consistency where applicable.
6. For webhooks, validate signatures, prevent replay, handle duplicate delivery, and record delivery outcomes.
7. For integrations, document permissions/scopes, quotas, token rotation, outages, data ownership, and vendor changes.
8. Design migrations with compatibility windows, backups, dry runs, rollback/forward-fix strategy, and data reconciliation.
9. Validate input and output at trust boundaries. Never trust client-side validation alone.
10. Minimise data returned by APIs; prevent over-fetching and insecure direct object reference risks.
11. Create contract tests and representative edge cases for missing, invalid, duplicate, stale, and conflicting data.
12. Document schema/API changes and communicate breaking changes to consumers.

## Outputs
Data dictionary, entity model, API contract, integration specification, data-flow map, migration plan, and contract tests.

## Acceptance checks
- Every important field has meaning, type, validation, and sensitivity classification.
- Data ownership and lifecycle are clear.
- APIs enforce server-side authentication and object-level authorization.
- Errors, retries, idempotency, pagination, and versioning are defined.
- Migrations are tested with backup and recovery strategy.
- Sensitive data is not exposed through logs or unnecessary API responses.

## Common failures
No source of truth; storing ambiguous timestamps; trusting the client; leaking fields in API responses; unbounded list endpoints; retry storms; breaking schema changes without migration plans.

## Human gate
Engineering and data owners approve contracts. Security/privacy reviewers approve sensitive data flows.
