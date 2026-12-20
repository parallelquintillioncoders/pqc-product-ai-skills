---
name: 12-devops-release-and-operations
description: Plan CI/CD, infrastructure, deployment, monitoring, incident response, backup, rollback, and operations. Use when shipping, operating, or recovering a software product.
---

# Skill 12 — DevOps, release, deployment, and operations

## Purpose
Make builds, deployments, infrastructure changes, monitoring, and recovery repeatable and safe.

## Trigger
Use when preparing environments, CI/CD, a release, migration, infrastructure change, or production operations.

## Inputs
Architecture, deployment target, environment configuration, release scope, data migrations, availability needs, support ownership, and rollback constraints.

## Workflow
1. Define environments and their purpose; keep development, testing, staging, and production separated.
2. Automate builds and tests with CI. Use pinned dependencies and controlled build inputs.
3. Store secrets in an approved secret manager and inject them at runtime; do not bake them into images or client bundles.
4. Define infrastructure as code where appropriate and review changes like application code.
5. Apply least privilege to deployment identities, runners, cloud roles, and production access.
6. Use immutable/versioned artifacts and record source commit, build provenance, configuration version, and release notes.
7. Plan database migrations, compatibility windows, backups, restore tests, and forward-fix/rollback strategy.
8. Use staged rollout, canary, feature flags, or blue/green deployment where the risk justifies them.
9. Define health checks, logs, metrics, traces, alert thresholds, dashboards, and on-call ownership.
10. Establish SLOs or service targets appropriate to the product. Monitor user-visible outcomes, not only server uptime.
11. Prepare operational runbooks for common failures, degraded dependencies, capacity issues, and data recovery.
12. Verify rollback and recovery paths before high-risk releases.
13. Run post-deploy smoke tests on critical user journeys and verify migrations and integrations.
14. Monitor error rate, latency, resource use, queue depth, payment/data reconciliation where relevant, and support signals.
15. Conduct incident reviews focused on system learning, corrective actions, and prevention.

## Outputs
CI/CD pipeline, environment map, infrastructure plan, release notes, migration/rollback plan, observability dashboard, runbooks, and incident ownership.

## Acceptance checks
- Build and deployment are repeatable.
- Production secrets are managed securely.
- Artefacts are versioned and traceable to source.
- Backup and restore have been tested.
- Monitoring and alerts have owners and actionable thresholds.
- Rollback or forward-recovery strategy is rehearsed.
- Critical production workflows pass smoke tests.

## Common failures
Manual undocumented releases; mutable production artefacts; untested backups; alert noise; no on-call owner; risky migrations with no recovery plan.

## Human gate
Operations owner and release approver authorise production deployment. Destructive or irreversible changes require explicit approval.
