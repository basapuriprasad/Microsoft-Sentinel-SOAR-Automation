# Validation

Execution record: not run. Expected outcomes are listed for controlled deployment and runtime verification.

| Scenario | Expected result |
|---|---|
| Empty allowlists | HTTP 400, no API requests |
| Unauthorized user or device | Rejected before any API call |
| Invalid incident number or identifier | Rejection or request validation failure |
| Authorized dry run | Four planned sources, no API calls |
| Known Entra user | Selected profile fields only; matching object ID |
| Known sign-in activity | 24-hour record summary; distinct IP count approximate |
| Known MDE device | Latest observed device row within seven days |
| Known user/device process activity | Match exact device and created/initiating account IDs |
| No matching events | Valid zero counts or empty results, not a clean verdict |
| Missing table or API permission | Source unavailable, other sources may complete |
| Azure Monitor partial error | Source unavailable or incomplete; not treated as full success |
| One source unavailable | HTTP 207 when another source is available |
| All sources unavailable | HTTP 502 |
| KQL special characters in request | Encoded as data or rejected; no raw query injection |
| Duplicate incident | Parent ledger deduplicates; worker alone does not |
| Incident comment privacy | Only sanitized summary; no raw identifiers or sensitive evidence |

Run KQL sections independently in their designated engines. Use approved test entities and compare aggregate counts with portal queries over equivalent time windows. Record run ID, UTC time, template version, expected versus actual, and sanitized evidence. Check partial failures, throttling, timeouts and the caller authentication configuration. No tenant data was accessed during repository creation.
