---
name: 08-ai-features-and-automation
description: Design AI and automation features with measurable value, evaluation, human oversight, permission boundaries, and safe fallbacks. Use when a product feature includes LLMs, agents, RAG, or automated decisions.
---

# Skill 08 — AI features and automation

## Purpose
Design AI-assisted features that solve a validated user problem and remain controllable, measurable, transparent, and safe when models fail.

## Trigger
Use when a product includes LLMs, agents, classifiers, recommendations, generative media, automation, retrieval, or model-based decisions.

## Inputs
User problem, PRD, data-flow map, model/vendor options, risk classification, quality expectations, budget/latency limits, and human oversight needs.

## Workflow
1. Confirm why AI is needed. Compare deterministic rules, search, workflow automation, and human processes before adding a model.
2. Define the user task, model role, allowed actions, prohibited actions, and fallback when AI is unavailable or uncertain.
3. Classify impact. Escalate decisions affecting health, money, employment, education, legal rights, safety, or children for specialist and governance review.
4. Decide what data may be sent to a model. Review retention, training use, location, access, and deletion terms. Minimise and redact personal/confidential data.
5. Treat prompts, documents, retrieved content, user uploads, and tool results as untrusted input. Defend against prompt injection and data exfiltration.
6. Separate instructions from data. Enforce tool permissions, allowlists, schemas, output validation, rate limits, and approval for consequential actions.
7. Build an evaluation set from representative, edge, adversarial, and failure cases. Obtain lawful rights for test data.
8. Measure task success, factuality, groundedness, refusal quality, bias/fairness, latency, cost, privacy, and safety appropriate to the task.
9. Require citations or source references for claims that must be grounded. Detect missing evidence rather than filling gaps.
10. Add confidence/abstention behaviour and a clear user correction or escalation route.
11. Keep deterministic validation for critical calculations, permissions, and business rules; do not delegate these to free-form model output.
12. Log safely: avoid secrets and unnecessary personal data. Record model/version, prompt/config version, tool calls, and outcome metadata.
13. Test model updates and vendor changes against the same evaluation suite before rollout.
14. Provide human review and an appeal/correction path for consequential outputs.

## Outputs
AI feature specification, data/vendor assessment, threat model, evaluation dataset, metrics, fallback/human-review design, and rollout plan.

## Acceptance checks
- AI solves a validated problem better than a simpler alternative.
- Tool permissions and data access follow least privilege.
- Prompt injection and untrusted content are tested.
- Hallucination, uncertainty, and failure handling are explicit.
- High-impact actions require suitable human oversight.
- Quality, latency, privacy, and cost are measured continuously.

## Common failures
Adding AI for marketing; allowing agents unrestricted tools; trusting generated code/SQL; using private documents without approval; treating model confidence as truth; testing only happy paths.

## Human gate
Product owner and engineering owner approve the feature. Privacy, security, legal, and domain specialists review according to impact.
