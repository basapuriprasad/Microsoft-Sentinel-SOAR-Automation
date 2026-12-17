# Validation plan

**Execution status: pending.** Expected outcomes below are design targets, not observed results.

| Case | Input or condition | Expected |
|---|---|---|
| 01 Default deny | Empty allowlist; 192.0.2.10 | HTTP 400; neither provider runs |
| 02 Missing/invalid IP | Missing ip, empty or unexpected type | Request rejection or failed validation; no provider call |
| 03 Approved public IP | Authorized exact match and valid credentials | HTTP 200 with both provider statuses and counts when available |
| 04 One provider fails | In controlled lab, invalid key for one provider | Other provider can complete; unavailable findings null; no benign assumption |
| 05 Rate limit | Mock or authorized provider quota response | Failed status and null findings; no automatic retry loop |
| 06 No reputation | Mock provider success with zero or absent stats | Zero or null distinguished; analyst review still required |
| 07 Privacy | Check request and run-history access | No incident payload in vendor request; protected API inputs and outputs |
| 08 Sentinel integration | Test incident with approved IP | Parent invokes worker and writes a sanitized comment once |
| 09 No eligible entity | Incident without approved public IP | Parent skips external calls |
| 10 Duplicate events | Same IP repeated in incident | Parent deduplicates and respects run limits |

Test in an isolated authorized Azure resource group; use mocked responses where possible. Do not deliberately exhaust a vendor quota or send reserved/internal addresses to third parties.

Record UTC date, template version, lab environment, expected and actual response, pass/fail, and sanitized evidence. Never publish keys, callback URLs or raw incident contents. Review Azure consumption and API quotas; disable or remove lab resources when finished.
