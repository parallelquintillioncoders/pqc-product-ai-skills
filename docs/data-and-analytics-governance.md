# Data and Analytics Governance

## Event design
For every event, define its business purpose, trigger, owner, properties, data classification, retention, and downstream use. Avoid identifiers and sensitive properties unless necessary and approved.

## Data quality
Validate event delivery, schema, duplicate handling, timestamps, consent state, and deletion propagation. Document missing or sampled data.

## Measurement
Choose outcome metrics and guardrails. Examples include task success, time to complete a task, error rate, reliability, accessibility defects, cost per successful workflow, and support burden.

## Governance
Restrict dashboard access, use aggregation where possible, set retention limits, and remove events that no longer support a decision. Do not infer sensitive traits or use analytics to manipulate vulnerable users. Treat correlations as signals, not proof of causation.
