# 03 — Phishing Incident Response

[← Portfolio](../../README.md) · [ARM deployment](azuredeploy.json) · [Integration and permissions](deployment.md) · [Investigation queries](hunting.kql) · [Validation guide](validation.md)

## Objective

Automate evidence collection for a reported or detected phishing message using Microsoft Sentinel, Azure Logic Apps and Microsoft Defender for Office 365. The workflow retrieves message delivery, attachment verdicts and Safe Links interaction data before an analyst decides whether remediation is appropriate.

**Platform:** Azure Logic Apps (Consumption), Microsoft Graph, Defender XDR and Defender for Office 365 Plan 2 for Threat Explorer remediation.

## Architecture

```mermaid
flowchart TD
    A[Sentinel phishing incident] --> B[Parent: resolve message ID and recipient]
    B --> C[HTTP investigation worker]
    C --> D{Recipient in authorized scope?}
    D -- No --> E[Reject request]
    D -- Yes --> F[EmailEvents]
    D -- Yes --> G[EmailAttachmentInfo]
    D -- Yes --> H[UrlClickEvents]
    F --> I[Collect evidence and provider status]
    G --> I
    H --> I
    I --> J[Analyst reviews Threat Explorer and latest delivery]
    J --> K{Confirmed malicious and approved?}
    K -- No --> L[Document investigation]
    K -- Yes --> M[Defender native proposed remediation and approval]
    M --> N[Check Action center and delivery state]
    N --> O[Update Sentinel incident]
```

The ARM deployment contains the read-only investigation worker. The Sentinel incident-triggered parent and the remediation approval are configured separately; the worker cannot move or delete email.

## Evidence collected

| Source | Investigation |
|---|---|
| EmailEvents | Sender, threat classification, original and latest delivery action/location |
| EmailAttachmentInfo | File names, SHA256 and attachment threat classification |
| UrlClickEvents | Safe Links click action, threat type and click-through indicator |

The worker searches seven days of data for one NetworkMessageId and one recipient. Result limits are 10 email records and 20 each for attachment and click records. It does not retrieve message bodies or download attachments, and it omits raw URLs from the returned click evidence. Click matching uses AccountUpn; aliases, forwarding and delegated access can prevent a match. A zero-row result does not prove that a message is safe.

## Workflow controls

- Restrict the worker to explicitly authorized recipient addresses. The default allowlist is empty; use lowercase addresses.
- Use a fixed hunting query per table. Input values are Base64-encoded into KQL string literals and decoded inside the query rather than concatenated as raw KQL.
- Authenticate to Graph using a system-assigned managed identity. No stored client secret or mail-delete permission is required.
- Keep API action inputs and outputs protected in run history. Treat evidence and the HTTP callback URL as confidential.
- Execute independent hunting requests in parallel; return provider statuses and available evidence. Null results indicate an unavailable source, not an absence of threats.
- Do not remediate based solely on a verdict. Confirm scope, current delivery state and business impact in Defender.

## Remediation decision

The analyst reviews the specific message and recipient in Threat Explorer. If remediation is warranted, use Defender's native proposal and approval process where available, with a separately authorized reviewer. Prefer a recoverable action such as soft delete when consistent with incident policy. Review the Action center for the actual outcome and update Sentinel. This project intentionally does not automate mailbox writes.

## Related detections

- [DE-009 — Delivered phishing](https://github.com/basapuriprasad/Microsoft-Sentinel-Detection-Engineering/blob/main/detections/email/DE-009-delivered-phishing.kql)
- [DE-053 — Threat-classified Safe Links click-through](https://github.com/basapuriprasad/Microsoft-Sentinel-Detection-Engineering/blob/main/detections/email/DE-053-malicious-url-clickthrough.kql)
- [DE-068 — Click-through followed by high-risk sign-in](https://github.com/basapuriprasad/Microsoft-Sentinel-Detection-Engineering/blob/main/detections/correlation/DE-068-phish-click-then-risky-signin.kql)

## References

- [Microsoft Graph advanced hunting API](https://learn.microsoft.com/en-us/graph/api/security-security-runhuntingquery?view=graph-rest-1.0)
- [Threat Explorer and remediation](https://learn.microsoft.com/en-us/defender-office-365/threat-explorer-threat-hunting)
- [Email remediation actions](https://learn.microsoft.com/en-us/defender-office-365/remediate-malicious-email-delivered-office-365)
- [Defender for Office 365 unified RBAC](https://learn.microsoft.com/en-us/defender-office-365/defender-office-365-unified-rbac-permissions)
