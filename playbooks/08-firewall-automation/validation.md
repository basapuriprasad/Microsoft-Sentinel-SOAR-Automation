# Validation

Execution record: not run. The table describes expected outcomes; record actual results in an authorized environment.

| Case | Expected behavior |
|---|---|
| Empty allowlist | No approval or ARM request |
| Invalid IPv4, prefix, range or noncanonical octet | Rejected before approval |
| Protected or unapproved IP | No approval or ARM request |
| Reject, expired approval or wrong reviewer | No ARM call |
| Approved dry run | Simulation, no ARM call |
| Incorrect group, association, tag or unhealthy provisioning | No write |
| Exact IP or /32 already present | No write |
| Changed ETag before write | Abort, re-review |
| Authorized new address | Append one /32, preserve previous entries and tags |
| API error, timeout or mismatched readback | Inspect resource and activity before retry |
| Group update succeeds but no expected deny event | Enforcement unconfirmed; review route and policy |
| Approved rollback | Remove only incident-owned entry, preserve unrelated entries |

Test with mocked responses, isolated infrastructure and controlled destinations only. Record UTC time, workflow version, expected and observed output, reviewer and sanitized change evidence. Do not claim enforcement without observed traffic evidence.
