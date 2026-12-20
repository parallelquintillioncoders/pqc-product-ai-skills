# Architecture Principles

1. Start from user and business requirements, not a preferred stack.
2. Prefer the simplest architecture that satisfies measured needs.
3. Separate responsibilities and define explicit module/service boundaries.
4. Make trust boundaries, data ownership, and permission checks visible.
5. Design for failure: timeouts, retries, idempotency, partial outages, and recovery.
6. Keep configuration and secrets outside source code.
7. Design observability, audit, backups, and migrations before production.
8. Avoid premature microservices and unnecessary infrastructure.
9. Record architecture decisions with context, alternatives, trade-offs, and consequences.
10. Plan for data portability, vendor exit, and dependency lifecycle.
11. Use backward-compatible evolution where practical.
12. Revisit decisions when evidence or constraints change.

## Architecture decision record
Use the ADR template for choices that materially affect security, scalability, cost, maintainability, portability, or delivery.
