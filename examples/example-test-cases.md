# Example Test Cases — Fictional Task Management App

These cases illustrate format only. Adapt priorities and expected behaviour to the actual product requirements.

| ID | Stage | Requirement | Steps | Expected result | Severity |
|---|---|---|---|---|---|
| DISC-001 | Discovery | Users experience the target problem | Interview users about a recent task and current workaround | Evidence shows the problem occurs in a defined context; sample limitations are recorded | Major |
| PRD-001 | PRD | Core workflow is defined | Ask an independent reviewer to execute the workflow from the PRD alone | Steps, roles, inputs, and completion state are unambiguous | Major |
| UX-001 | Prototype | User can create a task | Give a participant a realistic task without coaching | Participant can create and confirm a task or the usability issue is recorded | Major |
| AUTH-001 | QA | User cannot access another user's task | Authenticate as user A and attempt to read/update user B's task using altered identifiers | Server denies access and does not reveal protected data | Blocker |
| FORM-001 | QA | Required fields validate | Submit the form empty, with invalid values, and with valid values | Clear field-level errors; no invalid record is created; valid input succeeds | Major |
| API-001 | Integration | Duplicate request is safe where idempotency is promised | Repeat the same request with the same idempotency key | No duplicate side effect occurs | Major |
| OFFLINE-001 | QA | Offline behaviour is clear | Disable network during an in-progress action | User sees a clear state; data is preserved or safe retry is offered as specified | Major |
| A11Y-001 | Accessibility | Core workflow supports keyboard and screen reader | Complete the workflow using keyboard and screen reader | Controls are named, focus is visible/logical, errors are announced, and task completes | Major |
| SEC-001 | Security | Secrets are not exposed | Inspect build artefacts, client bundle, logs, and repository for test credentials/secrets | No production secrets or sensitive tokens are present | Blocker |
| MIG-001 | Release | Migration preserves records | Run migration on a representative test copy and reconcile record counts/critical fields | Data integrity checks pass and recovery path is documented | Blocker |
| REL-001 | Release | Rollback/recovery is viable | Exercise the documented recovery procedure in staging | Service and data return to the defined acceptable state | Critical |
| SMOKE-001 | Production | Core workflow works after deploy | Run an approved safe smoke test using a test account | User can sign in, perform the core task, and receive confirmation | Blocker |

## Test result record
Record the tested build, environment, actual result, evidence link, status, defect ID, owner, and retest result. A test cannot pass without evidence.
