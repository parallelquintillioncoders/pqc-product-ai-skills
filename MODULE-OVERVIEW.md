# Software Product — Human-Friendly Module Overview

This page explains the complete product-development skill library in one place. Read this before opening individual skills.

## The whole journey in one line

**Idea → Discover the problem → Check evidence → Define and prototype → Build and verify → Launch and operate → Improve ↺**

This is an iterative lifecycle, not a rigid waterfall. New evidence can send work back to discovery or design. The phases follow the widely used Discovery, Alpha, Beta, and Live pattern: learn before building, test possible solutions, build and improve a working service, then continue learning after launch.

## Install the skills

To install the complete library with one terminal command, see [Install all skills](INSTALL.md).

## 1. Lifecycle map

| Stage | Modules used | What the team is trying to answer | Main output / handoff | Typical human lead |
|---|---|---|---|---|
| **1. Discover** | 01 Discovery, 02 User Research, 03 Market Analysis, 15 Research Methodology | Is there a real problem? Who has it? How is it handled today? What alternatives exist? | Problem brief, user needs/journeys, alternatives matrix, evidence register and research synthesis | Product manager + research lead |
| **2. Decide: Research Readiness Gate** | Gate between discovery and PRD; not a numbered skill | Is the evidence strong enough to commit to defining a solution? What is still unknown? | PASS, CONDITIONAL PASS, HOLD/STOP, or a scoped WAIVER with owner and conditions | Product owner, with relevant reviewers |
| **3. Shape and prototype (Alpha)** | 04 PRD, 05 UX/UI, 06 Architecture, 07 Data/APIs; 08 AI and 14 Search only when relevant | What should the product do? Can people understand/use it? Can the proposed system work? | Gate-approved product brief, draft/baselined PRD, user flows/prototype, architecture and API/data decisions | Product + design + engineering leads |
| **4. Build and verify (Beta)** | 09 Engineering, 10 QA, 11 Security/Privacy, 12 DevOps/Operations | Does the working product meet its requirements safely and reliably? | Working release candidate, test evidence, resolved defects, security/privacy controls, deployment and rollback plan | Engineering lead + QA lead |
| **5. Launch and operate (Live)** | 12 DevOps/Operations, 13 Analytics; 05, 10 and 11 continue as needed | Is the live product reliable? Are users achieving the expected outcome? | Release approval, monitoring, support process, outcome metrics and improvement backlog | Product owner + operations |
| **6. Improve or retire** | 13 Analytics, then whichever modules the change requires; 11 and 12 support safe retirement | What should change next? Should the service continue, migrate, or be retired? | Prioritised next iteration, migration/archival plan, or decommission decision | Product owner + operations + data/security owners |

**Important:** the gate is a decision checkpoint, not another research document. A PRD may exist as a draft earlier, but it cannot be baselined as committed scope before PASS or an approved, narrowly scoped mandatory-work WAIVER. CONDITIONAL PASS permits bounded validation only.

## 2. Every specialist module in plain language

| Module | Simple purpose | Main question it answers | Typical output |
|---|---|---|---|
| **01 — Product Discovery** | Understand and validate the problem | What problem is worth solving? | Problem brief, assumptions and validation decision |
| **02 — User Research** | Understand people and their real workflows | Who uses the product, what are they trying to do, and where do they struggle? | Research plan, user needs, personas/segments and journeys |
| **03 — Market & Competitor Analysis** | Understand alternatives and commercial context | What do users use today, and why would they switch? | Competitor/alternative matrix, positioning and market assumptions |
| **04 — Requirements & PRD** | Turn approved needs into clear scope | What exactly must the product do, and how will we accept it? | PRD, requirements IDs, priorities and acceptance criteria |
| **05 — UX/UI & Accessibility** | Make the product understandable and usable | How should people complete tasks across devices and access needs? | User flows, wireframes/prototypes, design system and accessibility checks |
| **06 — Architecture & Technology** | Decide the system structure | What technical approach fits the product constraints? | Architecture, trade-offs and decision records |
| **07 — Data, APIs & Integrations** | Define information and system boundaries | What data is stored, who owns it, and how do systems communicate? | Data model, API contracts and integration rules |
| **08 — AI Features & Automation** *(optional)* | Add AI only where it creates justified value | Does this need AI, and how will it be controlled and evaluated? | AI feature specification, evaluation and human-oversight plan |
| **09 — Software Engineering** | Build the working product | How do we implement it reliably and maintainably? | Code, reviews, builds and implementation records |
| **10 — Test Cases & QA** | Prove the product behaves as expected | What can fail, and what evidence shows the requirement passed? | Test suite, execution evidence and defect register |
| **11 — Security, Privacy & Compliance** *(cross-cutting)* | Protect users, information and the business | Who can access what, what data is necessary, and what risks must be controlled? | Threat model, data controls, privacy and security review |
| **12 — DevOps, Release & Operations** | Deliver and run the service | How do we deploy, monitor, recover and support it? | CI/CD, environments, release/rollback and operations plan |
| **13 — Analytics & Improvement** | Learn from real usage | Are users achieving the intended outcomes, and what should improve? | Metrics, feedback analysis and improvement backlog |
| **14 — Product Search & Discovery** *(conditional)* | Design search over product/catalogue data | Can users find the right product using real-world queries and filters? | Search brief, catalogue contract, ranking rules and search tests |
| **15 — Research Methodology & Evidence Synthesis** | Make research trustworthy and decision-ready | Are the sources, methods, sample and conclusions reliable enough? | Research protocol, search log, evidence register and synthesis |

The numbers are stable skill IDs, not a mandatory execution order. Modules 08 and 14 are used only when the product needs AI/automation or catalogue search.

## 3. What happens at the Research Readiness Gate?

| Gate result | Human meaning | What can happen next |
|---|---|---|
| **PASS** | Evidence is sufficient for the specific scope being considered | Approve the product brief and prepare/baseline the PRD |
| **CONDITIONAL PASS** | There is a plausible opportunity, but important evidence is missing | Run only the agreed interviews, prototype tests, pilots or other validation |
| **HOLD / STOP** | The problem, evidence or feasibility does not justify the proposed commitment | Reframe, gather better evidence, pause or stop |
| **WAIVER** | Work is mandatory for another documented reason, such as a security or legal requirement | Proceed only with that required scope; do not claim that user demand was validated |

A PASS does not mean every feature is proven. Each requirement must still link to user evidence, external evidence, a mandate, a verified technical constraint, or a clearly labelled hypothesis with an owner and validation plan.

## 4. One simple example: an inventory-management product

Imagine someone says: **“Build me an inventory app.”**

| Step | What the team actually does | Example result |
|---|---|---|
| Discover | Speak with the people handling stock, observe the current process, and inspect existing spreadsheets, support issues or stock records. | The real problem may be missed reorders and inconsistent stock counts—not simply the absence of an app. |
| Research gate | Check whether the problem is repeated, important, and understood across the relevant user roles. Record gaps and approve only a justified scope. | PASS for a basic stock-control workflow; demand for AI forecasting remains unproven. |
| Define / Alpha | Write requirements and test a prototype with users before committing to a full build. | Product requirement: show available stock and warn an authorised user when quantity reaches the configured reorder level. |
| Build / Beta | Implement inventory records, stock movements, permissions, APIs and the chosen alert flow. | A working inventory product is available to a controlled pilot group. |
| Verify | Test duplicate stock entries, incorrect quantities, permissions, concurrent updates, alert rules, recovery and usability. | QA evidence shows which requirements pass and which defects block release. |
| Launch / Live | Deploy, monitor errors and collect feedback and outcome metrics. | Track stock discrepancies, missed reorders, alert delivery and task completion. |
| Improve | Revisit assumptions and prioritise the next change using actual evidence. | Improve receiving workflow first; only research forecasting if a real need appears. |

The example is illustrative. It does not prescribe a fixed sample size, technology stack, or feature list.

## 5. Modules that continue across the whole lifecycle

Some work must not be left until the end:

- **05 Accessibility:** consider keyboard use, screen readers, contrast, language and device constraints during design and implementation.
- **10 QA:** derive tests from requirements early; execute them throughout development and before release.
- **11 Security and privacy:** review data collection, access, threats, retention and controls from discovery through operations.
- **13 Analytics:** define success and guardrails before launch, then use real outcomes to guide improvements.
- **15 Research methodology:** use whenever an important decision depends on uncertain evidence, not only at the beginning.

## 6. Who should read what?

| Human role | Start with these modules |
|---|---|
| Founder / business owner | 01, 03, 15, Research Readiness Gate, 04 |
| Product manager / business analyst | 01–04, 13, 15 |
| UX/UI designer | 02, 04, 05, 10 |
| Architect / technical lead | 04, 06, 07, 08/14 when relevant, 11 |
| Developer | 04, 06, 07, 09, 10, 11 |
| QA engineer | 04, 05, 09, 10, 11 |
| DevOps / operations | 06, 07, 09, 11, 12, 13 |
| AI or search specialist | 08 or 14, plus 06, 07, 10 and 11 |

## 7. How to use this library

1. Start with this page to understand the whole journey.
2. Open the relevant specialist skill for the current task.
3. Use its template to produce a tangible document or decision record.
4. Check the relevant quality gate before handing work to the next stage.
5. Keep the evidence, decisions, requirements, and tests linked.
6. Return to discovery whenever new facts invalidate an earlier assumption.

## Reference basis

The lifecycle map is informed by public digital-service delivery guidance that describes Discovery, Alpha, Beta and Live as distinct but iterative phases, with continued user research and improvement after launch:

- [Digital Public Services Wales — The phases of agile delivery](https://digitalpublicservices.gov.wales/guidance-and-standards/service-manual/delivering-services-agile-way/the-phases-of-agile-delivery)
- [New Zealand Government — Digital lifecycle](https://www.digital.govt.nz/standards-and-guidance/strategy-and-planning/digital-lifecycle)

This repository adapts those phase concepts for a general software product skill library; it is not a government compliance framework.
