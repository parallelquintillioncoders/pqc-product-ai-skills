# Security and Privacy Engineering

## Security baseline
- Threat-model assets, actors, entry points, trust boundaries, and abuse cases.
- Apply least privilege, server-side authorization, strong authentication, secure session handling, and secure defaults.
- Validate untrusted input and output at every trust boundary.
- Protect secrets with an approved manager; prevent leaks in source, logs, telemetry, prompts, builds, and client apps.
- Encrypt sensitive data in transit and at rest according to risk and current standards.
- Review dependencies, licences, build provenance, and vulnerabilities.
- Secure file upload, exports, webhooks, admin actions, backups, and integrations.
- Maintain audit logs for relevant events while avoiding unnecessary personal data.
- Define vulnerability intake, patch targets, incident response, recovery, and notification ownership.

## Privacy baseline
- Inventory personal and sensitive data.
- Define purpose, lawful basis/consent where relevant, notice, access, retention, deletion, export, and sharing.
- Minimise collection and avoid collecting data "just in case".
- Restrict access by role and review it regularly.
- Use synthetic or anonymised data outside production.
- Review vendor processing, model-training terms, storage location, access, retention, and deletion.
- Add stronger protections for children and other vulnerable users when applicable.

## Compliance
Requirements depend on product sector, territory, data, user type, and deployment. This guide is not a compliance certification. Maintain a jurisdiction/sector checklist and obtain qualified legal/security/privacy review before release when required.
