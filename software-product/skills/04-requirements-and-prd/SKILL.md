# Skill 04 — Product requirements and PRD

## Purpose
Turn validated user problems into an agreed, testable description of what the product must do, for whom, under which constraints, and how success will be verified.

## Trigger
Use before UX/engineering estimates, major feature planning, procurement, or implementation.

## Inputs
Approved problem brief, research findings, user journeys, business goals, constraints, and known risks.

## Workflow
1. State product vision, target users, problem, value proposition, and measurable outcome.
2. Define scope, non-goals, assumptions, dependencies, constraints, and release boundaries.
3. List actors, roles, permissions, entry points, and primary workflows.
4. Write functional requirements using unique IDs and clear, atomic statements.
5. Write non-functional requirements: performance, availability, reliability, scalability, accessibility, security, privacy, auditability, compatibility, maintainability, and cost.
6. Specify data entities, ownership, sensitivity, retention, export, deletion, and migration requirements.
7. Describe integrations and API contracts at the level known; mark unresolved technical decisions.
8. Cover normal, empty, loading, error, timeout, offline, permission-denied, duplicate, retry, cancellation, and recovery states.
9. Define business rules, validation, calculations, time zones, currencies, localisation, and edge cases.
10. Prioritise with a declared method (for example Must/Should/Could/Won't) and rationale.
11. Write acceptance criteria that can be observed and tested. Link each requirement to test IDs.
12. Define analytics events and guardrail metrics without collecting unnecessary personal data.
13. Review with users, product, design, engineering, QA, security, operations, and relevant domain experts.
14. Baseline the approved PRD and manage changes through versioned decisions.

## Outputs
Approved PRD, requirements traceability matrix, user stories, prioritised backlog, acceptance criteria, non-goals, and open decision log.

## Acceptance checks
- Each requirement has an ID, rationale, priority, owner, and acceptance criteria.
- Functional and non-functional requirements are both covered.
- Roles, permissions, failure states, data lifecycle, and dependencies are explicit.
- Test cases trace back to requirements.
- Scope and exclusions are clear.
- Stakeholders approve the baseline.

## Common failures
Writing implementation tasks instead of requirements; vague words such as fast/easy/secure without thresholds; missing error states; scope creep; PRD decisions contradicted by mockups or APIs.

## Human gate
Product owner approves scope and priority; engineering, QA, design, security, and domain reviewers approve feasibility and their areas.
