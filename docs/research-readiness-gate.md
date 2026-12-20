# Research Readiness Gate

## Purpose

Prevent product requirements from becoming a polished document of untested assumptions. The gate checks whether the team has enough reliable evidence to define a product scope, what remains uncertain, and whether the next investment is justified.

This is a proportional decision gate, not a demand for a fixed number of interviews or a full formal study for every change.

## When it applies

Use before a new product PRD is baselined, before a major feature scope is committed, and when a material change introduces a new user group, workflow, market, platform, or risk.

For small, reversible changes, use existing user research, product analytics, support tickets, usability observations, and a short evidence review where they answer the question. A new round of interviews is not automatically required.

For mandatory work (such as a confirmed legal obligation, security remediation, end-of-life platform migration, or critical reliability fix), a scoped waiver may be appropriate. Record the authoritative trigger and the reason user-demand research is not the basis for proceeding. A waiver is not evidence of desirability or market demand.

## Gate outcomes

| Outcome | Meaning | What may proceed |
|---|---|---|
| PASS | Evidence is sufficient for the stated decision and proposed scope; major limitations are understood. | Product brief and solution-committing PRD may proceed within the approved scope. |
| CONDITIONAL PASS | A limited next step is justified, but key assumptions or gaps remain. | Only bounded discovery, prototypes, experiments, or validation tasks. No implementation-ready PRD baseline. |
| HOLD / STOP | Evidence is insufficient, materially contradictory, or indicates the opportunity should not proceed. | No solution commitment. Gather evidence, reframe, pause, or stop. |
| WAIVER | Work is required for a documented non-demand reason and the waiver is approved by accountable owners. | Only the mandatory, explicitly scoped work. Do not claim user validation or product-market fit. |

Do not convert CONDITIONAL PASS into PASS just to meet a date. Record what must change and who will re-evaluate it.

## Minimum review

The reviewer should establish:

1. **Decision clarity:** a real decision, target outcome, and scope are written down.
2. **Problem framing:** the problem is stated without prematurely prescribing a solution.
3. **User and context coverage:** affected user roles, buyers, operators, support staff, non-users, and relevant edge groups have been considered.
4. **Current-state evidence:** the team understands what people do now, including manual workarounds, other channels, failure points, and reasons not to switch.
5. **Method fit:** the methods used are suitable for the question. Existing credible research and operational data can count; primary research is used where uncertainty cannot be answered otherwise.
6. **Source quality:** evidence has traceable IDs, dates, context, source/sample quality, limitations, and conflicts/sponsorship where relevant.
7. **Inclusive coverage:** accessibility, assistive technology, language, digital access, low-bandwidth, and support needs are considered where relevant. Missing groups are disclosed.
8. **Triangulation:** major claims are checked across independent or complementary sources when practical. Contradictory and negative evidence remains visible.
9. **Uncertainty:** assumptions, confidence, and evidence gaps are explicit. Synthetic/AI-generated participants are never counted as human evidence.
10. **Value and feasibility:** desirability, technical feasibility, operational impact, affordability, security, privacy, accessibility, and applicable obligations are considered.
11. **Measurement:** the problem baseline, intended user outcome, success metric, and guardrail metric are defined or their absence is justified.
12. **Decision ownership:** the product owner accepts the gate outcome, conditions, scope, and next action.

No single interview, survey response, market report, stakeholder opinion, AI-generated persona, or competitor feature list is sufficient by itself to validate a broad product opportunity.

## How to run the review

1. Complete [research-readiness-gate.md template](../templates/research-readiness-gate.md).
2. Link each finding to the research evidence register and source records.
3. Invite product, research, design, engineering, QA, operations, and relevant domain/security/privacy reviewers according to risk.
4. Review counter-evidence and missing perspectives before the recommendation.
5. Select PASS, CONDITIONAL PASS, HOLD/STOP, or WAIVER.
6. Record conditions, owners, review date, and approvers.
7. Link the gate ID in the product brief and PRD.
8. Reopen the gate when material assumptions, user groups, workflows, geography, or risk change.

## PRD traceability rule

Every material PRD requirement must point to at least one of:
- USER-EVIDENCE: user research, observed behaviour, or appropriately interpreted usage/support evidence.
- EXTERNAL-EVIDENCE: relevant, dated external research or authoritative data.
- MANDATE: authoritative legal, contractual, security, safety, or platform obligation and reviewer.
- TECHNICAL-CONSTRAINT: verified technical or operational constraint.
- HYPOTHESIS: unvalidated assumption with owner, risk, and validation test.

A requirement without a basis must be marked as an open hypothesis, not quietly written as a fact. Requirements derived from the gate's evidence should not exceed what that evidence supports.

## Exceptions and waivers

A waiver must include:
- Exact mandatory trigger and authoritative evidence.
- Scope limited to the work needed to satisfy the trigger.
- Why normal user-demand validation is not applicable or cannot precede the work.
- Known user impact and risks.
- Compensating validation or post-change research plan.
- Product owner and relevant domain/security/privacy/legal approvers.
- Expiry or review date.

Urgency alone is not an evidence waiver. A waiver cannot be used to disguise a preferred feature or weak product idea as mandatory work.

## Continuous research

Passing this gate does not end research. Continue lightweight research during alpha/prototyping, design, delivery, and live operations. Reopen discovery when real behaviour, support signals, analytics, changing market conditions, or new user groups challenge the original assumptions.

## Reference basis

- [GOV.UK: How the discovery phase works](https://www.gov.uk/service-manual/agile-delivery/how-the-discovery-phase-works): understand users, constraints, current problem, options, and whether to proceed before committing to build.
- [GOV.UK: Learning about users and their needs](https://www.gov.uk/service-manual/user-research/start-by-learning-user-needs): research current tasks, channels, frustrations, and user needs; continue research across phases.
- [GOV.UK: User research in discovery](https://www.gov.uk/service-manual/user-research/user-research-in-discovery): research a broad range of users, including people with access needs and those supporting users, before planning/design/build.
- [GOV.UK Service Standard, point 1](https://www.gov.uk/service-manual/service-standard/point-1-understand-user-needs): focus on user problems rather than predetermined solutions and test assumptions early.

These are useful public-sector service-design references, not universal laws or a substitute for domain-specific obligations. Apply proportionately to the product and territory.
