# PQC Software Product AI Skills

A modular skill system for discovering, planning, designing, building, testing, releasing, and improving software products. It supports web, mobile, desktop, SaaS, internal tools, APIs, enterprise platforms, and AI-enabled products.

**Core principle:** build the right product for a real user problem; make requirements testable; design security, privacy, accessibility, reliability, and maintainability into the product from the beginning.

## Understand the whole system first

**New here?** Start with the [Human-Friendly Module Overview](MODULE-OVERVIEW.md). It maps every module to the product lifecycle, explains the handoffs and Research Readiness Gate, and walks through one simple example from idea to live product.

### Product journey at a glance

| Stage | Modules | What happens | Output |
|---|---|---|---|
| Discover | 01, 02, 03, 15 | Understand users, problem, current process and alternatives | Problem brief + research evidence |
| Decide | Research Readiness Gate | Decide whether evidence supports the proposed next step | PASS / CONDITIONAL / HOLD / WAIVER |
| Shape / Alpha | 04, 05, 06, 07; 08/14 if relevant | Define scope, prototype experience and validate technical approach | Approved PRD + tested prototype |
| Build / Beta | 09, 10, 11, 12 | Implement, test, secure and prepare release | Verified release candidate |
| Live / Improve | 12, 13; 05/10/11 continue | Operate, measure outcomes and improve | Stable service + improvement backlog |

See the [full module-by-module table](MODULE-OVERVIEW.md) for each module's purpose, question, output, ownership and an end-to-end example.

## Start here

1. Read the master orchestration skill in SKILL.md.
2. Write the problem brief without prescribing a solution.
3. Plan and perform proportionate research using Skill 15 and the relevant discovery/user/market skills.
4. Record sources, samples, limitations, counter-evidence, assumptions, and findings.
5. Complete the Research Readiness Gate. Do not baseline a solution-committing PRD before PASS or a scoped mandatory-work WAIVER.
6. Create the product brief and PRD only within the approved scope; link each material requirement to evidence, a mandate, a verified constraint, or a labelled hypothesis.
7. Create a test plan while requirements are being defined—not at the end.
8. Review security, privacy, accessibility, architecture, and operational needs before implementation.
9. Continue research and validation throughout delivery and live operation.

## Specialist skills

See skills/README.md.

| # | Skill | Outcome |
|---|---|---|
| 01 | Product discovery and problem validation | Evidence that the problem is worth solving |
| 02 | User research and personas | Research-backed user needs and journeys |
| 03 | Market and competitor analysis | Alternatives, differentiation, and market assumptions |
| 04 | Requirements and PRD | Clear scope, workflows, and testable requirements |
| 05 | UX/UI and accessibility | Usable, accessible product experience |
| 06 | Architecture and technology decisions | Maintainable system design and documented trade-offs |
| 07 | Data, APIs, and integrations | Reliable contracts, data models, and integrations |
| 08 | AI features and automation | Controlled, measurable AI functionality where needed |
| 09 | Software engineering and implementation | Secure, maintainable implementation |
| 10 | Test cases and quality assurance | Verification from plan through production |
| 11 | Security, privacy, and compliance | Threat controls, data governance, and risk decisions |
| 12 | DevOps, release, and operations | Reproducible builds, deployment, monitoring, and recovery |
| 13 | Product analytics and continuous improvement | Evidence-led iteration and lifecycle maintenance |
| 14 | Product search and discovery | Product catalogue search, relevance, ranking, facets, and search QA |
| 15 | Research methodology and evidence synthesis | Reproducible research, source appraisal, sampling, triangulation, AI disclosure, and decision memos |

## Mandatory research-to-PRD gate

A product PRD must not be baselined until the [Research Readiness Gate](docs/research-readiness-gate.md) is PASS or a scoped mandatory-work WAIVER is approved. CONDITIONAL PASS permits bounded discovery/prototyping only; HOLD/STOP prevents solution commitment. Each material PRD requirement must trace to evidence, an authoritative mandate, a verified technical constraint, or an explicitly unvalidated hypothesis with a validation plan. The gate does not demand a fixed number of interviews: existing credible research, analytics, support records, and external evidence can count when they answer the decision.

Use [Research Methodology and Evidence Synthesis](skills/15-research-methodology-and-evidence-synthesis/SKILL.md) for decision-critical desk research, literature reviews, user studies, surveys, market sizing, competitor intelligence, and mixed-method synthesis. Reusable evidence/search logs, gate records, and synthesis templates are indexed in templates/README.md.

## Mandatory project artifacts

Maintain a problem brief, research protocol, evidence register, synthesis, Research Readiness Gate decision, product brief, PRD, evidence-to-requirement traceability, user journeys, design references, architecture decisions, API/data contracts, risk register, test-case suite, deployment/rollback plan, analytics plan, and release approval. Not every product needs every artifact; mark irrelevant items as Not Applicable with a reason.

## Folder structure

- SKILL.md: end-to-end product orchestration.
- skills/: independent specialist instructions.
- docs/: lifecycle, quality, security, architecture, AI, accessibility, and operations guidance.
- templates/: reusable product records.
- examples/: fictional examples and test fixtures.
- CONTRIBUTING.md: standards for adding or changing skills.
- ROADMAP.md: future module plan.

## Non-negotiable standards

- Do not build features solely because they are fashionable; validate the problem and user value.
- Distinguish facts, assumptions, decisions, and open questions.
- Every important requirement must have observable acceptance criteria.
- Create test cases alongside requirements and run them at each milestone.
- Apply least privilege, secure defaults, data minimisation, and privacy-by-design.
- Make accessibility and failure states part of design, not polish at the end.
- Do not put secrets, production data, or personal data in public prompts, logs, examples, or repositories.
- AI output and generated code require review, testing, licence/provenance checks, and human ownership.
- A passing build does not prove a safe, secure, usable, or production-ready product.

## Scope note

This is an engineering and product-development framework, not legal, security-certification, medical, financial, or compliance advice. Verify applicable standards and laws for each product, sector, and territory. Obtain specialist review for regulated, high-risk, or safety-critical systems.


## Dedicated catalogue-search capability

For e-commerce, marketplaces, B2B catalogues, spare parts, or internal inventory, use the dedicated [Product Search and Discovery skill](skills/14-product-search-and-discovery/SKILL.md). It includes catalogue data contracts, query understanding, autocomplete, relevance, ranking, facets, filters, inventory/price freshness, analytics, security, and search-specific test suites.
