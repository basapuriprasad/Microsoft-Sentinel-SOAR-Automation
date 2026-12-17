# Microsoft Sentinel | SOAR Automation

**Prasad Basapuri · Security Engineering Portfolio**

A collection of independently recreated security orchestration, automation and response (SOAR) projects using Microsoft Sentinel, Azure Logic Apps, threat intelligence and approval-based workflows.

## Playbook catalog

| Project | Objective | Status |
|---|---|---|
| [01 — IP reputation enrichment](playbooks/01-ip-reputation-enrichment/README.md) | Retrieve VirusTotal and AbuseIPDB reputation for approved IPs | Template authored; lab validation pending |
| [02 — Compromised user response](playbooks/02-compromised-user-response/README.md) | Verified human approval, account disablement and session revocation for authorized lab users | Template authored; lab validation pending |

## Engineering approach

- Document the trigger, data flow, permissions, deployment and expected failure handling.
- Apply least privilege, data minimization and protected credentials.
- Keep external enrichment separate from containment. Require authorization and human approval for high-impact actions.
- Record actual test outcomes before claiming deployment or production readiness.

Each project is added independently as it is developed and reviewed. These examples are personal portfolio recreations, not customer configurations or evidence of production deployment.

Related project: [Microsoft Sentinel Detection Engineering](https://github.com/basapuriprasad/Microsoft-Sentinel-Detection-Engineering).

Use only authorized environments. Never commit credentials, callback URLs, actual incident data or confidential configurations.
