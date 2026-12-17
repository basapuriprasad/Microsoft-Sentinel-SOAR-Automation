# Validation

Execution record: not run. Record actual outcomes after template validation and authorized deployment.

| Case | Scenario | Expected |
|---|---|---|
| 01 | Empty allowlist or unset group | No approval or MDE request |
| 02 | Device on protected list | No approval or MDE request |
| 03 | Reviewer rejects | No MDE calls |
| 04 | Missing or mismatched reviewer identity | No MDE calls |
| 05 | Approval older than 15 minutes | No MDE calls |
| 06 | Approved request with dryRun true | Simulation only |
| 07 | Device lookup fails or mismatches | No isolation submission |
| 08 | Wrong group, inactive, unsupported platform or not onboarded | No isolation submission |
| 09 | Approval expires during lookup | No isolation submission |
| 10 | Authorized disposable workstation | Action ID returned; verify status |
| 11 | HTTP 201 with pending status | Not reported as completed |
| 12 | Submission timeout or mismatch | Check action history before retry |
| 13 | Status query fails or remains pending | Preserve action ID; manual follow-up |
| 14 | Duplicate incident | Parent deduplicates; worker alone does not guarantee it |
| 15 | Approved recovery | Authorized release and connectivity verification |

Use mocked inputs and dry runs first. Record UTC time, version, run ID, reviewer, expected and observed result, and sanitized action evidence. Never isolate production devices for portfolio testing.
