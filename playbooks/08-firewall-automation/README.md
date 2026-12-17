# 08 — Firewall Automation

[← Portfolio](../../README.md) · [ARM template](azuredeploy.json) · [Deployment](deployment.md) · [Verification queries](verification.kql) · [Validation](validation.md) · [Rollback](rollback.md)

## Objective

Contain confirmed malicious outbound destinations through Azure Firewall. Sentinel provides incident context, Logic Apps coordinates approval, and Azure Resource Manager updates a dedicated IP Group referenced by an existing destination-deny network rule. This design avoids rewriting the complete firewall policy.

**Platform:** Microsoft Sentinel, Azure Logic Apps (Consumption), Azure Firewall Policy, Azure Resource Manager.

## Architecture

```mermaid
flowchart TD
 A[Sentinel network incident] --> B[Resolve destination IP and review evidence]
 B --> C[HTTP containment worker]
 C --> D{Canonical IPv4 and approved scope?}
 D -- No --> X[Stop]
 D -- Yes --> E[Individual analyst approval]
 E --> F{Verified and timely?}
 F -- No --> X
 F -- Yes --> G{Dry run?}
 G -- Yes --> H[Record simulation]
 G -- No --> I[Read dedicated IP Group]
 I --> J{Healthy, expected policy and tag?}
 J -- No --> X
 J -- Yes --> K[Check membership and prepare append]
 K --> L[Re-read and compare ETag]
 L --> M{Snapshot unchanged?}
 M -- No --> X
 M -- Yes --> N[PUT IP Group with preserved entries]
 N --> O[Verify membership and provisioning]
 O --> P[Validate deny rule traffic logs]
 P --> Q[Update incident and track expiry]
```

The template deploys the request-triggered worker. Configure the Sentinel parent, firewall policy rule, traffic verification and expiry tracking separately.

## Implementation

| Component | Configuration |
|---|---|
| Target | One canonical IPv4 destination per request |
| Policy | Existing, dedicated destination-deny network rule referencing the IP Group |
| Approval | Outlook actionable approval, named reviewer, 15-minute execution window |
| Authentication | System-assigned managed identity for Azure Resource Manager |
| API | GET and PUT Microsoft.Network/ipGroups, API version 2025-05-01 |
| Idempotency | Exact IP or /32 membership check; preserve other entries |
| Verification | Read back IP Group and compare desired address set and provisioning state |
| Recovery | Separate approved removal of the incident-owned entry |

## Operational controls

- The workflow starts disabled, with dryRun enabled and an empty approved IP list. The request cannot override those controls or choose the resource.
- Configure the approved and protected lists with exact, independently verified public IPv4 addresses. IPv4 syntax validation is not a public-address classifier. Review shared/CDN infrastructure, business dependencies and reserved or private addresses before adding candidates.
- Use a dedicated IP Group tagged soarPurpose=destination-deny and associated with exactly the expected firewall policy, with no classic firewall references. Confirm that no other rules use the group.
- Serialize workflow runs. A second GET checks the resource ETag before writing. The IP Groups PUT documentation does not establish conditional-write support; the ETag comparison is not atomic. Require exclusive writer ownership of this group, including during rollback. Do not use a shared group or concurrent IaC updates.
- The worker appends a /32, preserves the existing list and tags, and skips exact duplicates. It does not perform CIDR overlap analysis; maintain single-address entries in this dedicated group.
- A successful IP Group update does not prove traffic enforcement. Check the policy evaluation order, routing and actual deny events. Track block expiry independently; the worker does not auto-unblock.

This implementation targets Azure Firewall, not Palo Alto PAN-OS. Palo Alto detections can provide incident evidence, but blocking occurs only on the configured Azure Firewall path.

## References

- [Azure Firewall IP Groups](https://learn.microsoft.com/en-us/azure/firewall/ip-groups)
- [IP Group REST update](https://learn.microsoft.com/en-us/rest/api/virtualnetwork/ip-groups/create-or-update?view=rest-virtualnetwork-2025-05-01)
- [Firewall rule processing](https://learn.microsoft.com/en-us/azure/firewall/rule-processing)
- [AZFWNetworkRule](https://learn.microsoft.com/en-us/azure/azure-monitor/reference/tables/azfwnetworkrule)
