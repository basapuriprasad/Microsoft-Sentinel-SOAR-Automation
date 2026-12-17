# Validation and recovery

**All cases pending.** Expected outcomes are not observed results.

| Case | Test condition | Expected |
|---|---|---|
| 01 | Default empty allowlist | No approval request or Graph calls |
| 02 | Allowlisted target also protected | No approval request or Graph calls |
| 03 | Reviewer is target | No approval request or Graph calls |
| 04 | Valid lab target; reviewer rejects | No Graph calls |
| 05 | Approve with missing, wrong or different tenant reviewer identity | No Graph calls |
| 06 | Approval older than 15 minutes | No Graph calls when response arrives |
| 07 | Valid approval; dryRun true | Simulated outcome only |
| 08 | Valid approval; Graph GET fails or returns guest/synced account | No Graph writes |
| 09 | Authorized cloud-only test user; valid approval; dryRun false | Disable, verify disabled state, revoke and check returned value |
| 10 | PATCH fails or verification does not confirm disabled | No revoke; inspect actual state |
| 11 | Revoke fails or returns false | Account may remain disabled; escalate partial containment |
| 12 | Duplicate incident or request replay | Parent should deduplicate; worker alone does not guarantee replay prevention |
| 13 | Unauthorized invocation | Production caller controls reject it; test separately because template does not configure them |

Prefer synthetic or mocked tests; only case 09 and approved failure simulations require real test-user effects. Capture expected vs actual, workflow run ID, UTC time, template version, and sanitized evidence. Do not upload personal identity data, approval links, callback URLs or access tokens.

## Recovery runbook

1. Inspect Graph accountEnabled and relevant Entra audit/sign-in records even when a request times out or reports failure.
2. If account is disabled but revocation is unconfirmed, keep it disabled pending analyst review; an authorized administrator verifies session state and may request revocation again through the incident process.
3. Investigate credential compromise, reset credentials and authentication methods as warranted, review persistence and affected applications. Session revocation does not guarantee every existing access token is immediately invalid.
4. Re-enable only after incident owner and IAM approval, using separate authorized administration and verification. No automatic rollback or account re-enable is included.
5. Record who approved, actions taken, errors, recovery decision and verification. Keep the incident open until the team confirms the outcome.
