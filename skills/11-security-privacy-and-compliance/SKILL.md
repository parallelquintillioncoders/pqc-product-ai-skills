---
name: 11-security-privacy-and-compliance
description: Assess and reduce product security, privacy, data-protection, and compliance risks. Use when designing authentication, authorization, data processing, integrations, threat models, or regulated workflows.
---

# Skill 11 — Security, privacy, and compliance engineering

## Purpose
Identify and reduce risks to users, data, systems, business continuity, and legal obligations throughout product development.

## Trigger
Use during discovery, data/architecture design, vendor selection, implementation, release, and any material system or data-flow change.

## Inputs
Data inventory, architecture and trust boundaries, user roles, threat actors, vendor list, target territories, industry, and applicable policies.

## Workflow
1. Identify assets, data types, users, privileged roles, entry points, external dependencies, and trust boundaries.
2. Classify data and document purpose, lawful basis/consent where applicable, minimisation, retention, deletion, export, and access rules.
3. Threat-model abuse cases such as account takeover, privilege escalation, data leakage, injection, insecure object access, supply-chain compromise, denial of service, and insider misuse.
4. Apply secure defaults, least privilege, strong authentication, server-side authorization, secure session management, encryption, and key rotation.
5. Validate all untrusted inputs and outputs. Protect against injection, CSRF, SSRF, path traversal, unsafe deserialisation, and related risks relevant to the stack.
6. Protect secrets through managed secret storage. Prevent exposure in source control, logs, telemetry, crash reports, prompts, and client binaries.
7. Review dependencies, licences, build provenance, software bill of materials where appropriate, and vulnerability remediation processes.
8. Secure APIs, admin functions, webhooks, file uploads, exports, backup, and integrations.
9. Implement audit logging for security-relevant events while minimising personal data in logs.
10. Define incident response, breach assessment, recovery, notification ownership, and evidence preservation.
11. Check applicable laws, standards, contracts, sector requirements, and platform policies with qualified specialists. Do not infer compliance from a checklist.
12. Run security testing before release and continuously for production systems.
13. Reassess after new vendors, AI models, permissions, features, data categories, or deployment changes.

## Outputs
Data inventory, threat model, privacy assessment, security requirements, control plan, vendor review, incident response plan, and security test evidence.

## Acceptance checks
- Sensitive data and trust boundaries are documented.
- Critical threats have mitigations and owners.
- Authorization is enforced on the server for each protected resource/action.
- Secrets and personal data are not leaked in logs or builds.
- Dependencies and vendors are reviewed.
- Backup, incident, and vulnerability processes exist.
- Relevant specialist review is documented before release.

## Common failures
Relying only on client validation; broad admin privileges; logging tokens; collecting excess data; treating TLS as complete security; assuming a product is compliant because it uses a cloud provider.

## Human gate
Security and privacy owners approve risk treatment. Legal/compliance specialists confirm obligations for regulated or jurisdiction-specific processing.
