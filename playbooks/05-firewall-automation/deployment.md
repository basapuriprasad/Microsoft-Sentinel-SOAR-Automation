# Deployment and configuration

## Firewall policy

1. Use an authorized isolated Azure Firewall deployment. Create a dedicated IP Group in the intended resource group and tag it soarPurpose=destination-deny. Use single IPv4 addresses or /32 entries only.
2. In Firewall Policy, configure an explicitly approved deny network rule with the dedicated group as destination and a narrowly scoped test source, protocol and destination port. Select priority only after reviewing inherited policy and rule processing. Do not reuse this group in other rules or firewalls. An empty referenced IP Group causes that rule to be skipped.
3. Enable resource-specific Azure Firewall network rule logs to Log Analytics and collect Azure Activity events for configuration audit.
4. Confirm routes direct the test traffic through the firewall. Document the expected rule name, policy and resource ID.

## Identity and access

| Principal | Access |
|---|---|
| Worker identity | Custom Azure RBAC role with Microsoft.Network/ipGroups/read and Microsoft.Network/ipGroups/write, assigned only at the dedicated existing IP Group |
| Deployment operator | Authorized Azure deployment permissions |
| Outlook connector | Authorized individual organizational mailbox |
| Sentinel parent | Authorized Sentinel connection; Sentinel Responder for comments |
| Sentinel automation service | Sentinel Automation Contributor on parent playbook resource group when invoking by automation rule |

Define the custom role at an appropriate assignable resource-group or subscription scope, but assign it to the worker only at the target IP Group resource. Do not grant Network Contributor across the subscription. Do not grant delete or firewall policy write. Depending on ARM asynchronous-operation handling, reading operation status can require separate permission; validate this and grant narrowly if needed. No automatic RBAC assignment is included.

## Logic App

1. Create and authorize an existing Office 365 Outlook API connection. Confirm approval action and response identity fields in the designer.
2. Deploy azuredeploy.json to the lab resource group. Enter the connection name, reviewer email/object ID, tenant ID, full IP Group resource ID and expected firewall policy resource ID.
3. Configure approvedIps and protectedIps with exact canonical addresses. Review public routability, threat evidence and critical dependencies manually. Keep dryRun true and the workflow disabled initially.
4. Enable for controlled dry-run testing. Protect the request callback URL and restrict invocation. The template does not configure a production caller authentication perimeter.
5. Confirm SelectedOption, UserId, UserTenantId and UserEmailAddress are returned by the approved Outlook client. Missing identity metadata causes denial; use an authenticated approval system if needed. The age gate is not a cancellation timer.
6. Establish exclusive ownership of IP Group writes. Suspend other automation and IaC changes to this group during the workflow and rollback. Only after authorization grant the scoped role and set dryRun false.
7. Check run history, provisioning state, Activity Log and traffic logs. Do not assume a 202 acknowledgement or a successful ARM operation means traffic is blocked.

## Request contract

```json
{"ip":"192.0.2.10","incidentReference":"LAB-IR-005"}
```

The example is reserved for documentation and must not be approved for live blocking. An empty allowlist rejects the request. Use a verified, controlled public destination for an authorized live test.

## Sentinel integration

Create a separate incident-triggered parent playbook. Extract the correct destination IP from network evidence, not an arbitrary source IP. Correlate threat intelligence, firewall logs, asset context and incident ownership. Deduplicate by incident and address; protect the HTTP callback and bound the number of requests. Start with analyst-triggered execution. HTTP 202 indicates acceptance, not completion. Verify the worker outcome and firewall log evidence before recording an incident comment with reviewer, target, rule, change time and expiry. Use a durable change ledger for production ownership and replay protection; not included in the worker.

## References

- https://learn.microsoft.com/en-us/azure/firewall/ip-groups
- https://learn.microsoft.com/en-us/azure/role-based-access-control/permissions/networking
- https://learn.microsoft.com/en-us/azure/logic-apps/authenticate-with-managed-identity
