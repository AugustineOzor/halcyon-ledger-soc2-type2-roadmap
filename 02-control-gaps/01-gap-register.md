# Phase 2 · Control Gap Register

| Field | Value |
|---|---|
| Prepared | 17 February – 7 March 2025 |
| Owner | GRC Lead |
| Approved | Security Steering Committee, 7 March 2025 |
| Source | [Readiness assessment](../01-readiness-assessment/01-readiness-assessment-report.md) |

The 26 Partial and Missing controls were grouped into **18 gaps**, because one fix often closes several controls.

## Severity

| Severity | Meaning | Must close by |
|---|---|---|
| **Critical** | Would almost certainly cause a qualified opinion or a criterion not met | Before Type I date (1 Jul 2025) |
| **High** | Would likely cause an exception in Type II testing | Before Type I date |
| **Medium** | Weakens evidence or consistency; possible exception | Before 30 Jun 2025 |
| **Low** | Good practice; unlikely to cause an exception | During observation period |

## Summary

| Severity | Gaps |
|---|---|
| Critical | 4 |
| High | 7 |
| Medium | 6 |
| Low | 1 |
| **Total** | **18** |

## Register

| Gap | Controls | Criteria | Gap description | Severity | Fix | Owner | Due |
|---|---|---|---|---|---|---|---|
| G-01 | CTL-01, CTL-03 | CC1.2, CC1.3 | No steering committee charter or minutes; security roles not documented | Medium | Charter the Security Steering Committee, minute every meeting, publish roles and responsibilities | CISO | 4 Apr 2025 |
| G-02 | CTL-05 | CC1.4, CC2.2 | Security training at hire only, no annual refresh or completion tracking | Medium | Training platform with assignment at hire and every year; completion reports | IT Manager | 2 May 2025 |
| G-03 | CTL-06 | CC1.5 | Security responsibilities not part of performance reviews | Low | Add security objective to review template; managers confirm policy compliance | Head of People | 31 Oct 2025 |
| G-04 | CTL-07, CTL-41 | CC5.3, CC2.2, C1.1 | No approved policy set; no data classification | **Critical** | Write, approve and publish 14 policies; staff acknowledge in the HR system | GRC Lead | 16 May 2025 |
| G-05 | CTL-10 | CC3.1–CC3.4, CC5.1 | No risk assessment, including fraud risk | **Critical** | Annual risk assessment with risk register, fraud scenarios and treatment plans | CISO | 30 May 2025 |
| G-06 | CTL-11 | CC9.2 | Vendors onboarded with no security review; SOC reports of AWS and Okta never reviewed | High | Vendor risk procedure; tier vendors; review SOC reports and complementary controls annually | GRC Lead | 6 Jun 2025 |
| G-07 | CTL-12, CTL-39, CTL-40 | CC9.1, A1.2, A1.3 | Business continuity and DR plans untested; backups never restored | High | Write BC/DR plan, quarterly restore test, annual regional failover test | Head of Platform | 13 Jun 2025 |
| G-08 | CTL-13, CTL-14 | CC4.1, CC4.2, CC2.1 | No internal monitoring of controls; deficiencies not tracked | High | Compliance platform continuous checks; quarterly control self-review; deficiency log reported to steering committee | GRC Lead | 13 Jun 2025 |
| G-09 | CTL-16 | CC6.1, CC5.2 | 4 production-related apps not behind Okta SSO and MFA | High | Move the 4 apps to SSO, enforce phishing-resistant MFA for admins | IT Manager | 16 May 2025 |
| G-10 | CTL-17, CTL-18 | CC6.2, CC6.3 | Access requested by Slack; leavers removed when IT notices | **Critical** | Access request form in Jira with manager approval; HR system triggers Okta deprovisioning on termination; 24-hour SLA | IT Manager | 30 May 2025 |
| G-11 | CTL-19 | CC6.2, CC6.3 | User access never reviewed; 7 former contractors still in GitHub | **Critical** | Quarterly access reviews for AWS, GitHub, production database and admin consoles; remove the 7 accounts now | Head of Platform | 30 May 2025 |
| G-12 | CTL-20, CTL-34 | CC6.3, CC8.1 | 9 engineers with standing production admin rights; occasional manual deploys | High | Just-in-time production access with approval and 4-hour expiry; block manual deploys | Head of Platform | 20 Jun 2025 |
| G-13 | CTL-23 | CC6.6 | Security group rules not reviewed; 2 rules open to 0.0.0.0/0 on non-web ports | Medium | Remove open rules; quarterly network review; automated check for public exposure | Head of Platform | 18 Apr 2025 |
| G-14 | CTL-24 | CC6.8 | 11% of laptops not in MDM; disk encryption not verified | Medium | Enrol all laptops; block Okta login from non-compliant devices | IT Manager | 30 May 2025 |
| G-15 | CTL-26 | CC6.5, C1.2 | No procedure for deleting customer data after contract end | Medium | Data retention and deletion procedure with deletion tickets and evidence | Head of Platform | 13 Jun 2025 |
| G-16 | CTL-28 | CC7.1 | Vulnerability scans run but no fix deadlines | Medium | Severity-based SLAs (Critical 7 days, High 30, Medium 90); weekly tracking | Security Engineer | 2 May 2025 |
| G-17 | CTL-29, CTL-30 | CC7.3–CC7.5 | Incident response plan never tested; no post-incident reviews | High | Update plan, tabletop exercise, incident tickets with root cause and lessons learned | CISO | 13 Jun 2025 |
| G-18 | CTL-35 | CC8.1 | Hotfixes merged by admin bypass with no approval record | High | Emergency change procedure: bypass logged automatically, retrospective approval within 2 business days | Head of Engineering | 30 May 2025 |

## Gaps by owner

| Owner | Gaps |
|---|---|
| GRC Lead | G-04, G-06, G-08 |
| CISO | G-01, G-05, G-17 |
| IT Manager | G-02, G-09, G-10, G-14 |
| Head of Platform | G-07, G-11, G-12, G-13, G-15 |
| Head of People | G-03 |
| Security Engineer | G-16 |
| Head of Engineering | G-18 |

<!-- nav -->
---

[← Readiness Assessment Report](../01-readiness-assessment/01-readiness-assessment-report.md) · [Home](../README.md) · [Control Matrix →](../03-control-implementation/01-control-matrix.md)
<!-- /nav -->
