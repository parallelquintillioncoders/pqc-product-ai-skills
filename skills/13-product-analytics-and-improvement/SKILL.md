---
name: 13-product-analytics-and-improvement
description: Measure product outcomes, adoption, task success, reliability, and user feedback. Use after launch or when prioritising product improvements and validating outcomes.
---

# Skill 13 — Product analytics and continuous improvement

## Purpose
Measure whether the product delivers user and business outcomes, identify friction and quality issues, and prioritise responsible improvements.

## Trigger
Use after launch, during pilots, for feature experiments, or when adoption, retention, satisfaction, costs, or support needs change.

## Inputs
Product goals, event taxonomy, privacy constraints, operational metrics, user feedback, support data, and current roadmap.

## Workflow
1. Start from product outcomes and user tasks, not vanity metrics.
2. Define a small metric tree linking business outcomes to user behaviour and product quality.
3. Choose leading indicators, lagging outcomes, and guardrail metrics (for example errors, abandonment, complaints, accessibility failures, or support load).
4. Define event names, properties, ownership, trigger conditions, and data retention. Avoid collecting unnecessary personal or sensitive information.
5. Validate instrumentation with test events and ensure consent/notice and applicable privacy controls are met.
6. Establish baselines and segment only where there is a legitimate purpose and adequate sample. Avoid sensitive profiling.
7. Combine quantitative signals with voluntary interviews, usability sessions, support themes, and qualitative feedback.
8. Check for bias, seasonality, sample distortion, missing data, and confounding factors.
9. Use experiments only where ethical and statistically appropriate. Predefine hypothesis, primary metric, guardrails, duration, and stop conditions.
10. Do not claim causation from correlation or small uncontrolled samples.
11. Prioritise improvements by user value, reach, confidence, effort, risk, and strategic fit.
12. Review incidents, defects, outages, and support problems as product evidence.
13. Communicate what changed and why. Re-measure after release.
14. Periodically review whether analytics remain useful, lawful, and proportionate; delete unused events and data.

## Outputs
Metric tree, event taxonomy, dashboard specification, feedback synthesis, experiment record, prioritised improvement backlog, and outcome review.

## Acceptance checks
- Metrics connect to product goals and user outcomes.
- Collection has a clear purpose and minimises personal data.
- Baselines and limitations are documented.
- Guardrail metrics are monitored alongside growth metrics.
- Experiments have predefined criteria and do not mislead users.
- Improvement decisions have evidence and owners.

## Common failures
Optimising sign-ups while ignoring task success; measuring clicks without context; collecting everything; calling correlation causation; ignoring negative feedback or user harm.

## Human gate
Product owner approves interpretation and roadmap changes. Privacy/security owners review changes to data collection.
