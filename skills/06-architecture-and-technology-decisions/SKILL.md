---
name: 06-architecture-and-technology-decisions
description: Choose and document software architecture, platforms, technology, and system boundaries. Use when planning a new product, evaluating technical options, scaling, or making significant engineering decisions.
---

# Skill 06 — Software architecture and technology decisions

## Purpose
Design a system that meets product requirements while balancing complexity, cost, performance, security, reliability, maintainability, and team capability.

## Trigger
Use before selecting a stack, creating service boundaries, choosing infrastructure, or making a high-impact technical change.

## Inputs
Approved PRD, expected usage, data classification, integrations, availability/performance needs, team skills, budget, deployment constraints, and security risks.

## Workflow
1. Translate requirements into architecture drivers and measurable constraints.
2. Identify system context, user/client types, external systems, trust boundaries, and data flows.
3. Compare viable architecture styles and deployment models. Prefer the simplest design that satisfies current and credible near-term needs.
4. Evaluate technologies for maturity, support lifecycle, licensing, ecosystem, security history, interoperability, operational burden, and team experience.
5. Define components, responsibilities, dependency direction, API boundaries, and failure isolation.
6. Design identity, authorization, secrets, encryption, audit, backup, recovery, and data lifecycle.
7. Plan scalability and performance from workload assumptions, not arbitrary complexity.
8. Define availability objectives, graceful degradation, retries, timeouts, idempotency, and disaster recovery.
9. Identify vendor lock-in, migration cost, exit strategy, and business continuity risks.
10. Record alternatives, trade-offs, assumptions, and a decision owner in an architecture decision record.
11. Validate risky decisions with a prototype, benchmark, spike, or proof of concept.
12. Revisit decisions when measurable assumptions change.

## Outputs
System context diagram, component diagram, data-flow/trust-boundary map, technology comparison, architecture decision records, non-functional requirements, and risk list.

## Acceptance checks
- Each major component has clear responsibility and owner.
- Architecture meets documented non-functional constraints.
- Security and privacy boundaries are visible.
- Critical dependencies and failure modes have mitigation.
- Technology decisions include alternatives and trade-offs.
- Operations and migration are considered before implementation.

## Common failures
Premature microservices; selecting technology by popularity; ignoring operational costs; assuming cloud services solve architecture; undocumented shared databases; unplanned vendor lock-in.

## Human gate
Technical lead/architect approves the design. Security, data, operations, and domain specialists review high-risk decisions.
