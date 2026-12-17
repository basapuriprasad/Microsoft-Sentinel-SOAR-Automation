# 01 — IP Reputation Enrichment

[← Portfolio](../../README.md) · [ARM template](azuredeploy.json) · [Sentinel integration](sentinel-integration.md) · [Validation plan](validation.md)

## Objective

Enrich a security incident with independent IP reputation signals from VirusTotal and AbuseIPDB. The sample separates a reusable HTTP-triggered enrichment worker from the Sentinel incident-triggered orchestration layer. It never blocks an address, changes firewall policy or closes an incident.

**Status:** Original lab-oriented template candidate; JSON generated and reviewed, not deployed or executed. The Sentinel parent workflow is a documented manual integration, not an included deployable template.

## Architecture

```mermaid
flowchart TD
  A[Sentinel incident] --> B[Parent playbook: extract IP entities]
  B --> C[Review and approve public IPs]
  C --> D[HTTP enrichment worker]
  D --> E{Exact approved IP match?}
  E -- No --> F[Reject without external calls]
  E -- Yes --> G[VirusTotal report]
  E -- Yes --> H[AbuseIPDB check]
  G --> I[Return provider status and selected counts]
  H --> I
  I --> J[Parent: add incident comment]
  J --> K[Analyst reviews evidence]
```

The ARM template deploys only the worker (from D to I). The parent, IP approval and Sentinel comment actions must be configured separately. The worker takes one IP per request and defaults to an empty allowlist. A trusted operator must verify that allowlisted IPs are public, authorized and permitted for disclosure. Exact string matching is not a general-purpose public IP validator.

## Prerequisites

| Component | Requirement |
|---|---|
| Azure | Resource group, Logic Apps Consumption deployment permissions |
| VirusTotal | API key and suitable usage/license terms for your intended activity |
| AbuseIPDB | API key and sufficient lookup quota |
| Sentinel integration | Sentinel workspace, parent incident playbook and authorized connector identity |
| Governance | Approval to disclose selected IPs to external providers; no internal IPs or personal/confidential data |

## Deploy the worker

1. Open Azure Portal → Deploy a custom template → Build your own template in the editor.
2. Paste the contents of azuredeploy.json, select a lab resource group, and enter the workflow name.
3. Enter the two API keys via secure deployment parameters. Do not save a populated parameter file in Git. For persistent secret management, use Key Vault-backed deployment parameters or redesign the worker to retrieve secrets with managed identity.
4. Leave approvedPublicIps empty for the initial rejection test. Add only explicitly authorized public IPs through a controlled redeployment.
5. Review and deploy, then inspect the workflow definition and run history. Treat this as a candidate until Azure deployment validation and runtime tests pass.
6. Retrieve the HTTP callback URL in the designer. It contains authorization material: keep it secret, restrict access, and use only from an authorized caller. For production, design stronger caller authentication and network/access restrictions.

The system-assigned identity is provisioned for future extension. This worker does not need Sentinel roles and does not use its identity to authenticate to third-party APIs. The native Sentinel parent has separate RBAC requirements.

## Provider requests

| Provider | Method | Data returned by worker |
|---|---|---|
| VirusTotal | GET IP address report, API v3 | Action status, malicious and suspicious engine counts |
| AbuseIPDB | GET check, API v2, 90-day report window | Action status, confidence score and total reports |

Only an approved IP is sent; no incident payload, user name, account data or other entity details are transmitted. The keys are workflow secure-string parameters; HTTP action inputs and outputs are configured as secure in run history. Review permissions to workflow configuration and deployment resources.

## Example payload (synthetic)

```json
{"ip":"192.0.2.10"}
```

The example is a documentation-only reserved address. With the default empty allowlist it returns HTTP 400 and makes no provider call. Do not add it to the external lookup allowlist.

For a permitted lookup, the response contains each provider's status and available findings. A provider failure yields null findings rather than a benign score. A zero score does not establish that an IP is safe.

## Error handling

- Reject unapproved IPs before any provider call.
- Run the providers independently; attempt to return a partial result when one fails or times out.
- Disable automatic HTTP retries in the lab template to reduce accidental quota consumption. In production add bounded backoff, rate limiting and monitoring.
- A failed HTTP invocation, malformed vendor response or workflow timeout may prevent the final response. Monitor runs and use the validation plan to check failure paths.
- Do not automatically classify or contain an IP solely on reputation. Consider NAT, shared hosting, timestamps, internal evidence and provider coverage.

## References

- [Microsoft Sentinel playbooks](https://learn.microsoft.com/en-us/azure/sentinel/automation/logic-apps-playbooks)
- [Sentinel triggers and actions](https://learn.microsoft.com/en-us/azure/sentinel/automation/playbook-triggers-actions)
- [VirusTotal IP report](https://docs.virustotal.com/reference/ip-info)
- [AbuseIPDB API v2](https://docs.abuseipdb.com/)
