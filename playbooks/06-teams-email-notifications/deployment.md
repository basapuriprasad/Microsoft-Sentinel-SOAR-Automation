# Deployment and configuration

## Prerequisites

Sentinel workspace, approved internal SOC channel, authorized escalation mailbox, Consumption Logic App and existing Teams and Office 365 Outlook API connections in the deployment resource group.

| Principal | Access |
|---|---|
| Azure deployer | Resource deployment permissions |
| Teams connection identity | Membership and permission to post in the approved channel |
| Outlook connection identity | Permission to send from the authorized mailbox |
| Sentinel parent | Sentinel connection; Reader for read-only context, Responder if adding incident comments |
| Sentinel automation service | Sentinel Automation Contributor on the parent playbook resource group where required |

Connector actions use the authorized connector accounts, not a managed identity granted access to Teams or mail. Review connector ownership, Conditional Access, channel membership and approved sender policy. Use a standard internal channel and verify tenant connector support; private/shared channels may differ.

## Worker deployment

1. Create and authorize the Teams and Office 365 Outlook API connections.
2. Deploy azuredeploy.json through Azure custom template deployment. Provide both connection names, fixed team ID, channel ID, escalation address and a non-sensitive workspace label.
3. Review the disabled workflow in the designer; confirm the Teams Post message in a chat or channel action is configured as User to Channel and Outlook Send an email (V2) resolves to the correct connection. Regenerate the connector action in designer if its runtime schema differs.
4. Keep dryRun true for initial invocation. Enable the workflow only in an authorized environment and protect the HTTP callback URL. The template does not provision authenticated caller restrictions beyond the standard request trigger.
5. Confirm routing with dry-run responses. For an authorized live test, set dryRun false and verify that messages appear only in the approved test channel and mailbox.
6. Monitor connector health, run failures and throttling. Do not replay an entire High request after partial success without reconciling which channel already received the notice.

## Request contract

```json
{"incidentNumber":106,"severity":"High"}
```

Only positive incident numbers and High/Medium severities are accepted. Notification recipients and message content structure are configured in the worker, not supplied by the caller. The example uses a fictional incident.

## Native Sentinel parent

1. Create a separate Logic App using the Microsoft Sentinel incident trigger and authorize the connection.
2. Configure an incident-created automation rule restricted to High and Medium severity, after manually validating the playbook.
3. Extract incident number and severity from the trigger's actual schema. Scope the parent to one configured workspace.
4. Maintain a durable notification ledger keyed by workspace, incident ID and severity, with per-channel status. Prevent duplicates on replay and incident updates; decide whether severity escalation warrants another notice.
5. Invoke the worker through a protected callback with only incidentNumber and severity. Record the returned per-channel state. If the request times out, inspect worker run history before retrying.
6. Use a separate monitored fallback for notification failures and alert on unhealthy connectors. Do not close or modify incidents merely because a notification succeeded.

The worker does not provide durable deduplication, an acknowledgement system or the native parent template. Configure those separately for production.

## References

- https://learn.microsoft.com/en-us/connectors/teams/
- https://learn.microsoft.com/en-us/connectors/office365/
- https://learn.microsoft.com/en-us/azure/sentinel/automation/authenticate-playbooks-to-sentinel
- https://learn.microsoft.com/en-us/azure/sentinel/automation/run-playbooks
