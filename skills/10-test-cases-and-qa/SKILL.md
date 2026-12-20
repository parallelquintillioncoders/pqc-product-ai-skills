---
name: 10-test-cases-and-qa
description: Create and execute test cases for functional, integration, regression, usability, accessibility, performance, and release quality. Use from requirements planning through production verification.
---

# Skill 10 — Test-case design and quality assurance

## Purpose
Verify that the software product satisfies user, business, technical, security, accessibility, and operational requirements. Tests begin during planning and continue after release.

## Trigger
Use when defining a product plan, writing requirements, implementing features, integrating systems, preparing a release, or investigating a defect.

## Inputs
PRD, requirements IDs, user journeys, architecture, risk register, build/version, environments, and acceptance criteria.

## Workflow
1. Convert each important requirement and risk into one or more test conditions.
2. Create tests while the PRD is written. Include discovery hypotheses, prototype tests, and release tests.
3. Give each test a unique ID, requirement link, phase, priority/severity, owner, preconditions, data, steps, expected result, and evidence location.
4. Define test levels: unit, component, integration, contract, end-to-end, exploratory, usability, accessibility, performance, security, recovery, and operational.
5. Cover positive, negative, boundary, permission, concurrency, timeout, retry, duplicate, offline, localisation, and migration cases.
6. Use synthetic or anonymised data. Never copy production personal or confidential data into test environments without approved controls.
7. Automate stable repeatable checks; retain exploratory and human review for usability and nuanced risks.
8. Run tests on supported browsers, devices, operating systems, and assistive technologies as required.
9. Record actual result, environment, build, logs/screenshots, status, severity, and reproducibility.
10. Triage failures by user impact, likelihood, scope, and safety/security consequences.
11. Link defects to requirements and test cases; assign an owner and target milestone.
12. Retest fixes and run regression tests for affected workflows.
13. At release, ensure no open blocker remains and all exceptions are authorised and traceable.
14. After release, add regression tests for verified production defects.

## Minimum test types
Functional, regression, integration, API/contract, database/migration, usability, accessibility, performance, load, resilience, security, privacy, backup/restore, compatibility, installation/upgrade, and production smoke tests as applicable.

## Outputs
Test plan, test-case suite, automation strategy, defect register, traceability matrix, execution report, and release quality decision.

## Acceptance checks
- Every critical requirement links to a test.
- Expected outcomes are observable, not vague.
- Test results identify exact build and environment.
- Blockers and critical defects are resolved before release.
- Failed tests are not silently reclassified as passed.
- Evidence and retest outcomes are retained.

## Common failures
Testing only happy paths; treating code coverage as product correctness; skipping permissions and data isolation; testing against production data; closing defects without retesting.

## Human gate
QA lead owns test evidence and recommends readiness. Product owner and relevant security/operations owners approve release.
