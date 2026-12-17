# Deployment and Sentinel integration

## Permissions

| Component | Required access |
|---|---|
| Azure deployer | Resource permissions to deploy the Consumption Logic App |
| Worker managed identity | Microsoft Graph application permission ThreatHunting.Read.All |
| Sentinel parent | Authorized Sentinel API connection; Sentinel Responder if adding incident comments |
| Automation rule service | Sentinel Automation Contributor on parent playbook resource group when automation-rule execution is required |
| Defender analyst | Appropriate email metadata and investigation access |
| Remediation operator / approver | Defender email and collaboration advanced actions or applicable Search and Purge permissions; response approval rights according to the tenant RBAC model |

ThreatHunting.Read.All can expose broad tenant security data. The recipient allowlist restricts this workflow's request handling, not the Graph identity's underlying authorization. Grant application roles only through an authorized administrator in an isolated or appropriately governed environment.

## Deploy the worker

1. Deploy azuredeploy.json to an authorized resource group using Azure custom template deployment. It creates a disabled Logic App with a system-assigned managed identity.
2. Assign ThreatHunting.Read.All to the worker service principal through an authorized Entra administrator. Azure RBAC alone does not grant Graph application roles.
3. Configure approved test recipients as lowercase strings in allowedRecipients. Start with an empty list to confirm default-deny behavior.
4. Review the designer, enable the workflow and obtain the request callback URL. Protect it as a secret. Configure stronger authenticated invocation and access restrictions before production use; the template does not implement a caller authentication perimeter.
5. POST a JSON request from an authorized caller. Review provider status and results rather than interpreting HTTP 200 as complete evidence.
6. Limit run frequency and monitor API quota. The sample disables HTTP retries; production deployments should implement controlled retries, throttling and durable incident correlation.

Example request using fictional identifiers:

```json
{
  "networkMessageId": "00000000-0000-0000-0000-000000000003",
  "recipientEmailAddress": "test-user@example.invalid",
  "incidentReference": "PHISH-LAB-003"
}
```

With an empty allowlist, the request returns 400 without hunting calls. Use only authorized recipients and actual lab message IDs for live lookup. The callback URL, response and run history must be protected. A request may time out if Graph or the workflow is slow; the caller must not interpret this as a clean message.

## Sentinel parent playbook

The native incident-triggered parent is a separate manual configuration:

1. Create an incident-triggered Microsoft Sentinel Logic App with an authorized Sentinel connection.
2. Extract the mail message and mailbox entities. Confirm a single NetworkMessageId and the corresponding recipient. Do not substitute the InternetMessageId or assume that every incident exposes usable mail entities.
3. Deduplicate by incident, message ID and recipient; bound per-incident lookups. Skip ambiguous or out-of-scope requests.
4. Call the investigation worker using a protected HTTP action. Secure request/response history. Add only a minimal summary to the Sentinel incident, including query availability, evidence counts and analyst review instructions.
5. Start with manual incident execution. Configure automation rules only for appropriate phishing incidents after validating the workflow and its access scope.

## Analyst-controlled remediation

1. Open the exact message in Defender Threat Explorer, checking both NetworkMessageId and recipient. Review sender authentication, threat classification, current delivery location, attachment metadata and click evidence.
2. Check whether ZAP or another automated investigation has already taken action. If the user clicked a malicious link, investigate identity and endpoint activity separately.
3. If confirmed malicious and actionable, use Take action → Propose remediation where available. Select only the verified message/recipient rows and the authorized remediation type, with a reason and incident reference.
4. An authorized reviewer checks the proposal and approves or rejects through the Defender approval experience. Follow the tenant's independent approval policy; do not use direct approval to bypass it.
5. Inspect the Action center history and latest message state. Record success, partial failure or non-actionable items in Sentinel. Do not mark a message removed merely because an action was submitted.
6. If a message was incorrectly removed, follow the organization's authorized recovery procedure and verify mailbox state.

No hard delete, mailbox write permission, URL blocking or automatic incident closure is included. The Defender approval workflow must be configured and operated according to tenant capabilities and RBAC.

References:
- https://learn.microsoft.com/en-us/graph/api/security-security-runhuntingquery?view=graph-rest-1.0
- https://learn.microsoft.com/en-us/azure/logic-apps/authenticate-with-managed-identity
- https://learn.microsoft.com/en-us/azure/sentinel/automation/authenticate-playbooks-to-sentinel
- https://learn.microsoft.com/en-us/defender-office-365/remediate-malicious-email-delivered-office-365
- https://learn.microsoft.com/en-us/defender-office-365/defender-office-365-unified-rbac-permissions
