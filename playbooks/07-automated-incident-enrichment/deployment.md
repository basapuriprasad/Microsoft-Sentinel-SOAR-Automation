# Deployment and permissions

## Prerequisites

A Sentinel-enabled Log Analytics workspace receiving Entra interactive sign-in logs, Defender XDR with onboarded endpoint telemetry, and an authorized Entra tenant. Use a dedicated test user and MDE device.

| Principal | Required access |
|---|---|
| Azure deployment operator | Resource deployment permissions |
| Worker managed identity | Microsoft Graph application User.Read.All and ThreatHunting.Read.All |
| Worker managed identity | Log Analytics Reader at the configured workspace, or narrower query access where supported |
| Sentinel parent | Authorized Sentinel connection and Sentinel Responder if adding incident comments |
| Sentinel automation service | Sentinel Automation Contributor on parent playbook resource group when invoked by automation rules |

Graph application roles and Azure RBAC are separate. Grant application roles only through an authorized Entra administrator. User.Read.All and ThreatHunting.Read.All can expose broad tenant data; the allowlists limit this worker, not its underlying identity privileges. No write permissions or automated role grants are included. AccountEnabled is deliberately omitted from the selected profile fields.

## Configuration

1. Deploy azuredeploy.json through custom ARM deployment. Provide the Log Analytics workspace ID (customer GUID, not Azure resource ID).
2. Configure lowercase Entra user object IDs and 40-character MDE device IDs in allowedUserIds and allowedDeviceIds. Verify the identity/device pair from incident evidence.
3. Keep dryRun true. Review the disabled workflow in the designer, then enable for authorized dry-run invocation.
4. Protect the HTTP callback URL and restrict callers. Use authenticated invocation and access restrictions for production; the template does not provision that perimeter.
5. Assign the documented read roles to the managed identity. Check the Graph token audience and Log Analytics audience (https://api.loganalytics.azure.com); verify current API support and RBAC in the tenant before use.
6. Set dryRun false only for authorized investigation. Verify SigninLogs, DeviceInfo and DeviceProcessEvents are available in their respective query environments. The worker uses Azure Monitor for SigninLogs and Graph advanced hunting for XDR tables.
7. Inspect each source status, including partial results from Azure Monitor. Do not interpret HTTP 200 or zero counts as a clean incident. HTTP errors and timeouts may prevent a consolidated response.
8. Monitor cost, query volume, permissions and run history. The template disables retries; implement bounded backoff and deduplication before broader deployment.

## Request contract

```json
{"incidentNumber":107,"userObjectId":"00000000-0000-0000-0000-000000000007","deviceId":"0000000000000000000000000000000000000007"}
```

Fictional identifiers only. The default empty lists reject the request. A permitted dry run returns the four planned sources without API calls.

## Sentinel parent integration

1. Create a native Microsoft Sentinel incident-triggered Logic App and authorize its connection.
2. Resolve exactly one Entra account object ID and MDE device ID from the incident's account/host entities and Defender evidence. Do not confuse Entra device GUIDs, hostnames or workspace IDs with MDE device IDs.
3. Verify both entities are in the configured investigation scope and belong to the incident. If a pair cannot be resolved, skip this worker and investigate separately.
4. Deduplicate requests by workspace, incident and entity pair. Call the worker over a protected HTTP connection with the request contract.
5. Normalize the returned evidence: for Azure Monitor, interpret table columns together with their row arrays; for Graph hunting, interpret named result fields. Track unavailable sources separately from valid empty results.
6. Add a minimal incident comment with collection timestamp, source status, relevant record counts and endpoint exposure context. Do not include full directory profiles or raw telemetry. Use an authorized analyst to verify the comment and investigate further.
7. Enable incident-created automation only after validating permissions, scope and duplicate handling. Do not trigger repeatedly on enrichment comments. Keep the incident open until analyst review.

The native parent, durable deduplication, comment formatting and a retry queue are separate integration work; the worker returns evidence only.

References:
- https://learn.microsoft.com/en-us/graph/api/user-get?view=graph-rest-1.0
- https://learn.microsoft.com/en-us/graph/api/security-security-runhuntingquery?view=graph-rest-1.0
- https://learn.microsoft.com/en-us/azure/azure-monitor/logs/api/access-api
- https://learn.microsoft.com/en-us/azure/sentinel/automation/run-playbooks
