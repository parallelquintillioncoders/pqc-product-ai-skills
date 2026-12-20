# PQC Product AI Skills

A practical, modular skill library for taking software products from an idea to validated scope, design, engineering, launch, and continuous improvement.

**Human-first documentation. Agent-ready instructions. Evidence before commitment.**

## Start here

- **Human guide:** [Module Overview](MODULE-OVERVIEW.md) explains the whole process, all 15 modules, ownership, handoffs, gates, and a worked example.
- **AI agent guide:** [Master SKILL.md](SKILL.md) orchestrates the complete product lifecycle.
- **Templates:** [Reusable templates](templates/README.md) turn the skills into concrete project records.
- **Reference docs:** [Documentation index](docs/README.md) explains the methods, quality gates, security, architecture, and operations.

## Install all skills with one command

Requires Node.js 22.20 or later. Run this from your project directory to install every product skill for the supported coding agents:

```bash
npx skills add parallelquintillioncoders/pqc-storytelling-media-ai-skills --all
```

This uses the currently active GitHub repository name. Once the requested rename to `pqc-product-ai-skills` is completed, the command becomes:

```bash
npx skills add parallelquintillioncoders/pqc-product-ai-skills --all
```

See [INSTALL.md](INSTALL.md) for project-wide vs global installation, selective installation, and verification. The CLI's `--all` option installs all skills from the repository to all detected agents without interactive selection.

## Product lifecycle at a glance

| Stage | Modules | What happens | Main handoff |
|---|---|---|---|
| **1. Discover** | 01, 02, 03, 15 | Understand the problem, users, current workflows, alternatives, and evidence | Problem brief + research evidence |
| **2. Decide** | Research Readiness Gate | Decide whether the evidence supports the proposed next step | PASS / CONDITIONAL PASS / HOLD-STOP / WAIVER |
| **3. Shape & prototype** | 04, 05, 06, 07; 08/14 when relevant | Define scope, test the experience, and validate the technical approach | Approved PRD + prototype + architecture decisions |
| **4. Build & verify** | 09, 10, 11, 12 | Implement, test, secure, and prepare the release | Verified release candidate |
| **5. Launch & improve** | 12, 13; 05/10/11 continue as needed | Operate, measure user outcomes, and prioritise improvements | Live service + improvement backlog |

The stages are iterative. Research continues after discovery, and new evidence can reopen earlier decisions.

## The 15 modules in plain language

| # | Module | Human understanding | Detailed agent instruction |
|---|---|---|---|
| 01 | Product Discovery | Is this a real problem worth solving? | [SKILL.md](skills/01-product-discovery/SKILL.md) |
| 02 | User Research | Who are the users, and how do they work today? | [SKILL.md](skills/02-user-research-and-personas/SKILL.md) |
| 03 | Market & Competitor Analysis | What alternatives exist, and why would users switch? | [SKILL.md](skills/03-market-and-competitor-analysis/SKILL.md) |
| 04 | Requirements & PRD | What exactly should be built, and how will it be accepted? | [SKILL.md](skills/04-requirements-and-prd/SKILL.md) |
| 05 | UX/UI & Accessibility | How should people complete tasks easily and accessibly? | [SKILL.md](skills/05-ux-ui-and-accessibility/SKILL.md) |
| 06 | Architecture & Technology | What system design fits the product constraints? | [SKILL.md](skills/06-architecture-and-technology-decisions/SKILL.md) |
| 07 | Data, APIs & Integrations | What information is managed, and how do systems connect? | [SKILL.md](skills/07-data-apis-and-integrations/SKILL.md) |
| 08 | AI Features & Automation | Where does AI add value, and how is it controlled? | [SKILL.md](skills/08-ai-features-and-automation/SKILL.md) |
| 09 | Software Engineering | How should the product be implemented and maintained? | [SKILL.md](skills/09-software-engineering/SKILL.md) |
| 10 | Test Cases & QA | What can fail, and what proves it works? | [SKILL.md](skills/10-test-cases-and-qa/SKILL.md) |
| 11 | Security, Privacy & Compliance | How are users, data, and the business protected? | [SKILL.md](skills/11-security-privacy-and-compliance/SKILL.md) |
| 12 | DevOps & Operations | How is the product deployed, monitored, and recovered? | [SKILL.md](skills/12-devops-release-and-operations/SKILL.md) |
| 13 | Analytics & Improvement | Are users getting the intended outcome? | [SKILL.md](skills/13-product-analytics-and-improvement/SKILL.md) |
| 14 | Product Search & Discovery | Can users find the right catalogue item? | [SKILL.md](skills/14-product-search-and-discovery/SKILL.md) |
| 15 | Research Methodology | Are the research methods and evidence trustworthy? | [SKILL.md](skills/15-research-methodology-and-evidence-synthesis/SKILL.md) |

Modules 08 and 14 are conditional: use them when the product needs AI/automation or catalogue search. Security, privacy, accessibility, QA, research, and operations are cross-cutting disciplines—not last-minute tasks.

## The Research Readiness Gate

A solution-committing PRD must not be baselined until the gate is approved.

| Result | Meaning |
|---|---|
| **PASS** | Evidence is sufficient for the stated scope |
| **CONDITIONAL PASS** | Only bounded discovery or validation may continue |
| **HOLD / STOP** | Reframe, investigate further, pause, or stop |
| **WAIVER** | Proceed only with a documented mandatory scope; this does not prove user demand |

Read the [gate policy](docs/research-readiness-gate.md) and use the [gate template](templates/research-readiness-gate.md).

## How humans and AI agents should use this repository

| Audience | Start with | Then use |
|---|---|---|
| Founder / product owner | This README + [Module Overview](MODULE-OVERVIEW.md) | Problem brief, evidence, gate, product brief, PRD |
| Product manager / business analyst | [Module Overview](MODULE-OVERVIEW.md) | Skills 01–04, 13, 15 and their templates |
| Designer / architect / developer / QA | Relevant module in the table above | Its SKILL.md, related docs, templates, and test cases |
| AI agent | [Master SKILL.md](SKILL.md) | Relevant specialist SKILL.md files and required human gates |

**For AI agents:** use SKILL.md files as the operational instructions. Use README and MODULE-OVERVIEW for human context and navigation. Do not treat a module summary as a substitute for its detailed skill, and do not claim approvals, research findings, test passes, or compliance without evidence.

## Repository structure

- `SKILL.md` — master AI-agent orchestration for the software product lifecycle.
- `skills/` — 15 detailed specialist AI-agent skills.
- `MODULE-OVERVIEW.md` — human-friendly end-to-end map and worked scenario.
- `docs/` — methods, quality gates, research, architecture, security, search, and operations.
- `templates/` — problem, research, gate, PRD, architecture, QA, release, analytics, and search templates.
- `examples/` — fictional examples and test fixtures.
- `PRODUCT-GUIDE.md` — extended package guide.
- `storytelling-media/` — separate companion skills for stories, animation, film, and screen-media production.

## Non-negotiable principles

1. Validate the user problem before committing to a solution.
2. Distinguish facts, assumptions, decisions, and open questions.
3. Trace every material requirement to evidence, a mandate, a verified constraint, or a labelled hypothesis.
4. Design accessibility, privacy, security, testability, and operations into the product from the start.
5. Keep human owners accountable for business, safety, legal, security, privacy, and release decisions.
6. Continue learning after launch; revisit assumptions when actual behaviour contradicts them.

**Repository name target:** `pqc-product-ai-skills`

For detailed module responsibilities, handoffs, roles, and the inventory-product example, read [MODULE-OVERVIEW.md](MODULE-OVERVIEW.md).
