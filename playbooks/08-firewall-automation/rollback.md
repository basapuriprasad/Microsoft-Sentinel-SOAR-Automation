# Rollback and block expiry

1. Record incident ID, IP, reviewer, prior membership, proposed expiry and observed enforcement in a durable change ledger. An IP may be required by more than one incident.
2. Obtain separate authorization for release after reviewing active incidents and threat evidence. Do not remove pre-existing or independently required entries.
3. Pause worker submissions and establish exclusive writer ownership. Read the current IP Group; compare with the ledger, not a stale full-list backup.
4. Remove only the authorized incident-owned /32 from the current list through an approved Azure administration change. Preserve every other member and the resource tags. If the list becomes empty, understand that the referenced firewall rule is skipped.
5. Verify IP Group provisioning, effective firewall policy, routing and authorized connectivity. Record the actual outcome in Sentinel, including any remaining restrictions.
6. Resume the worker only when the group is healthy and the change is complete.

If an update times out, inspect Azure Activity and current membership before any retry or rollback. No automatic expiry or rollback is included: implement durable ownership, expiry scheduling and exclusive-write coordination before production use.
