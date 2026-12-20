# Quality Gates

## Gate 1 — Discovery
Problem and target user are defined; evidence and uncertainty are visible; a validation experiment and success/stop criteria exist.

## Gate 2 — PRD
Scope, actors, workflows, requirements, non-goals, data lifecycle, constraints, and measurable acceptance criteria are approved.

## Gate 3 — Design and architecture
Primary workflows are prototyped; accessibility is reviewed; architecture, API/data boundaries, security risks, and operations are understood.

## Gate 4 — Implementation increment
Code is reviewed; build and relevant automated tests pass; dependencies and secrets are checked; changes are traceable to requirements.

## Gate 5 — Pre-release
Critical functional, integration, regression, accessibility, performance, security, privacy, migration, and recovery checks pass as applicable.

## Gate 6 — Production release
Backups and rollback are ready; monitoring and incident ownership are active; smoke tests pass; open blockers are zero; required humans approve.

## Severity model
- Blocker: release must stop.
- Critical: severe user/data/security impact; must be fixed or formally escalated with release blocked by default.
- Major: core workflow or important requirement fails.
- Minor: limited impact with workaround.
- Observation: improvement or technical debt to track.

Exceptions must name the risk, rationale, approver, mitigation, expiry/review date, and affected users. Never mark a failure as Pass to meet a deadline.
