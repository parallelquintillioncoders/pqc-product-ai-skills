---
name: 09-software-engineering
description: Implement maintainable, secure, reviewable software in small increments. Use when writing or reviewing application code, integrating services, refactoring, or preparing a build.
---

# Skill 09 — Software engineering and implementation

## Purpose
Turn approved requirements and architecture into maintainable, reviewable, secure, tested software in small, releasable increments.

## Trigger
Use for implementation, refactoring, migrations, bug fixes, or substantial dependency/platform changes.

## Inputs
Approved PRD, design specifications, architecture decisions, API contracts, acceptance criteria, coding standards, and test plan.

## Workflow
1. Break work into vertical slices that deliver a user-visible or operational outcome.
2. Confirm requirements, dependencies, risks, and acceptance tests before coding.
3. Use a consistent repository structure, naming, formatting, linting, and documented conventions.
4. Keep modules cohesive and interfaces explicit. Avoid premature abstraction and hidden coupling.
5. Validate input at boundaries and enforce authorization server-side.
6. Handle errors, cancellation, timeouts, concurrency, retries, and resource cleanup explicitly.
7. Keep configuration separate from code. Use a managed secret store; never commit secrets.
8. Pin and review dependencies. Check licences, known vulnerabilities, provenance, and maintenance status.
9. Write unit, component, integration, contract, and regression tests at the appropriate level.
10. Use code review for correctness, readability, security, accessibility, performance, and requirement traceability.
11. Run static analysis, formatting, dependency scanning, secret scanning, and build verification in CI.
12. Use migrations with compatibility and rollback planning. Never test destructive operations against production by default.
13. Document setup, configuration, architecture changes, and operational requirements.
14. Keep commits and pull requests small enough to review. Link changes to requirement and test IDs.
15. Re-test affected workflows after changes and resolve regressions before merge.

## Outputs
Implementation, tests, code review, CI evidence, dependency/licence record, migration scripts, and updated technical documentation.

## Acceptance checks
- Code implements approved requirements and follows architecture boundaries.
- Critical paths have automated tests.
- No secrets or production data are committed.
- Dependencies are reviewed and maintained.
- CI checks pass and changes receive review.
- Failure states, permissions, logs, and resource handling are addressed.
- Documentation and migration notes match the implementation.

## Common failures
One giant change; unreviewed generated code; broad exception swallowing; hardcoded secrets; client-only permissions; unpinned dependencies; no rollback plan.

## Human gate
Code owners approve changes. Security-sensitive and high-risk changes require specialist review.
