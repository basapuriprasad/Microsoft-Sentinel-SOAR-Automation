# Sentinel incident integration

This is the design and manual setup for a separate parent Logic App. The supplied ARM template is a request-triggered worker, not a native Sentinel-triggered playbook; it will not appear directly as a Sentinel automation rule action.

1. In an authorized workspace, create a Consumption playbook with the native **Microsoft Sentinel incident** trigger, preferably using a system-assigned managed identity.
2. Establish the Sentinel API connection and authorize it. Assign the parent identity Microsoft Sentinel Responder at the necessary workspace scope if it will add comments. Use the least privilege that supports the intended actions.
3. Use **Entities – Get IPs** on the incident entities, remove duplicates and bound the number of lookups per run. Verify the actual IP output schema in the designer.
4. Apply the organization's public-IP validation, exclusion and data-disclosure approval policy. Only pass addresses also present on the worker's approved list. Skip private, reserved, unapproved or malformed values.
5. Invoke the HTTP worker once per approved IP with a JSON body containing the ip property. Protect the callback URL and secure the parent's HTTP action inputs and outputs. Do not log the URL or API keys.
6. Inspect HTTP status and provider statuses. For a successful/partial response, add a bounded incident comment containing the IP, available reputation counts, failure status and lookup timestamp. Avoid treating unavailable scores as zero. For rejected requests, skip enrichment and log only appropriate operational context.
7. Start with manual execution against a test incident. Add an incident-created automation rule only after validation. Grant the Sentinel service account **Microsoft Sentinel Automation Contributor** on the playbook resource group as required for automation rules. Confirm the operator has the relevant playbook and automation management permissions.
8. Add deduplication and per-incident run limits to avoid repeated enrichment or comment loops. Do not trigger again solely because the parent added a comment.

No containment, account modification, firewall write or incident closure is performed. Use authorized response playbooks only after analyst review.

References:
- https://learn.microsoft.com/en-us/azure/sentinel/automation/authenticate-playbooks-to-sentinel
- https://learn.microsoft.com/en-us/azure/sentinel/automation/run-playbooks
- https://learn.microsoft.com/en-us/azure/sentinel/automation/playbook-triggers-actions
