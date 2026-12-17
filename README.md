# Microsoft Sentinel | SOAR Automation

**Prasad Basapuri · Security Engineering Portfolio**

Security orchestration, automation and response (SOAR) workflows for Microsoft Sentinel using Azure Logic Apps, threat intelligence and approval-based incident response.

## Playbook catalog

| Project | Objective | Status |
|---|---|---|
| [01 — IP reputation enrichment](playbooks/01-ip-reputation-enrichment/README.md) | Retrieve VirusTotal and AbuseIPDB reputation for approved IPs | Lab testing pending |
| [02 — Compromised user response](playbooks/02-compromised-user-response/README.md) | Verified human approval, account disablement and session revocation for authorized lab users | Lab testing pending |

## Engineering approach

- Document the trigger, data flow, permissions, deployment and expected failure handling.
- Apply least privilege, data minimization and protected credentials.
- Keep external enrichment separate from containment. Require authorization and human approval for high-impact actions.
- Record actual test outcomes before claiming deployment or production readiness.

The repository contains lab implementations and reference workflows. Test results and deployment evidence are tracked in each project's validation guide.

Related project: [Microsoft Sentinel Detection Engineering](https://github.com/basapuriprasad/Microsoft-Sentinel-Detection-Engineering).

Use only authorized environments. Never commit credentials, callback URLs, actual incident data or confidential configurations.
