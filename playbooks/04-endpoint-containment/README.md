# 04 — Endpoint Containment

[← Portfolio](../../README.md) · [ARM template](azuredeploy.json) · [Deployment](deployment.md) · [Validation](validation.md) · [Recovery](recovery.md)

## Objective

Contain a confirmed compromised workstation using Microsoft Defender for Endpoint (MDE) network isolation. Microsoft Sentinel provides the incident context; Azure Logic Apps coordinates target verification, analyst approval and the response action.

**Platform:** Microsoft Sentinel, Azure Logic Apps (Consumption), Microsoft Defender for Endpoint.

## Architecture

```mermaid
flowchart TD
 A[Sentinel endpoint incident] --> B[Resolve MDE machine ID]
 B --> C[Containment worker]
 C --> D{Allowlisted and not protected?}
 D -- No --> X[Stop without action]
 D -- Yes --> E[Outlook approval]
 E --> F{Verified reviewer and timely approval?}
 F -- No --> X
 F -- Yes --> G{Dry run?}
 G -- Yes --> H[Record simulation]
 G -- No --> I[Read MDE device profile]
 I --> J{Expected group, OS and health?}
 J -- No --> X
 J -- Yes --> K[Submit full isolation]
 K --> L[Record action ID]
 L --> M[Read action status]
 M --> N[Verify in Defender Action center]
 N --> O[Update Sentinel incident]
```

The ARM template deploys the request-triggered worker. The native Sentinel parent and incident updates are configured separately.

## API integration

| Operation | Method and path |
|---|---|
| Device profile | GET /api/machines/{id} |
| Network isolation | POST /api/machines/{id}/isolate |
| Action status | GET /api/machineactions/{id} |
| Release isolation | POST /api/machines/{id}/unisolate — separate authorized recovery operation |

The worker authenticates to the Defender for Endpoint API using its system-assigned managed identity. The isolation request returns a machine action. Its ID is recorded and its status checked once after 30 seconds. Only a matching Succeeded action confirms isolation; all other states require follow-up.

## Security controls

- Restrict requests to a single allowlisted MDE device ID in the expected device group. Exclude critical servers, domain controllers, jump hosts and infrastructure.
- Verify individual reviewer object ID, tenant, email, approval decision and age. Missing reviewer metadata fails closed.
- Recheck device identity, group, health, onboarding, Windows 10/11 platform and approval age before submitting full isolation. The reviewer independently checks current asset criticality and VPN configuration.
- Deploy disabled, with dry-run mode enabled and an empty allowlist. Dry run does not call the MDE API.
- Protect callback credentials and action history. Do not automatically retry isolation or release isolated devices.

Full isolation restricts normal network communication. Full-tunnel VPNs can interrupt the Defender service channel; arrange recovery access before approval. Unmanaged devices, servers and other operating systems are outside this workflow.

## Related detections

- [DE-045 — Office application starts a command shell](https://github.com/basapuriprasad/Microsoft-Sentinel-Detection-Engineering/blob/main/detections/endpoint/DE-045-office-spawns-shell.kql)
- [DE-046 — PowerShell encoded command argument](https://github.com/basapuriprasad/Microsoft-Sentinel-Detection-Engineering/blob/main/detections/endpoint/DE-046-powershell-encoded-argument.kql)
- [DE-070 — Failed RDP logons followed by success](https://github.com/basapuriprasad/Microsoft-Sentinel-Detection-Engineering/blob/main/detections/correlation/DE-070-rdp-fail-then-success.kql)

## References

- [Isolate machine API](https://learn.microsoft.com/en-us/defender-endpoint/api/isolate-machine)
- [Get machine by ID](https://learn.microsoft.com/en-us/defender-endpoint/api/get-machine-by-id)
- [Machine action resource](https://learn.microsoft.com/en-us/defender-endpoint/api/machineaction)
- [Release device from isolation](https://learn.microsoft.com/en-us/defender-endpoint/api/unisolate-machine)
