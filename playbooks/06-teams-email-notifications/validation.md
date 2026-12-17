# Validation

Execution record: not run. The cases below describe expected behavior.

| Case | Expected outcome |
|---|---|
| High severity, dry run | Teams and email planned; no connector sends |
| Medium severity, dry run | Teams planned; email not required |
| Low or Informational | Parent filters or worker rejects |
| Invalid incident number | HTTP 400; no sends |
| Missing destination configuration | HTTP 400; no sends |
| High, both connectors succeed | HTTP 200; both statuses recorded |
| High, Teams fails | HTTP 207 if email succeeds |
| High, Outlook fails | HTTP 207 if Teams succeeds |
| High, both fail | HTTP 502 |
| Medium, Teams succeeds | HTTP 200; email not required |
| Medium, Teams fails | HTTP 502 |
| Duplicate incident | Parent ledger prevents duplicate delivery |
| Timeout after sending | Reconcile channel outcome before retry |
| Unauthorized destination injection | Cannot override configured recipients |
| Privacy review | No raw incident evidence or personal entity data in messages |

Use dedicated internal test destinations and fictional incident numbers. Capture version, expected and actual response, UTC timestamp and sanitized delivery evidence. Review run history separately from recipient-visible delivery. No notification was sent during repository creation.
