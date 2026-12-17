# Deployment and permissions

## ServiceNow configuration

1. Use an authorized nonproduction ServiceNow instance and designated security assignment group.
2. Have the ServiceNow administrator add a string field named u_sentinel_key to the incident table, length at least 73 characters (prefer 100). Configure a server-side unique index/constraint for nonempty integration keys. Confirm existing unrelated incidents and empty values are not disrupted; if the instance cannot enforce this safely, use an approved dedicated integration table or server-side idempotent API and adapt the worker. Do not enable this worker without actual uniqueness enforcement.
3. Validate exact field names, read/create ACLs, domain separation, mandatory fields and business rules. Confirm the integration identity can find every incident it may create by key, including closed incidents. A missing field or invisible record must not be treated as proof of absence.
4. Create a dedicated least-privilege integration account permitted to read the relevant incident records and create incidents with the required fields. No delete, admin or unrestricted update permissions are required. Add any instance-specific mandatory fields through controlled configuration.
5. Verify the assignment group sys_id, the impact/urgency matrix and the returned calculated priority. Confirm two attempts with the same key cannot create two records.

## Azure deployment

| Identity | Access |
|---|---|
| ARM deployer | Authorized resource deployment permissions |
| ServiceNow integration account | Scoped read and create through Table API and field ACLs |
| Sentinel parent | Authorized Sentinel connection; Sentinel Responder for incident comments |
| Sentinel automation service | Sentinel Automation Contributor on parent playbook resource group if required |

Deploy azuredeploy.json using a custom ARM deployment. Supply the approved instance subdomain (lowercase, without URL), workspace customer GUID, integration username, secure password and assignment group sys_id. Use a Key Vault-backed ARM parameter or approved secret process; never commit populated parameter files. The HTTP action uses Basic authentication over HTTPS for this reference deployment. Replace with approved OAuth or another approved integration mechanism for production.

Keep dryRun true, uniqueKeyVerified false and the workflow initially disabled. Review the designer, protect the callback URL and enable only for authorized testing. The template does not configure production caller authentication or network restrictions. After dry-run review and documented unique constraint verification, set uniqueKeyVerified true and dryRun false for a controlled test. A flag alone does not create a unique constraint.

## Request contract

```json
{"incidentId":"00000000-0000-0000-0000-000000000008","incidentNumber":108,"severity":"High"}
```

The identifiers are fictional. The workspace is configured in the worker; the incident ID is the incident resource name GUID, not the human-readable incident number. Only High, Medium and Low are accepted.

## Native Sentinel parent

1. Configure a separate Microsoft Sentinel incident-triggered playbook and authorize its connection.
2. Extract the incident resource GUID, incident number and severity from the actual trigger schema. Scope this parent to the worker's configured workspace. Filter Informational incidents and verify the incident belongs to this workspace.
3. Invoke the worker through a protected callback. Use HTTP response status and outcome; never interpret a timeout as no ticket created.
4. For a confirmed ticket, add a Sentinel comment containing ServiceNow ticket number, sys_id, correlation key and observed priority. Use a durable per-incident comment ledger to prevent repeated comments. Do not trigger on the worker's own comment.
5. Configure incident-created automation only after controlled testing. Reconcile priority escalations and status synchronization separately; the worker does not update existing tickets or implement bidirectional synchronization.
6. Monitor run failures, credential rotation, ServiceNow throttling and assignment-group routing.

References:
- https://www.servicenow.com/docs/r/api-reference/rest-apis/c_TableAPI.html
- https://www.servicenow.com/docs/r/platform-administration/table-administration-and-data-management/t_CreateCustomIndex.html
- https://learn.microsoft.com/en-us/azure/logic-apps/logic-apps-securing-a-logic-app
- https://learn.microsoft.com/en-us/azure/sentinel/automation/run-playbooks
