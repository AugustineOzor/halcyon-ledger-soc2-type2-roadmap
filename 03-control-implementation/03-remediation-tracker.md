# Phase 3 · Remediation Tracker

| Field | Value |
|---|---|
| Period | 10 March – 31 October 2025 |
| Owner | GRC Lead |
| Status | **18 of 18 gaps closed** |

## Closure summary

| Severity | Gaps | Closed on time | Closed late | Open |
|---|---|---|---|---|
| Critical | 4 | 4 | 0 | 0 |
| High | 7 | 7 | 0 | 0 |
| Medium | 6 | 4 | 2 | 0 |
| Low | 1 | 1 | 0 | 0 |
| **Total** | **18** | **16** | **2** | **0** |

All Critical and High gaps were closed before the Type I date of 1 July 2025.

## Tracker

| Gap | Severity | What was done | Evidence of closure | Due | Closed | Status |
|---|---|---|---|---|---|---|
| G-01 | Medium | Steering committee chartered; first minuted meeting held; roles published | Charter, minutes of 3 Apr 2025, roles page | 4 Apr | 3 Apr | ✔ On time |
| G-02 | Medium | Training platform live; all staff assigned annual training | Completion report: 180 of 180 | 2 May | 28 Apr | ✔ On time |
| G-03 | Low | Security objective added to the review template on 20 Jun; first used in the October review cycle | Template, 3 sampled reviews | 31 Oct | 24 Oct | ✔ On time |
| G-04 | Critical | 14 policies approved and acknowledged | [Policy set](02-policy-set.md), acknowledgement report | 16 May | 16 May | ✔ On time |
| G-05 | Critical | First risk assessment: 31 risks, including 5 fraud scenarios; 9 treatment plans | Risk register, CEO approval | 30 May | 27 May | ✔ On time |
| G-06 | High | 64 vendors tiered (8 critical); AWS and Okta SOC 2 reports reviewed, complementary controls mapped | Vendor inventory, SOC report review memos | 6 Jun | 5 Jun | ✔ On time |
| G-07 | High | BC/DR plan written; first database restore test (restored in 1 h 40 min); regional failover test (RTO met at 3 h 05 min) | Restore and failover test records | 13 Jun | 12 Jun | ✔ On time |
| G-08 | High | Compliance platform connected to AWS, Okta, GitHub, MDM and HR system; deficiency log created | Platform dashboard, first deficiency log | 13 Jun | 10 Jun | ✔ On time |
| G-09 | High | 4 apps moved behind Okta; admins on phishing-resistant MFA keys | Okta app list, MFA policy screenshot | 16 May | 14 May | ✔ On time |
| G-10 | Critical | Jira access request workflow live; HR system now triggers Okta deprovisioning on termination | Workflow configuration, 3 test terminations | 30 May | 29 May | ✔ On time |
| G-11 | Critical | First access review completed; 7 contractor GitHub accounts and 23 stale AWS IAM users removed | Signed review records | 30 May | 23 May | ✔ On time |
| G-12 | High | Standing admin removed for 9 engineers; just-in-time access with approval and 4-hour expiry; manual deploy permissions removed | IAM policy diff, access request logs | 20 Jun | 18 Jun | ✔ On time |
| G-13 | Medium | 2 open rules removed; automated public-exposure check added | Terraform PR, check results | 18 Apr | 15 Apr | ✔ On time |
| G-14 | Medium | MDM enrolment reached 100%; Okta device trust enforced | MDM compliance report | 30 May | 27 Jun | ⚠ Late (28 days) |
| G-15 | Medium | Retention and deletion procedure; deletion tickets for 12 churned customers | Procedure, deletion tickets | 13 Jun | 30 Jun | ⚠ Late (17 days) |
| G-16 | Medium | Fix SLAs set; weekly vulnerability report to engineering managers | Policy POL-09, first weekly reports | 2 May | 30 Apr | ✔ On time |
| G-17 | High | Plan updated; tabletop on a leaked AWS key; incident ticket template with root cause fields | Tabletop report of 11 Jun 2025 | 13 Jun | 11 Jun | ✔ On time |
| G-18 | High | Branch protection bypass now posts to a Slack channel and opens a Jira ticket automatically; retrospective approval within 2 business days | Workflow configuration, test ticket | 30 May | 28 May | ✔ On time |

## Why two gaps were late

- **G-14 (MDM):** 20 remote sales laptops needed shipping and re-imaging. Compensating control while open: Okta blocked logins from non-enrolled devices to production-supporting apps from 30 May.
- **G-15 (data deletion):** Legal review of the retention periods in customer contracts took longer than planned.

Neither delay affected the Type I date. Both were closed before the observation period started.

## Readiness after remediation

| Rating | Feb 2025 | 30 Jun 2025 |
|---|---|---|
| In place (designed) | 16 | 42 |
| Partial | 15 | 0 |
| Missing | 11 | 0 |

CTL-06 was designed by 30 June but, as an annual control, first operated in the October review cycle.

The auditor's Type I walkthroughs on 1–3 July 2025 confirmed the design of all controls. The Type I report was issued on **15 August 2025** with an unqualified opinion.

<!-- nav -->
---

[← Policy Set](02-policy-set.md) · [Home](../README.md) · [Evidence Collection Plan →](../04-evidence/01-evidence-collection-plan.md)
<!-- /nav -->
