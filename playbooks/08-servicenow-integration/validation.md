# Validation

Execution record: not run. Expected results below are intended for controlled testing.

| Scenario | Expected result |
|---|---|
| High dry run | Impact 1, urgency 1; no ServiceNow requests |
| Medium dry run | Impact 2, urgency 2; no API requests |
| Low dry run | Impact 3, urgency 3; no API requests |
| Informational or invalid severity | Rejected before API |
| Invalid GUID or encoded-query characters | Rejected before API |
| Live mode without uniqueness gate | HTTP 400, no API requests |
| Lookup returns no records | One create attempt followed by lookup |
| Lookup returns one matching record | Existing ticket returned; no POST |
| Lookup returns multiple or mismatched records | HTTP 409; manual reconciliation |
| Initial lookup fails | HTTP 502; no create attempted |
| Concurrent requests | Server-side unique constraint allows at most one record per key |
| POST response lost after successful create | Reconciliation finds confirmed ticket |
| POST fails and no record exists | HTTP 502; operator investigates |
| Reconciliation unavailable | HTTP 502; outcome unconfirmed |
| Same incident number in another workspace | Different key for different workspace GUID |
| Assignment group or priority mismatch | Review actual record and instance rules |
| Privacy and ACL review | No raw incident evidence; scoped read/create only |

Confirm the custom field and ACL behavior before running live tests. Test duplicate writes directly in the approved ServiceNow test instance, including concurrent creation, and confirm actual calculated priorities. Record expected versus observed outcomes, run ID, timestamp, sanitized ticket references and template version. Never publish credentials, callback URLs or actual incident information.
