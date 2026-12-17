# Deployment, permissions and Sentinel integration

## Prerequisites

Use a disposable test tenant and dedicated cloud-only nonprivileged test users. Obtain authorization from the tenant owner. Do not assign response permissions in a production tenant for a portfolio demonstration.

| Identity | Required access |
|---|---|
| ARM deployer | Appropriate Azure resource permissions to deploy the Logic App |
| Outlook connection | Authorized organizational mailbox for actionable approval messages |
| Worker managed identity | Microsoft Graph application roles User.Read.All and User.EnableDisableAccount.All for accountEnabled updates; User.RevokeSessions.All for revocation |
| Reviewer | Named individual authorized to approve the specific containment request, separate from the target |
| Sentinel parent | Sentinel Responder if adding incident comments; separate connector permissions |
| Sentinel automation service | Sentinel Automation Contributor on the parent playbook resource group if automation-rule invocation is used |

Azure RBAC is different from Microsoft Graph application roles. Assign Graph app roles to the managed identity's service principal only through an authorized Entra administrator. The sample intentionally does not assign directory administrator roles or grant tenant-wide privileges automatically. Application permissions are powerful and can be tenant-wide; use isolated tenancy, access review and least privilege. Sensitive targets can require additional Entra roles; do not grant such roles for this lab. In dry run, no Graph roles are needed.

## Deployment

1. Create and authorize an Office 365 Outlook API connection in the same resource group and region using a dedicated lab mailbox. In a temporary designer workflow verify the Send approval email action and inspect its code-view path and response casing.
2. Deploy azuredeploy.json as a custom ARM template. Supply the existing connection resource name, actual tenant ID, designated reviewer object ID and email. Keep dryRun true and start with an empty allowedLabUserIds array.
3. Review the workflow in the designer. It is initially Disabled; enable only after reviewing the connection, trigger access, approval options and configuration.
4. Add one authorized lab member object ID to allowedLabUserIds and populate protectedUserIds. Both arrays must use lowercase GUIDs. Check emergency access, role eligibility, service accounts and synchronization status manually.
5. Test the rejection and dry-run cases first. The connector may omit UserId, UserTenantId or UserEmailAddress depending on client and response path. In that case this workflow fails closed; do not weaken identity checks to make the test pass. Verify an approved actionable-message client; for production use a vetted authenticated approval system with durable audit records.
6. If testing live writes is authorized, assign only the three documented Graph application roles to the worker managed identity, confirm effective permissions, and deliberately switch dryRun to false. Use a disposable lab account and monitor the entire run.
7. Store the HTTP trigger callback URL securely. Do not share it publicly. Configure access restrictions and preferably authenticated invocation for production; this template does not provision that perimeter.
8. After testing, disable the workflow, remove Graph grants and clean up the lab.

## Sentinel parent (manual integration)

1. Create a separate Consumption playbook with a native Sentinel incident trigger and authorized connection. Start with analyst-initiated execution, not an unconditional incident-created containment rule.
2. Extract account entities and resolve a single unambiguous Entra object ID in the correct tenant. Confirm the incident is valid, account belongs to the lab allowlist and a change/incident reference exists. Skip ambiguous or unsupported entities.
3. Call the worker with only the object ID and incident reference. Protect the callback URL. Treat HTTP 202 only as request accepted; the parent must not report containment success based on this response.
4. For this lab, inspect the worker run and Graph state, then have an authorized analyst add a Sentinel incident comment documenting verified outcome, reviewer and timestamp. A production integration needs durable state, deduplication, callback or polling with authenticated correlation, and audit retention; this is not included.
5. Prevent repeated requests for the same incident and target through a durable idempotency store in the parent. Worker trigger concurrency is limited to one, but it does not provide durable replay protection; a pending approval can queue subsequent requests.
6. If enabling automation-rule invocation, configure the Sentinel service account access to the parent playbook resource group. Review incident scope, access controls and audit policy.

## Operational caveats

Do not use the template to respond to a guest, privileged administrator or hybrid identity. The approver must recheck target role eligibility and incident context before approving. For production implement live privileged-role checks, independent change authorization, protected target policy, durable approval expiration and stronger caller authentication. The template uses a 15-minute age gate, not a connector cancellation timer.

- https://learn.microsoft.com/en-us/graph/api/user-update?view=graph-rest-1.0
- https://learn.microsoft.com/en-us/graph/api/user-revokesigninsessions?view=graph-rest-1.0
- https://learn.microsoft.com/en-us/azure/logic-apps/authenticate-with-managed-identity
- https://learn.microsoft.com/en-us/azure/sentinel/automation/authenticate-playbooks-to-sentinel
- https://learn.microsoft.com/en-us/azure/sentinel/automation/run-playbooks
