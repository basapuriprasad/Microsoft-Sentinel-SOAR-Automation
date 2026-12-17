# Operations runbook

## Response interpretation

| HTTP | Meaning |
|---|---|
| 200 DryRun | Planned severity mapping, no API calls |
| 200 Existing | Existing record verified by exact key |
| 200 ConfirmedAfterCreateAttempt | Record confirmed by lookup after create attempt; may have been created by another authorized request |
| 400 | Invalid input or uniqueness gate disabled |
| 409 | Multiple records or mismatched correlation |
| 502 | Lookup/reconciliation unavailable or no confirmed ticket |

A Logic App timeout can occur before a response is returned. Inspect the run and query ServiceNow by the exact correlation key before retrying. If the POST succeeded but the subsequent GET fails, do not blindly create another record.

## Duplicate or incorrect ticket

1. Pause repeated submissions for the incident.
2. Verify workspace and incident GUID, custom field definition, unique index, domain ACLs and business rules.
3. Locate matching records and ask the authorized ITSM owner to reconcile duplicates. Do not automatically delete or close tickets.
4. Verify assignment group, impact, urgency and priority. Escalate discrepancies to the incident owner.
5. Record the verified ticket reference in Sentinel and resume automation only when the issue is resolved.

The integration is deliberately one-way and create-only. Ticket updates, closure synchronization, retry queues and durable parent comment deduplication are separate controls.
