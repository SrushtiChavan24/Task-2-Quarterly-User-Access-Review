# Security Incident Escalation

**Organisation:** Ghatpath Coaches  
**Review Date:** 30 November 2026  
**Severity:** Critical  
**Rule Reference:** AR-2 — POST_EXIT_ACTIVITY  
**Status:** Open — Immediate investigation required  
**Escalated To:** Security Lead

## 1. Incident Summary

During the quarterly user access review, post-exit VPN activity was identified for two former employees.

A total of 23 VPN sessions were identified after their authorised access had ended. These sessions indicate that access was not revoked effectively during employee offboarding.

The activity must be investigated as a possible security incident.

## 2. Affected Accounts

| Employee ID | VPN Username | Exit Date | Post-exit Sessions | Finding ID |
|---|---|---|---:|---|
| GCL-0181 | aarti.deshpande | 14-11-2026 | 2 | F-020 |
| GCL-0060 | komal.salunkhe | 31-03-2025 | 21 | F-021 |

## 3. Supporting Evidence

All session timestamps below are in Indian Standard Time (IST). Data transfer values are recorded in bytes.

### 3.1 GCL-0181 — aarti.deshpande

Last authorised access date: 14 November 2026.

| Session ID | Start IST | End IST | Client IP | Bytes In | Bytes Out |
|---|---|---|---|---:|---:|
| VS100227 | 15-11-2026 00:35:33 | 15-11-2026 03:18:02 | 192.0.2.201 | 2118004 | 389551210 |
| VS100247 | 21-11-2026 22:10:12 | 21-11-2026 23:32:40 | 192.0.2.201 | 1004877 | 612904335 |

**Observation:** Both sessions started after the employee's exit date. Significant outbound data transfer was recorded during both sessions. The nature and destination of the transferred data require investigation.

### 3.2 GCL-0060 — komal.salunkhe

Last authorised access date: 31 March 2025.

| Session ID | Start IST | End IST | Client IP | Bytes In | Bytes Out |
|---|---|---|---|---:|---:|
| VS100001 | 01-09-2026 19:25:14 | 01-09-2026 21:51:14 | 192.0.2.166 | 43651557 | 2083255 |
| VS100045 | 17-09-2026 10:08:19 | 17-09-2026 13:16:19 | 198.51.100.240 | 43973237 | 3106334 |
| VS100087 | 30-09-2026 14:03:56 | 30-09-2026 15:06:56 | 198.51.100.64 | 23884629 | 6861554 |
| VS100103 | 05-10-2026 13:00:12 | 05-10-2026 16:56:12 | 198.51.100.69 | 28829498 | 572750 |
| VS100105 | 05-10-2026 19:22:49 | 05-10-2026 22:10:49 | 192.0.2.172 | 54654789 | 1766145 |
| VS100113 | 07-10-2026 15:06:46 | 07-10-2026 17:39:46 | 192.0.2.46 | 71898979 | 3331589 |
| VS100117 | 08-10-2026 07:42:51 | 08-10-2026 11:07:51 | 198.51.100.143 | 5766937 | 1188500 |
| VS100123 | 09-10-2026 17:13:09 | 09-10-2026 18:10:09 | 192.0.2.109 | 20176229 | 6419594 |
| VS100165 | 22-10-2026 17:03:51 | 22-10-2026 17:13:51 | 198.51.100.66 | 2354238 | 2677225 |
| VS100168 | 24-10-2026 08:56:55 | 24-10-2026 11:39:55 | 192.0.2.145 | 47307573 | 5604619 |
| VS100186 | 02-11-2026 09:43:26 | 02-11-2026 10:48:26 | 192.0.2.40 | 66611493 | 4443310 |
| VS100193 | 05-11-2026 12:41:46 | 05-11-2026 14:24:46 | 192.0.2.39 | 85929668 | 4498213 |
| VS100214 | 11-11-2026 19:43:59 | 11-11-2026 20:12:59 | 192.0.2.138 | 9927687 | 3409001 |
| VS100230 | 15-11-2026 16:25:29 | 15-11-2026 20:24:29 | 198.51.100.104 | 7091144 | 808421 |
| VS100241 | 20-11-2026 14:18:26 | 20-11-2026 17:06:26 | 198.51.100.158 | 76416829 | 7384355 |
| VS100248 | 22-11-2026 07:59:23 | 22-11-2026 10:27:23 | 198.51.100.178 | 11002893 | 2323114 |
| VS100253 | 23-11-2026 16:15:05 | 23-11-2026 17:20:05 | 192.0.2.202 | 52758077 | 5228427 |
| VS100255 | 24-11-2026 16:34:08 | 24-11-2026 19:25:08 | 192.0.2.25 | 57036957 | 2110838 |
| VS100261 | 26-11-2026 14:46:51 | 26-11-2026 18:34:51 | 198.51.100.39 | 89316840 | 7002752 |
| VS100262 | 26-11-2026 19:49:08 | 26-11-2026 20:10:08 | 192.0.2.91 | 39436001 | 4828420 |
| VS100263 | 27-11-2026 14:29:29 | 27-11-2026 15:20:29 | 198.51.100.247 | 79650024 | 2071348 |

**Observation:** Repeated VPN activity was recorded between 1 September and 27 November 2026, despite the employee having left the organisation on 31 March 2025.

## 4. Potential Security Impact

- Unauthorised access to internal organisational resources.
- Potential exposure or transfer of confidential information.
- Possible misuse of retained account privileges.
- Failure of employee offboarding and access revocation controls.

The available evidence confirms post-exit VPN activity but does not establish data theft, malicious intent or the identity of the person operating the accounts.

## 5. Immediate Recommended Actions

1. Escalate to the security lead today as a possible incident.
2. Disable all accounts belonging to the affected former employees across Directory, VPN, Booking Console and Finance.
3. Preserve all relevant authentication, VPN and application logs.
4. Investigate the recorded sessions, client IP addresses and data transfers.
5. Identify which internal resources were accessed.
6. Review the employee offboarding process and determine why access remained enabled.
7. Do not contact the former employees.

## 6. Evidence Sources

- `hr/hr_roster.csv`
- `exports/directory_accounts.csv`
- `exports/vpn_accounts.csv`
- `exports/vpn_sessions.csv`
- `findings.csv`
- `policy/ACCESS-POLICY.md`

## 7. Conclusion

The identified post-exit VPN activity represents a critical access-control failure requiring immediate investigation and containment. All relevant evidence must be preserved until the security investigation is completed.
