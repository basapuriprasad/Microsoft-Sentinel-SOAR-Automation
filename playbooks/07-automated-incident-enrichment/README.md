# 07 — Automated Incident Enrichment

[← Portfolio](../../README.md) · [ARM template](azuredeploy.json) · [Deployment](deployment.md) · [KQL queries](enrichment.kql) · [Validation](validation.md)

## Objective

Reduce manual incident triage by collecting identity, authentication and endpoint context for a confirmed Entra user and Defender device pair. The workflow consolidates evidence from Microsoft Graph, Azure Monitor Logs and Defender XDR into a structured response for the Sentinel incident owner.

**Platform:** Microsoft Sentinel, Azure Logic Apps (Consumption), Microsoft Entra ID, Microsoft Defender XDR, KQL.

## Architecture

```mermaid
flowchart TD
 A[Sentinel incident] --> B[Parent: resolve user object ID and MDE device ID]
 B --> C[HTTP enrichment worker]
 C --> D{Authorized entity scope?}
 D -- No --> X[Reject]
 D -- Yes --> E{Dry run?}
 E -- Yes --> F[Return planned sources]
 E -- No --> G[Graph user profile]
 E -- No --> H[Log Analytics SigninLogs]
 E -- No --> I[Defender DeviceInfo]
 E -- No --> J[Defender user-device process correlation]
 G --> K[Normalize source availability and evidence]
 H --> K
 I --> K
 J --> K
 K --> L[Return consolidated enrichment]
 L --> M[Parent: sanitized incident comment]
 M --> N[Analyst reviews and selects response]
```

The ARM template deploys the read-only request-triggered worker. The native Sentinel parent and incident comment action are configured separately.

## Data sources

| Source | Evidence | Lookback |
|---|---|---|
| Microsoft Graph user API | User type, creation date and synchronization indicator | Current profile |
| SigninLogs | Success/failure record counts, approximate distinct source IPs and latest event | 24 hours |
| DeviceInfo | Latest observed OS, onboarding, sensor health, exposure, asset value and internet-facing flag | 7 days |
| DeviceProcessEvents | Record count, latest activity and approximate distinct filenames matching both device and account object ID | 24 hours |

Sign-in records are not necessarily unique authentication attempts. Process evidence matches the created or initiating process account object ID on the exact MDE device. It establishes an observed association, not compromise or causation. All queries are bounded by entity IDs and time; the result excludes raw IP addresses, process command lines and credentials.

## API integration

| Operation | Endpoint |
|---|---|
| Identity profile | GET graph.microsoft.com/v1.0/users/{id} |
| Sign-in context | POST api.loganalytics.azure.com/v1/workspaces/{workspaceId}/query |
| Device and process context | POST graph.microsoft.com/v1.0/security/runHuntingQuery |

A system-assigned managed identity authenticates to each API. Each source reports its availability and action status independently. Successful empty result sets differ from unavailable or incomplete data.

## Engineering controls

- The request contains one incident number, one Entra object ID and one MDE device ID. Resource scope and authorized IDs are configured in the workflow.
- KQL uses fixed query bodies and Base64-encoded input literals, decoded inside KQL. No caller-provided query or workspace is accepted.
- Run sources independently and return HTTP 200 for all available, 207 for partial availability, 502 when none are available, and 400 for invalid scope. Dry-run returns the planned sources.
- Protect callback credentials, HTTP inputs/outputs and enrichment evidence. Restrict the caller to approved incident automation.
- Default to disabled and dry-run enabled with empty entity allowlists. No directory writes, endpoint response operations or automatic incident closure.

The workflow supports incidents containing both an identifiable user and device. The parent must independently verify that the pair belongs to the incident; an allowlist is not proof of that relationship. Missing tables, stale inventory, non-interactive sign-ins and unmatched object IDs limit the evidence. Review additional telemetry in the portal when needed.

## References

- [Microsoft Graph user API](https://learn.microsoft.com/en-us/graph/api/user-get?view=graph-rest-1.0)
- [Azure Monitor Logs query API](https://learn.microsoft.com/en-us/azure/azure-monitor/logs/api/overview)
- [Graph advanced hunting API](https://learn.microsoft.com/en-us/graph/api/security-security-runhuntingquery?view=graph-rest-1.0)
- [DeviceInfo schema](https://learn.microsoft.com/en-us/defender-xdr/advanced-hunting-deviceinfo-table)
- [DeviceProcessEvents schema](https://learn.microsoft.com/en-us/defender-xdr/advanced-hunting-deviceprocessevents-table)
