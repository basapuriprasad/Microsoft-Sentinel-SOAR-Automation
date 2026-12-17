# Validation and response checks

Execution record: not run. The table documents expected behavior, not observed results. Validate the ARM template and actual table schemas in the target environment.

| Case | Scenario | Expected |
|---|---|---|
| 01 | Default empty allowlist | HTTP 400, no Graph request |
| 02 | Unauthorized recipient | Rejected before hunting |
| 03 | Missing/blank message ID | Rejection or request validation failure, no Graph request |
| 04 | Approved recipient and known test message | Email records limited to the specified message and recipient |
| 05 | Test message with attachment | Matching attachment metadata and verdict only |
| 06 | Authorized benign Safe Links simulation | Matching click evidence if telemetry exists |
| 07 | No matching records | Empty arrays for successful queries; no safe verdict inferred |
| 08 | Graph permission missing or one source fails | Failed provider status and null rows; other sources may complete |
| 09 | Input contains quotation marks or KQL operators | Treated as literal Base64-decoded value, not executable query text |
| 10 | Threat Explorer proposal rejected | No approved remediation; no worker mailbox writes |
| 11 | Authorized remediation approved | Defender operator checks Action center and latest state |
| 12 | Already-remediated or non-actionable email | Analyst documents actual state and avoids duplicate actions |
| 13 | Multiple recipients or ambiguous identity | Parent selects verified recipient or skips; no broad purge |

Use synthetic records or a benign authorized phishing simulation. Never send real malware, publish message evidence or deliberately exhaust API quotas. Record test date, version, expected and actual result, run ID and reviewer. Capture sanitized screenshots without mail addresses, incident IDs, keys or callback URLs.

Recovery: if an authorized remediation removes a legitimate message, escalate to the mailbox/security owner, use approved Defender recovery procedures where supported, verify state and record the incident decision. The investigation worker does not perform recovery or mailbox modifications.
