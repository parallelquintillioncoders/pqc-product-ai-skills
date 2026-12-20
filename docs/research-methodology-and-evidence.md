# Research Methodology and Evidence Quality

This guide turns the research skill into a reviewable operating standard. Apply it proportionately: a rapid discovery scan needs a clear question and dated evidence; a high-impact or systematic review needs a pre-specified protocol and stronger quality assurance.

## 1. Research design selection

| Decision need | Useful methods | What the method can support | Main limitation |
|---|---|---|---|
| Understand needs and motivations | Interviews, contextual inquiry | Experiences, language, motivations, hypotheses | Recall and social-desirability bias |
| Understand real workflow | Observation, field study, task analysis | Steps, workarounds, context, handoffs | Context can change under observation |
| Understand behaviour over time | Diary / longitudinal study | Patterns and changes across time | Attrition and self-report |
| Diagnose interface problems | Qualitative usability testing | Where and why users struggle | Not a population prevalence estimate |
| Measure task outcomes | Quantitative usability test | Task success, time, error rate | Needs a defensible design and sample |
| Measure prevalence or distribution | Survey | Estimates for a defined target population | Sampling and nonresponse bias |
| Understand existing product behaviour | Analytics, logs, support data | Observed patterns and trends | Instrumentation and selection bias; weak on why |
| Understand external context | Desk/literature research | Published facts, official data, competitor evidence | Source quality, stale data, coverage gaps |
| Test causal impact | Randomised experiment or credible quasi-experiment | Effect under stated assumptions | Confounding, power, implementation and ethics |

Use mixed methods when necessary. For example, logs may show where abandonment happens, interviews can explain why, and usability tests can validate a proposed fix. Conflicting results are a research question, not a reason to average results.

## 2. Evidence-source appraisal

For every decision-critical source, record:

- Author / organisation and source type.
- Original URL or document identifier.
- Publication date, last-updated date, access date, and underlying data period.
- Geography, product tier/version, population, or unit of analysis.
- Method, sampling frame, sample size, and response/coverage information when available.
- Sponsorship, funding, affiliate relationships, or conflicts.
- Claim supported, direct evidence location, and relevant quotation/data point.
- Limitations, uncertainty, and independent corroboration.
- Quality judgement: high, moderate, low, or unknown—with a written reason.

A source may be authoritative but not directly relevant, recent but methodologically weak, or independent but based on a narrow sample. Do not collapse source quality into a single unqualified trust score.

## 3. Sampling and inference

- Define the target population before choosing participants or data sources.
- For qualitative work, recruit to cover meaningful roles, behaviours, environments, and edge cases; explain why coverage is sufficient. Saturation is a judgement about whether new sessions materially change themes, not a magic participant count.
- For iterative usability testing, use small rounds, fix discovered issues, and retest. The method is diagnostic, not automatically representative.
- For quantitative studies, justify sample size and sampling method against the intended inference, precision/power target, expected effect/variance, nonresponse, and subgroup comparisons.
- Label opt-in, convenience, panel, and volunteer samples. Do not describe them as representative without a defensible design.
- Keep synthetic/AI-generated responses out of human sample counts.

## 4. Qualitative and quantitative analysis

Qualitative analysis should explain how notes became codes, themes, and findings. Preserve disconfirming cases and minority viewpoints. Use anonymised excerpts linked to evidence IDs; do not let an AI-generated theme replace source-level verification.

Quantitative analysis must specify the denominator, exclusions, missing-data treatment, weighting, units, and statistical method. Report confidence intervals or margins of error only when supported by the sampling design and assumptions. Separate statistical significance from practical impact, and correlation from causation.

## 5. Research protocol levels

### Rapid evidence scan
Use for time-bounded product decisions. Define the question, search likely authoritative sources, record exact queries and dates, appraise important sources, and state the scan's limits. Do not call it a systematic review.

### Structured review
Use where the decision is costly, disputed, regulated, or relies on broad external evidence. Predefine scope, sources, queries, eligibility, extraction fields, and appraisal method; retain exclusions and reconcile reviewers where feasible.

### Systematic review
Use only when comprehensive evidence identification and synthesis are required. Pre-specify a protocol, search multiple appropriate sources, document selection/extraction and risk-of-bias processes, and report transparently. PRISMA 2020 is a reporting guideline for systematic reviews; use the full checklist and flow reporting when the review type requires it. Cochrane guidance is specialised for intervention reviews and should not be mechanically applied to ordinary product discovery.

## 6. Market and competitive research controls

- Bound the market by geography, buyer/user, use case, time period, buying unit, and revenue model.
- Calculate market size from explicit units and formulas. Compare top-down context with a bottom-up reachable customer/revenue model.
- Report TAM, SAM, and SOM separately with assumptions, source dates, ranges, constraints, and sensitivity. SOM must reflect realistic acquisition and delivery capacity.
- For competitor comparisons, compare like-for-like geography, plan, billing unit, feature availability, usage limits, and date.
- Include the status quo, manual processes, internal builds, open source, and non-consumption.
- Treat marketing claims and reviews as biased evidence unless independently corroborated.

## 7. AI-assisted research disclosure

Document the task AI performed (search expansion, summarisation, transcription, translation, coding, cleaning, or analysis), tool/model and date when known, which data it received, the human validation steps, and known limitations. Verify quotes, numbers, citations, and source context against original records. Synthetic participants are simulated inputs, not real users.

## 8. Decision memo minimum structure

1. Decision and primary research question.
2. Scope, geography, time range, and method.
3. Sources and sample details.
4. Findings linked to evidence IDs.
5. Contradictory and negative evidence.
6. Confidence and limitations.
7. Recommendation and trade-offs.
8. Assumptions and evidence that would change the decision.
9. AI-use and data-handling disclosure.
10. Human owner and review date.

## Reference standards and practical guidance

- NN/g's qualitative research overview distinguishes what qualitative and quantitative methods can support and explains method combinations and saturation: https://www.nngroup.com/articles/qual-research-methods/
- NN/g's method-selection framework maps methods to product-development stages and was reviewed in July 2026: https://www.nngroup.com/articles/which-ux-research-methods/
- GOV.UK's user research manual covers planning, participant recruitment, informed consent, privacy, accessibility, methods, analysis, and sharing: https://www.gov.uk/service-manual/user-research
- AAPOR Disclosure Standards (revised June 2026) specify transparency for population, sample, recruitment, instruments, field dates, quality controls, limitations, and AI use: https://aapor.org/standards-and-ethics/disclosure-standards/
- PRISMA 2020 provides a reporting checklist for systematic reviews: https://www.prisma-statement.org/
- Cochrane Handbook describes protocol-led systematic review methods, search/selection, bias assessment, synthesis, and interpretation, with a healthcare-intervention focus: https://www.cochrane.org/authors/handbooks-and-manuals/handbook

These are starting points, not substitutes for domain-specific standards, ethics review, or local law.
