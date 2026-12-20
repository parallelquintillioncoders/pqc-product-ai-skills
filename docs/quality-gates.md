# Quality Gates

## Gate 1 — Discovery and research readiness
Problem and target user/context are defined independently of a proposed solution. Current behaviours and alternatives are understood. Evidence provenance, dates, method/sample quality, limitations, missing user groups, counter-evidence, uncertainty, and decision criteria are visible. The completed Research Readiness Gate records PASS, CONDITIONAL PASS, HOLD/STOP, or a scoped WAIVER.

A solution-committing PRD may be baselined only after PASS or an approved, scoped WAIVER. CONDITIONAL PASS permits only bounded validation work. A WAIVER is not evidence of user demand or product-market fit.

## Gate 2 — PRD
The approved gate scope is respected. Every material requirement links to evidence, an authoritative mandate, a verified technical constraint, or a labelled hypothesis with owner and validation plan. Scope, actors, workflows, non-goals, data lifecycle, constraints, measurable acceptance criteria, and test traceability are approved.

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
