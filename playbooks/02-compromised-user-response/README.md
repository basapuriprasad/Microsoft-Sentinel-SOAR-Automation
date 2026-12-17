# 02 — Compromised User Response

[← Portfolio](../../README.md) · [ARM template](azuredeploy.json) · [Permissions and integration](deployment.md) · [Validation and recovery](validation.md)

## Objective

Contain a confirmed compromised Microsoft Entra ID member account by blocking new sign-ins and requesting refresh-token/session revocation after explicit human approval. The reusable request-triggered Logic App is separate from the Sentinel parent incident playbook. The parent is documented, not deployed by this template.

**Platform:** Azure Logic Apps (Consumption). See the [validation guide](validation.md) for test scenarios and recovery procedures.

The workflow is initially disabled, with dry-run mode enabled and no accounts allowlisted. Configure the reviewer and authorized lab users before enabling it.

## Architecture

```mermaid
flowchart TD
  A[Sentinel incident / analyst review] --> B[Parent: identify one Entra user object ID]
  B --> C[Containment worker]
  C --> D{Allowlisted and not protected?}
  D -- No --> X[Stop without writes]
  D -- Yes --> E[Outlook actionable approval]
  E --> F{Approved by expected tenant and reviewer within 15 min?}
  F -- No --> X
  F -- Yes --> G{Dry run?}
  G -- Yes --> H[Record simulated outcome]
  G -- No --> I[Graph GET target]
  I --> J{Matching member and not synced?}
  J -- No --> X
  J -- Yes --> K[PATCH accountEnabled false]
  K --> L[GET and verify disabled]
  L --> M[POST revokeSignInSessions]
  M --> N[Verify Graph response and record outcome]
  K -. Failure .-> O[Manual investigation]
  L -. Failure .-> O
  M -. Failure .-> O
```

## Approval and protective gates

- One immutable Entra user object ID per request. Use lowercase GUIDs in the allowlist and denylist; no UPN-based writes or bulk actions.
- The allowlist is for dedicated, cloud-only, nonprivileged lab users. Emergency-access accounts, privileged/PIM-eligible users, service identities, shared accounts and production users must never be allowed. Populate protectedUserIds as a second safeguard. The reviewer must check current role assignments and eligibility in the trusted portal; the template does **not** query live directory roles or enforce administrative-unit scoping. The lists are configuration, not an authorization boundary against workflow administrators.
- Approval is requested from a configured individual Outlook mailbox, not a caller-provided address or distribution list. The selected option, reviewer object ID, tenant ID, email and 15-minute age must all match. Missing identity metadata, rejection, late approval or connector failure does not authorize writes. The age check prevents late execution; it does not cancel the pending connector action at 15 minutes.
- The request cannot supply its own approval or override dryRun. Keep the HTTP callback secret and restrict caller access. Configure an authenticated parent and production-grade request authorization before broader use.
- Dry run performs approval but does not call Graph. Only disable dryRun after authorized isolated testing and permission review.

## Graph operations

| Step | Operation | Outcome |
|---|---|---|
| Read | GET /v1.0/users/{id} | Validate exact ID, member account and synchronization status |
| Disable | PATCH /v1.0/users/{id} with accountEnabled=false | Request sign-in block |
| Verify | GET /v1.0/users/{id} | Confirm accountEnabled is false |
| Revoke | POST /v1.0/users/{id}/revokeSignInSessions | Request refresh-token and browser-session invalidation |
| Review | Check returned value and run status | Document result or escalate partial failure |

Revocation can take time to propagate and does not guarantee immediate termination of all issued access tokens or application sessions. Hybrid and guest identities are outside this sample. Graph write operations do not automatically retry; a timeout may still have changed state. Verify before retrying. Never automatically re-enable an account if revocation fails.

## Example request

```json
{"userObjectId":"00000000-0000-0000-0000-000000000001","incidentReference":"LAB-IR-002"}
```

This fictional ID is not an authorized target. With the default empty allowlist it produces no approval request or Graph calls. Because the workflow waits asynchronously for a reviewer, the HTTP trigger acknowledges acceptance rather than providing the final containment outcome. Inspect run history; do not treat HTTP 202 as success.

## Implementation notes

The ARM file deploys a Consumption Logic App using an existing Office 365 Outlook API connection and a system-assigned managed identity. It does not create the mailbox connection, assign Graph app roles or activate the workflow. Follow the deployment guide before enabling it. The worker is not itself a Sentinel incident-triggered playbook.

No credential, tenant ID, personal mailbox or production incident is included.

## References

- [Graph update user](https://learn.microsoft.com/en-us/graph/api/user-update?view=graph-rest-1.0)
- [Graph revoke sign-in sessions](https://learn.microsoft.com/en-us/graph/api/user-revokesigninsessions?view=graph-rest-1.0)
- [Office 365 Outlook connector and approval limitations](https://learn.microsoft.com/en-us/connectors/office365/)
- [Logic Apps approval workflow](https://learn.microsoft.com/en-us/azure/logic-apps/tutorial-process-mailing-list-subscriptions-workflow)
