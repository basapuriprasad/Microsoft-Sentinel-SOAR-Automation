# Endpoint isolation recovery

1. Locate the machine action in Defender Action center. If submission timed out without an action ID, search the exact device and incident reference before retrying.
2. Distinguish Pending, InProgress, Succeeded, Failed, TimeOut and Cancelled. A queued action is not completed containment.
3. If Defender connectivity is interrupted, coordinate with the endpoint owner using the independent recovery channel. Review VPN and network restrictions and follow vendor-supported recovery.
4. After investigation and remediation, obtain separate release authorization from the incident owner and endpoint team.
5. An authorized operator releases the verified device through Defender or the documented POST /api/machines/{id}/unisolate endpoint with an incident-linked Comment. The worker never executes release automatically.
6. Verify the release action status, device connectivity, sensor health and residual risk. Record the approval, action ID and outcome in Sentinel.

Reference: https://learn.microsoft.com/en-us/defender-endpoint/api/unisolate-machine
