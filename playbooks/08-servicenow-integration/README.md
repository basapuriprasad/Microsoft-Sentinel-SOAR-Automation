# 08 — ServiceNow Integration

[← Portfolio](../../README.md) · [ARM template](azuredeploy.json) · [Deployment](deployment.md) · [Validation](validation.md) · [Operations runbook](operations.md)

## Objective

Create a ServiceNow ITSM incident for an actionable Microsoft Sentinel incident, route the ticket to the security operations assignment group and preserve a stable link between both systems. Azure Logic Apps handles priority inputs, duplicate detection and reconciliation of ambiguous create responses.

**Platform:** Microsoft Sentinel, Azure Logic Apps (Consumption), ServiceNow Table REST API.

## Architecture

```mermaid
flowchart TD
 A[Sentinel incident created] --> B[Parent: extract incident ID, number and severity]
 B --> C[HTTP ticket worker]
 C --> D{Valid scope and supported severity?}
 D -- No --> X[Reject]
 D -- Yes --> E[Build workspace plus incident correlation key]
 E --> F{Dry run?}
 F -- Yes --> G[Return planned mapping]
 F -- No --> H{Unique index confirmed?}
 H -- No --> X
 H -- Yes --> I[GET incident by correlation key]
 I --> J{Matching records}
 J -- One --> K[Return existing ticket]
 J -- Multiple or uncertain --> L[Manual reconciliation]
 J -- Zero --> M[POST incident]
 M --> N[GET by correlation key after create attempt]
 N --> O{Exactly one verified ticket?}
 O -- Yes --> P[Return confirmed ticket number and sys_id]
 O -- No --> L
 K --> Q[Parent: record ticket reference in Sentinel]
 P --> Q
```

The ARM template deploys the request-triggered ticket worker. The native Sentinel incident parent and comment action are configured separately.

## Severity mapping

| Sentinel severity | ServiceNow impact | ServiceNow urgency | Illustrative priority |
|---|---|---|---|
| High | 1 — High | 1 — High | P1 |
| Medium | 2 — Medium | 2 — Medium | P3 |
| Low | 3 — Low | 3 — Low | P5 |
| Informational | Not routed | Not routed | N/A |

The worker sends impact and urgency, not priority. ServiceNow calculates priority according to the instance's configured business rules or lookup matrix. Review the actual returned priority and adapt the mapping to the organization's incident policy.

## REST integration

| Operation | Request |
|---|---|
| Lookup existing incident | GET /api/now/table/incident with sysparm_query on u_sentinel_key |
| Create incident | POST /api/now/table/incident |
| Verify creation or reconcile | GET /api/now/table/incident using the same key |

The correlation key is the lowercase Log Analytics workspace GUID and Sentinel incident GUID joined by a colon. It is stored in a custom unique field, u_sentinel_key, and in correlation_id for cross-system reference. The custom field and server-side uniqueness constraint must be configured by a ServiceNow administrator before live mode. The standard correlation_id field alone is not assumed unique.

A pre-create lookup avoids routine duplicates. A unique constraint is required to prevent concurrent creates. After every create attempt, the worker reads the record by key, including after failure or timeout, and returns the confirmed ticket if exactly one matches. It never updates, reopens or closes an existing ticket.

## Security and reliability

- Fixed instance, workspace and assignment group. Callers cannot supply URLs, encoded queries, ticket descriptions or recipients.
- GUID syntax and safe characters are checked before building the encoded query. The worker sends minimal incident metadata, not alert evidence or credentials.
- Basic authentication over TLS is the reference implementation for an authorized test instance. Credentials are supplied as secure deployment parameters and HTTP action inputs and outputs are protected. For production, use approved OAuth and secret lifecycle controls.
- Dry-run mode is enabled and the workflow is disabled initially. A separate uniqueKeyVerified gate requires an operator to confirm server-side uniqueness before live use; it does not inspect the database constraint itself.
- No automatic retries of POST. Reconcile ambiguous results before another create attempt. Serialize worker runs, but rely on ServiceNow uniqueness across workers.

## References

- [ServiceNow Table API](https://www.servicenow.com/docs/r/api-reference/rest-apis/c_TableAPI.html)
- [Require unique field values](https://www.servicenow.com/docs/r/platform-administration/t_RequiringUniqueValuesForAField.html)
- [Logic Apps HTTP actions](https://learn.microsoft.com/en-us/azure/logic-apps/logic-apps-workflow-actions-triggers)
