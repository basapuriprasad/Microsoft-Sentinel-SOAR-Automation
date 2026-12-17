# 06 — Teams and Email Notifications

[← Portfolio](../../README.md) · [ARM template](azuredeploy.json) · [Deployment](deployment.md) · [Validation](validation.md)

## Objective

Notify the SOC when Microsoft Sentinel generates a high- or medium-severity incident. Azure Logic Apps routes a minimal incident summary to a designated Microsoft Teams channel and, for high severity, an escalation mailbox.

**Platform:** Microsoft Sentinel, Azure Logic Apps (Consumption), Microsoft Teams, Office 365 Outlook.

## Architecture

```mermaid
flowchart TD
 A[Sentinel incident created] --> B[Parent: validate incident and deduplicate]
 B --> C[Notification worker]
 C --> D{High or Medium?}
 D -- Other --> X[Reject or filter in parent]
 D -- Accepted --> E[Build minimal notification]
 E --> F{Dry run?}
 F -- Yes --> G[Return planned routing]
 F -- No --> H[Post to SOC Teams channel]
 F -- No --> I{High severity?}
 I -- Yes --> J[Send escalation email]
 I -- No --> K[Email not required]
 H --> L[Consolidate connector status]
 J --> L
 K --> L
 L --> M[Parent records result and escalates failures]
```

The ARM template deploys the HTTP-triggered notification worker. The native Sentinel incident parent is configured separately.

## Notification routing

| Severity | Teams | Email |
|---|---|---|
| High | SOC channel | Escalation mailbox |
| Medium | SOC channel | Not required |
| Low / Informational | Filter in parent | No notification |

The message contains a configured workspace label, incident number, severity and notification timestamp. It deliberately excludes alert evidence, credentials, user identifiers, device details, email bodies and attacker-controlled incident titles. Analysts open the incident in the authorized portal for investigation.

## Connector integration

- Microsoft Teams: Post message in a chat or channel, using the configured connector user and fixed team/channel IDs.
- Office 365 Outlook: Send an email (V2), using a fixed escalation address.
- Both operations run independently for High severity. The worker returns per-connector status instead of treating partial success as complete.
- The workflow starts disabled, with dry-run mode enabled. Dry run returns planned routing and does not send messages.
- Connector inputs and outputs are protected in run history. Use approved internal destinations and protect the callback URL.
- Automatic connector retries are disabled to reduce duplicate notifications when the outcome is uncertain. The parent must reconcile failures and implement durable deduplication.

## Response contract

| HTTP response | Meaning |
|---|---|
| 200 | Required connector actions succeeded, or dry-run plan returned |
| 207 | One required channel succeeded and another did not |
| 502 | No required notification action succeeded |
| 400 | Invalid or out-of-scope request |

Connector success is not proof of mailbox delivery, channel visibility or analyst acknowledgement. For operational paging, use monitored escalation and acknowledgement processes.

## References

- [Microsoft Teams connector](https://learn.microsoft.com/en-us/connectors/teams/)
- [Office 365 Outlook connector](https://learn.microsoft.com/en-us/connectors/office365/)
- [Sentinel playbook triggers and actions](https://learn.microsoft.com/en-us/azure/sentinel/automation/playbook-triggers-actions)
