# AI Product Safety and Evaluation

Use AI only when it has a clear user benefit that is not better served by deterministic logic or a simpler workflow.

## Before implementation
- Define the model's role, scope, permitted actions, prohibited actions, and fallback.
- Identify impact level and whether decisions could affect safety, rights, money, health, employment, education, or children.
- Review data handling, vendor terms, retention, training, access, location, and deletion.
- Threat-model prompt injection, data exfiltration, tool misuse, insecure outputs, and over-trust.
- Define human oversight, correction, appeal, and escalation.

## Evaluation
Build representative, edge, adversarial, and failure cases. Measure task success, factuality, groundedness, refusal quality, fairness/bias, privacy, latency, and cost as appropriate. Re-evaluate after model, prompt, tool, data, or vendor changes.

## Runtime controls
Use allowlisted tools, least privilege, schema validation, output validation, rate limits, deterministic checks for critical rules, and explicit approval for consequential actions. Log only necessary metadata; do not leak secrets or personal information.

## Release rule
Never claim an AI feature is safe or reliable from a few demonstrations. Use ongoing monitoring, human escalation, and a rollback/disable path.
