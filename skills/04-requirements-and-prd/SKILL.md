---
name: 04-requirements-and-prd
description: Convert validated problems and approved research into testable product scope, functional and non-functional requirements, acceptance criteria, and a PRD. Use before product implementation or major feature planning.
---

# Skill 04 — Product requirements and PRD

## Purpose
Turn validated user problems into an agreed, testable description of what the product must do, for whom, under which constraints, and how success will be verified.

## Trigger
Use before UX/engineering estimates, major feature planning, procurement, or implementation.

## Inputs
Approved problem brief, completed Research Readiness Gate (PASS or approved scoped WAIVER), research findings, evidence register, user journeys, business goals, constraints, and known risks.

## Prerequisite
A solution-committing PRD must not be baselined before the Research Readiness Gate is PASS or a documented, scoped WAIVER is approved. A CONDITIONAL PASS permits only bounded discovery or validation work. A WAIVER covers the mandatory reason for the work; it does not prove user demand, desirability, or product-market fit.

## Workflow
1. Verify the Research Readiness Gate outcome, scope, date, approvers, conditions, and any waiver. If the outcome is HOLD/STOP or CONDITIONAL PASS, stop PRD baselining and return to discovery/validation.
2. State product vision, target users, problem, value proposition, and measurable outcome within the gate-approved scope.
3. Define scope, non-goals, assumptions, dependencies, constraints, and release boundaries.
4. List actors, roles, permissions, entry points, and primary workflows. Include support/operations actors and edge users when the evidence shows they affect the end-to-end outcome.
5. Write functional requirements using unique IDs and clear, atomic statements.
6. Write non-functional requirements: performance, availability, reliability, scalability, accessibility, security, privacy, auditability, compatibility, maintainability, and cost.
7. Specify data entities, ownership, sensitivity, retention, export, deletion, and migration requirements.
8. Describe integrations and API contracts at the level known; mark unresolved technical decisions.
9. Cover normal, empty, loading, error, timeout, offline, permission-denied, duplicate, retry, cancellation, and recovery states.
10. Define business rules, validation, calculations, time zones, currencies, localisation, and edge cases.
11. Prioritise with a declared method (for example Must/Should/Could/Won't) and rationale.
12. For every material requirement, record its evidence basis: research evidence ID(s), authoritative obligation/reference, verified technical constraint, or an explicitly unvalidated hypothesis. Identify the user group and finding it addresses. Do not describe stakeholder preference or generated personas as user evidence.
13. Write acceptance criteria that can be observed and tested. Link each requirement to test IDs.
14. Define analytics events and guardrail metrics without collecting unnecessary personal data.
15. Review with users, product, design, engineering, QA, security, operations, and relevant domain experts. Where direct user review is not possible, record the limitation and the compensating validation plan.
16. Recheck that the PRD scope remains within the approved gate. Material new claims, user groups, or solution assumptions reopen discovery.
17. Baseline the approved PRD and manage changes through versioned decisions.
## Outputs
Approved PRD, Research Readiness Gate reference, evidence-to-requirement traceability matrix, user stories, prioritised backlog, acceptance criteria, non-goals, and open decision log.

## Acceptance checks
- The Research Readiness Gate is PASS or there is an approved, scoped WAIVER; scope and conditions match this PRD.
- Each material requirement has an ID, rationale, priority, owner, acceptance criteria, and evidence/authority/hypothesis reference.
- Unvalidated requirements are clearly labelled with an owner, uncertainty, and validation plan.
- Functional and non-functional requirements are both covered.
- Roles, permissions, failure states, data lifecycle, and dependencies are explicit.
- Test cases trace back to requirements.
- Scope and exclusions are clear.
- Stakeholders approve the baseline.

## Common failures
Writing implementation tasks instead of requirements; vague words such as fast/easy/secure without thresholds; missing error states; scope creep; PRD decisions contradicted by mockups or APIs.

## Human gate
Product owner approves scope and priority; engineering, QA, design, security, and domain reviewers approve feasibility and their areas.


## Requirement evidence classes

Use one or more of these explicit classes in the PRD:
- **USER-EVIDENCE:** direct user research, observation, usability findings, or appropriately interpreted product/support data.
- **EXTERNAL-EVIDENCE:** dated, relevant external research, official statistics, standards, or market evidence.
- **MANDATE:** an authoritative legal, contractual, security, safety, or platform requirement; include the source and reviewer.
- **TECHNICAL-CONSTRAINT:** verified architecture, platform, integration, or operational constraint.
- **HYPOTHESIS:** a proposed need or solution assumption not yet validated; name the owner, risk, and test that will resolve it.

A requirement can have multiple evidence classes. The class describes why it exists; it is not a numerical confidence score.
