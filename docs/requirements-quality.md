# Requirements Quality Standard

A requirement is useful only when it is clear, necessary, feasible, prioritised, traceable, and verifiable.

## Requirement checklist
- Unique ID and concise title.
- User/business problem and rationale.
- Actor, role, permission, and context.
- Preconditions and trigger.
- Expected behaviour and business rules.
- Validation, errors, and recovery behaviour.
- Data inputs, outputs, ownership, sensitivity, and retention.
- Priority and release target.
- Dependencies and constraints.
- Observable acceptance criteria.
- Linked test-case IDs and owner.

## Non-functional requirement checklist
Specify measurable expectations for performance, availability, reliability, security, privacy, accessibility, compatibility, scalability, maintainability, audit, observability, and operating cost. Avoid adjectives such as "fast", "secure", "easy", or "highly scalable" without a measurable target or review method.

## Requirement review
Review for ambiguity, duplication, contradiction, unnecessary complexity, missing actors, missing failure states, hidden assumptions, and untestable language. Keep non-goals explicit.

## Change control
A changed requirement receives a version, reason, impact assessment, affected designs/API/data/tests, approval, and retest plan. Do not update a PRD silently after implementation has begun.
