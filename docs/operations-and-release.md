# Operations and Release Readiness

Before production, define:
- Environments and access boundaries.
- Build provenance and versioned release artifacts.
- Configuration and secret management.
- Database migration and compatibility plan.
- Backup frequency, retention, and tested restore procedure.
- Rollback or forward-recovery plan.
- Health checks, logs, metrics, traces, dashboards, and actionable alerts.
- On-call and support ownership.
- Incident severity, escalation, communication, and evidence handling.
- Capacity, cost, and dependency monitoring.
- User documentation, known issues, and release notes.
- Post-deploy smoke tests for critical workflows.

A service is not operationally ready merely because the deployment command succeeds.
