# Deployment and permissions

## Prerequisites

Authorized test tenant, disposable onboarded Windows workstation in a dedicated MDE device group, individual approval mailbox, Sentinel workspace and independent recovery channel. Confirm that the workstation can contact Defender after isolation.

| Identity | Access |
|---|---|
| ARM deployer | Azure deployment permissions |
| Worker managed identity | Defender for Endpoint application roles Machine.Isolate and Machine.ReadWrite.All (device and action-status lookup) |
| Outlook connection | Authorized organizational mailbox |
| Reviewer | Authorized endpoint response reviewer |
| Sentinel parent | Authorized Sentinel connection; Sentinel Responder for incident comments |
| Sentinel automation service | Sentinel Automation Contributor on parent playbook resource group when using automation rules |

Assign MDE application roles to the managed identity service principal through an authorized Entra administrator. Azure RBAC is separate. Application permissions may be broad; the workflow allowlist and group check are not a substitute for identity access controls.

## Configuration

1. Create an authorized Office 365 Outlook API connection in the resource group. Inspect Send approval email in designer, including its actual response fields.
2. Deploy azuredeploy.json with the connection name, reviewer object ID, individual email and tenant ID. Leave dryRun true and the workflow disabled initially.
3. Populate allowedDeviceIds and protectedDeviceIds with lowercase 40-character MDE machine IDs, not Entra device GUIDs or computer names. Configure approvedDeviceGroupId with the actual dedicated test group ID.
4. Review and enable for an authorized dry run. Protect the HTTP trigger callback URL; configure stronger caller authentication and access restrictions before any production adaptation. The template does not provision an authentication perimeter.
5. Confirm the approval returns SelectedOption, UserId, UserTenantId and UserEmailAddress. Some clients omit identity metadata; the workflow refuses such approvals. Use a vetted authenticated approval mechanism if these fields cannot be reliably obtained. The 15-minute gate prevents late execution but does not cancel the waiting email action.
6. Only for an authorized isolated live test, assign the documented MDE roles and disable dryRun. The token audience defaults to https://api.securitycenter.microsoft.com; the newer resource https://api.security.microsoft.com is configurable. Verify audience and app role assignment if 403 occurs.
7. Approve the specific workstation after confirming current criticality, connectivity and recovery access. Inspect the action ID and result in Defender.
8. Disable the worker and remove temporary app-role grants after testing.

## Request contract

```json
{"deviceId":"0000000000000000000000000000000000000004","incidentReference":"LAB-IR-004"}
```

The identifier is fictional. The worker accepts no caller-provided approval or isolation type. HTTP 202 acknowledges a request, not containment.

## Sentinel integration

1. Create a separate native Sentinel incident-triggered Logic App and authorize its connection.
2. Resolve one exact MDE machine ID from incident entities and Defender alert evidence. Validate against the device inventory; skip ambiguous targets.
3. Deduplicate by incident and device ID before calling the worker. Start with analyst-triggered execution; do not configure unconditional isolation on incident creation.
4. Invoke the worker over a protected callback and inspect Action_Reference and Record_Status. The worker serializes runs but does not implement durable replay prevention or a correlated callback. Configure these separately for production.
5. Review Defender Action center and record reviewer, action ID, device and verified outcome in Sentinel. Keep the incident open for pending or failed actions.
6. Configure automation rules only after appropriate authorization and access review.

References:
- https://learn.microsoft.com/en-us/defender-endpoint/api/isolate-machine
- https://learn.microsoft.com/en-us/defender-endpoint/api/get-machine-by-id
- https://learn.microsoft.com/en-us/defender-endpoint/api/get-machineaction-object
- https://learn.microsoft.com/en-us/defender-endpoint/api/exposed-apis-create-app-webapp
- https://learn.microsoft.com/en-us/connectors/office365/
- https://learn.microsoft.com/en-us/azure/sentinel/automation/run-playbooks
