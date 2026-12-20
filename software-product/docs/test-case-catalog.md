# Software Product Test-Case Catalog

Use this catalog as a starting point. Adapt each test to actual requirements, platforms, data, business rules, and risk. A test passes only when evidence from the current build/version is recorded.

## Discovery and planning
| ID | Check | Expected evidence |
|---|---|---|
| DISC-001 | Problem is validated | Research notes identify user, context, frequency, severity, and current workaround |
| DISC-002 | Assumptions are visible | Assumption register includes validation method and confidence |
| DISC-003 | Success/stop criteria exist | Experiment plan states measurable thresholds before testing |
| DISC-004 | Research readiness is reviewed | Research Readiness Gate records outcome, evidence, limitations, conditions, and decision owner |
| PROD-001 | Outcome is measurable | Product brief links user outcomes to business and guardrail metrics |

## Research Readiness Gate and PRD traceability
| ID | Check | Expected evidence |
|---|---|---|
| GATE-001 | Research Readiness Gate exists | Gate record contains question, scope, sources, limitations, counter-evidence, outcome, owner, and approvals |
| GATE-002 | PRD baseline respects gate outcome | PRD baseline is blocked for CONDITIONAL PASS or HOLD/STOP; WAIVER is scoped and approved |
| GATE-003 | Waiver is not misrepresented | Mandatory trigger and authoritative evidence are recorded; PRD states user demand is not validated by waiver |
| GATE-004 | Gate scope matches PRD scope | Any material scope expansion, new user group, or changed assumption reopens discovery and requires gate review |
| PRD-004 | Requirements have evidence basis | Each material requirement links to evidence ID, mandate, verified constraint, or labelled hypothesis |
| PRD-005 | Unvalidated assumptions have owners | Hypotheses have risk, owner, validation activity, and target review point |

## Requirements and UX
| ID | Check | Expected evidence |
|---|---|---|
| PRD-001 | Requirements are testable | Each critical requirement has ID, rationale, priority, and acceptance criteria |
| PRD-002 | Scope is controlled | Non-goals, dependencies, and release boundary are documented |
| PRD-003 | Failure states are defined | Empty, loading, validation, permission, timeout, offline, retry, and recovery flows are covered |
| UX-001 | Primary workflow is usable | Representative users can complete core tasks or findings are recorded |
| UX-002 | Accessibility is reviewed | Keyboard, focus, labels, contrast, text scaling, and assistive technology are checked |
| UX-003 | Role access is clear | UI and APIs reflect the same role/permission model |

## Architecture and data
| ID | Check | Expected evidence |
|---|---|---|
| ARCH-001 | Architecture meets drivers | Decisions link to measurable requirements and trade-offs |
| ARCH-002 | Failure modes are designed | Timeout, retry, degraded dependency, backup, and recovery decisions exist |
| DATA-001 | Data lifecycle is clear | Data inventory records owner, sensitivity, purpose, retention, export, and deletion |
| API-001 | API access is protected | Server enforces authentication, object-level authorization, validation, and rate limits |
| MIG-001 | Migration is safe | Representative migration, reconciliation, backup, and recovery evidence exists |

## Implementation and integration
| ID | Check | Expected evidence |
|---|---|---|
| ENG-001 | Code is reviewed | Pull request approval and CI results are recorded |
| ENG-002 | Secrets are not exposed | Repository, artefacts, logs, and client bundle have no production secrets |
| ENG-003 | Dependencies are reviewed | Versions, licences, vulnerability status, and owner are recorded |
| INT-001 | Integration handles failure | Timeout, duplicate, retry, invalid response, quota, and outage cases pass |
| INT-002 | Idempotency works | Duplicate requests do not create duplicate side effects where promised |

## AI feature checks, when applicable
| ID | Check | Expected evidence |
|---|---|---|
| AI-001 | AI use is justified | Product decision compares AI with simpler deterministic alternatives |
| AI-002 | Prompt injection is tested | Untrusted content cannot override policy or extract protected data |
| AI-003 | Tool permissions are constrained | Allowlist, schema validation, limits, and approval gates are tested |
| AI-004 | Model failures are safe | Uncertainty, abstention, fallback, and human escalation are verified |
| AI-005 | Model change is evaluated | Updated model/prompt passes the same representative evaluation suite |

## Security, privacy, and operations
| ID | Check | Expected evidence |
|---|---|---|
| SEC-001 | Authorization is enforced | Attempts to access another user's resources are denied server-side |
| SEC-002 | Input is validated | Injection and malformed input tests are recorded |
| PRIV-001 | Data collection is necessary | Purpose, notice/consent as applicable, access, and retention are documented |
| OPS-001 | Backups can be restored | Restore drill evidence meets defined recovery objective |
| OPS-002 | Rollback/recovery is viable | Staging exercise succeeds and owner is named |
| OPS-003 | Monitoring is actionable | Alerts have thresholds, routes, and an accountable on-call owner |

## Release and post-release
| ID | Check | Expected evidence |
|---|---|---|
| REL-001 | Release blockers are zero | QA report shows no open blocker |
| REL-002 | Smoke tests pass | Critical workflow results from target release are recorded |
| REL-003 | Human approval exists | Product, QA, security/privacy, and operations sign-offs are recorded as applicable |
| POST-001 | Outcomes are monitored | Dashboard includes product outcomes and reliability/security guardrails |
| POST-002 | Production defects become tests | Incident/bug record links to a regression test |

## Test statuses and severity
- Pass: expected result met with evidence.
- Fail: expected result not met.
- Blocked: test cannot run; blocker and owner recorded.
- Not Applicable: rationale and reviewer approval recorded.
- Blocker/Critical: release stop until resolved or formally escalated under policy.
- Major/Minor/Observation: prioritise, assign owner, and record release impact.

The catalog is not a universal compliance checklist. Product-specific tests must be added for the actual domain, users, contracts, integrations, and territories.


## Product catalogue search (when applicable)

Use the dedicated [product search test catalog](product-search-test-catalog.md) and [search QA skill](../skills/14-product-search-and-discovery/SKILL.md). It adds exact SKU/model/barcode, typo and synonym, typed attributes, variants/offers, facets/counts, sort, pagination, inventory/price freshness, autocomplete, tenant isolation, query injection, relevance regression, index rebuild, and latency tests.


## Research quality and evidence controls

| ID | Scenario | Expected result |
|---|---|---|
| RES-001 | Research starts without a decision question | Research plan is blocked until a decision and answerable question are stated. |
| RES-002 | A time-sensitive competitor price is cited | Exact plan, region, currency, billing period, source URL, and access date are recorded. |
| RES-003 | A convenience sample is used for a survey | Report labels the sample as non-probability and does not claim population representativeness. |
| RES-004 | Qualitative study uses a fixed arbitrary participant count | Plan must justify coverage and theme saturation rather than rely on a universal count. |
| RES-005 | Research finds contradictory evidence | Synthesis preserves disagreement and investigates context; it does not average or discard conflicts. |
| RES-006 | AI generates synthetic survey responses or personas | Synthetic material is labelled and excluded from human sample counts and human-evidence claims. |
| RES-007 | AI transcribes or codes participant material | Approved data handling, task disclosure, source verification, and human validation are recorded. |
| RES-008 | Market-size estimate is presented | Formula, geography, time period, unit, assumptions, source dates, range, and reachable-market constraints are documented. |
| RES-009 | A research claim has no traceable source | Claim is marked as unsupported/assumption or removed from the decision conclusion. |
