# Quarterly User Access Review Report

**Organisation:** Ghatpath Coaches  
**Review Date:** 30 November 2026  
**Tool Used:** Microsoft Excel

## 1. Objective

To identify accounts belonging to former employees and expired contractors that still have enabled access, and detect login activity after their authorised access has ended.

## 2. Scope

The review was conducted using the following files:

- `hr_roster.csv`
- `contractors.csv`
- `directory_accounts.csv`
- `vpn_accounts.csv`
- `ACCESS-POLICY.md`

The investigation covers policy rules AR-1, AR-2 and AR-3 within the reviewed systems.

## 3. Methodology

- Identified former employees using their current employment records and exit dates.
- Identified contractors whose access end date was before the review date.
- Matched accounts using employee IDs, contractor IDs, emails, unique names and usernames.
- Verified unmatched records manually.
- Checked enabled account status across Directory and VPN.
- Converted Directory login timestamps from UTC to IST.
- Compared login activity with the last permitted access date.
- Recorded violations, evidence, severity and recommended actions in `findings.csv`.

## 4. Findings

| Rule | Finding Type | Directory | VPN | Total |
|---|---|---:|---:|---:|
| AR-1 | LEAVER_ENABLED | 3 | 4 | 7 |
| AR-2 | POST_EXIT_ACTIVITY | 2 | Not reviewed | 2 |
| AR-3 | CONTRACTOR_EXPIRED | 1 | 1 | 2 |
| **Total identified** | | **6** | **5** | **11** |

**Severity:** 2 Critical and 9 High findings.

## 5. Major Security Risks

- Former employees and expired contractors still have enabled accounts.
- Two former-employee Directory accounts show post-exit activity.
- Two former employees retain admin-group VPN access.
- Some Directory accounts are disabled while their corresponding VPN accounts remain enabled.

These findings indicate weaknesses in employee offboarding and access revocation across systems.

## 6. Data Quality Challenges

- Missing employee IDs.
- Inconsistent name formats.
- Different account identifiers across systems.
- Mixed date formats and time zones.

These were addressed through identity matching, manual verification and date normalization.

## 7. Recommended Actions

**AR-1:** Disable within 1 working day.

**AR-2:** Escalate to the security lead today as a possible incident. Disable all of the person's accounts. Keep all logs. Do not contact the former employee.

**AR-3:** Disable within 1 working day and tell the sponsor.

## 8. Limitations

The current review is limited to Directory and VPN account access and former-employee Directory login activity. VPN sessions, contractor post-expiry activity, Booking Console, Finance and the remaining access policy rules have not been fully reviewed.

## 9. Conclusion

The review identified 11 security findings across the investigated systems. Immediate action is required for post-exit activity, followed by the removal of unauthorised employee and contractor access. Regular access reviews and consistent offboarding procedures can help prevent similar violations.