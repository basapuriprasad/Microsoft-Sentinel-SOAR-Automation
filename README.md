# Microsoft Sentinel | SOAR Automation

**Prasad Basapuri · Security Engineering Portfolio**

Security orchestration, automation and response (SOAR) workflows for Microsoft Sentinel using Azure Logic Apps, threat intelligence and approval-based incident response.

## Playbook catalog

| Project | Objective | Validation guide |
|---|---|---|
| [01 — IP reputation enrichment](playbooks/01-ip-reputation-enrichment/README.md) | Retrieve VirusTotal and AbuseIPDB reputation for approved IPs | [Test plan](playbooks/01-ip-reputation-enrichment/validation.md) |
| [02 — Compromised user response](playbooks/02-compromised-user-response/README.md) | Approval-based account disablement and session revocation for authorized lab users | [Test plan](playbooks/02-compromised-user-response/validation.md) |
| [03 — Phishing incident response](playbooks/03-phishing-incident-response/README.md) | Automated email, attachment and URL-click investigation with analyst-controlled remediation | [Test plan](playbooks/03-phishing-incident-response/validation.md) |
| [04 — Endpoint containment](playbooks/04-endpoint-containment/README.md) | Approval-based MDE device isolation, action status verification and recovery | [Test plan](playbooks/04-endpoint-containment/validation.md) |
| [05 — Firewall automation](playbooks/05-firewall-automation/README.md) | Approval-based Azure Firewall destination IP blocking, change verification and rollback | [Test plan](playbooks/05-firewall-automation/validation.md) |
| [06 — Teams and email notifications](playbooks/06-teams-email-notifications/README.md) | Severity-based SOC notifications with independent Teams and Outlook status reporting | [Test plan](playbooks/06-teams-email-notifications/validation.md) |
| [07 — Automated incident enrichment](playbooks/07-automated-incident-enrichment/README.md) | Consolidated Entra identity, Sentinel sign-in and Defender endpoint context | [Test plan](playbooks/07-automated-incident-enrichment/validation.md) |
| [08 — ServiceNow integration](playbooks/08-servicenow-integration/README.md) | Incident ticket creation, impact and urgency mapping, unique correlation and reconciliation | [Test plan](playbooks/08-servicenow-integration/validation.md) |

## Engineering approach

- Document the trigger, data flow, permissions, deployment and expected failure handling.
- Apply least privilege, data minimization and protected credentials.
- Keep external enrichment separate from containment. Require authorization and human approval for high-impact actions.
- Record actual test outcomes before claiming deployment or production readiness.

The repository contains lab-oriented reference workflows. Each project includes a validation guide with test scenarios and expected outcomes.

Related project: [Microsoft Sentinel Detection Engineering](https://github.com/basapuriprasad/Microsoft-Sentinel-Detection-Engineering).

Use only authorized environments. Never commit credentials, callback URLs, actual incident data or confidential configurations.
