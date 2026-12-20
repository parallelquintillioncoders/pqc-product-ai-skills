# Example: Research Readiness Gate decisions

These fictional examples demonstrate how to use the gate. They are not research evidence or universal thresholds.

## Example A — PASS: existing operational workflow improvement

**Decision:** improve an existing invoice approval flow for current customers.

**Evidence:** recent support tickets and product events show repeated approval failures; prior moderated sessions describe the same handoff problem; operations staff confirm the current manual workaround. Sources are dated and linked in the evidence register. The customer sample is not claimed to represent all industries.

**Limitations:** small number of customer accounts; no evidence yet for new-market demand.

**Gate:** PASS for a narrowly scoped workflow improvement for the existing customer segment. The gate explicitly excludes expansion into new sectors.

**PRD traceability:** core workflow requirements link to the ticket, event, and session evidence IDs. A proposed AI auto-approval feature remains a HYPOTHESIS and is not included in the approved scope.

## Example B — CONDITIONAL PASS: new marketplace concept

**Decision:** decide whether to build a marketplace for a new supplier category.

**Evidence:** desk research identifies possible supply and competitor options, but interviews have mostly been with suppliers and not buyers. Pricing and willingness to switch remain assumptions.

**Gate:** CONDITIONAL PASS for buyer recruitment, prototype testing, and manual concierge validation only.

**Not permitted:** baselining a production marketplace PRD, committing to payment integrations, or treating supplier interest as proof of buyer demand.

**Exit condition:** collect decision-relevant buyer evidence, document acquisition constraints, and review the gate again.

## Example C — WAIVER: urgent security remediation

**Decision:** replace a vulnerable library in an existing product after a verified security advisory.

**Evidence:** authoritative security advisory, dependency inventory, affected-version evidence, and engineering impact assessment.

**Gate:** scoped WAIVER for the security remediation only, approved by product and security owners.

**Important limitation:** the waiver does not validate a new user feature or create evidence of market demand. The PRD/change record must say so and include regression, compatibility, rollout, and rollback tests.
