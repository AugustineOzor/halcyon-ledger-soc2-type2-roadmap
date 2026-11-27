# Phase 5 · Running the Audit Period

| Field | Value |
|---|---|
| Observation period | 1 July – 31 December 2025 (6 months, 184 days) |
| Owner | GRC Lead |
| Purpose | Operate every control consistently and find problems before the auditor does |

## Why the period length matters

A SOC 2 Type II report tests whether controls **operated effectively over a period**, typically 3 to 12 months. Halcyon chose 6 months for its first report because enterprise buyers accepted it and it delivered a report within the CEO's Q1 2026 deadline. Future reports will cover 12 months (1 January – 31 December).

## Control calendar

| Frequency | Controls | What happens |
|---|---|---|
| Continuous | CTL-13, CTL-16, CTL-21, CTL-22, CTL-23 (also reviewed quarterly), CTL-24, CTL-27, CTL-31, CTL-37 | Compliance platform checks run hourly; failures open tickets |
| Per event | CTL-04, CTL-17, CTL-18, CTL-20, CTL-26, CTL-30, CTL-32 to CTL-36, CTL-42 | Evidence created as each hire, leaver, request or change happens |
| Daily | CTL-38 | Backup job and cross-region copy |
| Weekly | CTL-28 | Vulnerability scan and SLA report |
| Quarterly | CTL-01, CTL-09, CTL-14, CTL-19, CTL-39 | Q3: July–September. Q4: October–December |
| Annual (inside the period) | CTL-02, CTL-03, CTL-05, CTL-06, CTL-07, CTL-08, CTL-10, CTL-11, CTL-12, CTL-15, CTL-25, CTL-29, CTL-40, CTL-41 | Scheduled across August to November |

## Annual controls schedule

| Control | Activity | Date |
|---|---|---|
| CTL-15 | Penetration test (0 Critical, 2 High, 7 Medium findings; Highs fixed in 11 days) | 18–29 Aug 2025 |
| CTL-29 | Incident response tabletop: ransomware in a vendor | 17 Sep 2025 |
| CTL-40 | Regional failover test (RTO 2 h 41 min, target 4 h) | 4 Oct 2025 |
| CTL-06 | Performance reviews with security objective | October 2025 |
| CTL-10 | Annual risk assessment refresh | 12 Nov 2025 |
| CTL-02, CTL-05, CTL-07 | Annual Code of Conduct, training and policy acknowledgement campaign | 3–28 Nov 2025 |
| CTL-11, CTL-25 | Critical vendor reviews, including AWS and Okta SOC 2 reports | November 2025 |

## Internal pre-testing

GRC tested a sample of controls at the end of each quarter using the auditor's sampling approach, so problems could be fixed during the period.

| Quarter | Controls tested | Issues found | Detail | Fix |
|---|---|---|---|---|
| Q3 (tested 1–10 Oct) | 20 | 3 | **1.** 1 of 10 sampled leavers had Okta access removed after 31 hours (CTL-18). **2.** 6 laptops fell out of MDM compliance after an OS update (CTL-24). **3.** The Q3 access review had not been completed by quarter end (CTL-19); it was signed off on 19 Oct, 19 days late | **1.** Root cause: HR system to Okta sync failed for 2 days; alert added on sync failure (14 Oct). **2.** Devices patched in 3 days; automatic Okta block confirmed working. **3.** Review deadline moved into calendar with escalation to CTO |
| Q4 (tested 5–14 Jan 2026) | 22 | 0 | – | – |

## Deficiency log (CTL-14)

| Ref | Date found | Control | Description | Severity | Status | Reported to steering committee |
|---|---|---|---|---|---|---|
| D-01 | 3 Oct 2025 | CTL-18 | Leaver access removed late because of sync failure | Medium | Fixed 14 Oct | Q3 meeting, 16 Oct |
| D-02 | 6 Oct 2025 | CTL-24 | 6 non-compliant laptops after OS update | Low | Fixed 9 Oct | Q3 meeting, 16 Oct |
| D-03 | 7 Oct 2025 | CTL-19 | Q3 access review not completed by quarter end | Medium | Review signed off 19 Oct; process fixed 15 Oct | Q3 meeting, 16 Oct |
| D-04 | 21 Nov 2025 | CTL-32 | Emergency change on 8 Sep merged with an admin bypass that was not linked to a retrospective approval ticket | Medium | Ticket linked late; reminder automation added | Q4 meeting, 15 Jan 2026 |

**Key point:** finding a problem internally does not remove it from the audit. The auditor still tests the whole period. But it lets management fix the root cause early and show that monitoring (CC4) works.

## Security incidents during the period

| Ref | Date | Summary | Severity | Customer impact |
|---|---|---|---|---|
| INC-2025-07 | 22 Aug 2025 | Credential-stuffing attempt against the login page; blocked by WAF rate limits and MFA | Low | None |
| INC-2025-11 | 3 Nov 2025 | Developer pushed an AWS access key to a private repository; detected by secret scanning in 4 minutes, key revoked in 19 minutes | Medium | None |

Both incidents have tickets with root cause analysis and lessons learned (CTL-30).

## Month-by-month status

| Month | Evidence complete | Open deficiencies |
|---|---|---|
| Jul | 100% | 0 |
| Aug | 100% | 0 |
| Sep | 98% (Q3 access review late) | 0 |
| Oct | 100% | 3 (D-01 to D-03, all closed by 19 Oct) |
| Nov | 100% | 1 (D-04) |
| Dec | 100% | 0 |

<!-- nav -->
---

[← Evidence Collection Plan](../04-evidence/01-evidence-collection-plan.md) · [Home](../README.md) · [Independent Auditor Testing →](../06-auditor-testing/01-auditor-testing-and-exceptions.md)
<!-- /nav -->
