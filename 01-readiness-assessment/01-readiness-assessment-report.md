# Phase 1 · Readiness Assessment Report

| Field | Value |
|---|---|
| Period of fieldwork | 6 January – 14 February 2025 |
| Prepared by | GRC Lead |
| Accepted by | CISO, 14 February 2025 |
| Criteria | 2017 Trust Services Criteria (with revised points of focus, 2022): Security, Availability, Confidentiality |

## 1. Objective

Find out how far Halcyon Ledger is from passing a SOC 2 Type II audit, before paying an auditor to test it.

## 2. Method

| Step | What was done |
|---|---|
| Define target controls | Built a set of **42 target controls** covering every criterion in scope, based on the TSC points of focus and what auditors typically test at a SaaS company |
| Interviews | 14 interviews with control owners (CISO, Platform, IT, People, Legal, Engineering managers, Support) |
| Document review | 23 existing documents: policies, runbooks, onboarding checklists, vendor contracts |
| Technical review | AWS configuration (IAM, S3, RDS, security groups, CloudTrail), Okta, GitHub branch protection, MDM console, Datadog alerts |
| Walkthroughs | Traced 1 new hire, 1 leaver, 3 code changes and 1 security alert end to end |
| Rating | Each control rated **In place**, **Partial** or **Missing** |

**Rating definitions**

| Rating | Meaning |
|---|---|
| In place | Designed properly, operating consistently and producing evidence an auditor could test |
| Partial | Exists, but not documented, not consistent or leaves no evidence |
| Missing | Does not exist |

## 3. Overall result

| Rating | Controls | Share |
|---|---|---|
| In place | 16 | 38% |
| Partial | 15 | 36% |
| Missing | 11 | 26% |
| **Total** | **42** | 100% |

**Conclusion:** Halcyon has strong engineering controls (encryption, infrastructure as code, peer-reviewed changes, logging) but weak governance and people controls. **It was not ready for an audit.** About 4 months of remediation was needed before the observation period could start.

## 4. Results by criteria area

| Area | Controls | In place | Partial | Missing | Readiness |
|---|---|---|---|---|---|
| CC1–CC2 Control environment and communication | 9 | 4 | 3 | 2 | 🟠 |
| CC3 and CC9 Risk assessment and mitigation | 3 | 0 | 2 | 1 | 🔴 |
| CC4 Monitoring | 3 | 1 | 0 | 2 | 🔴 |
| CC6 Logical and physical access | 11 | 3 | 7 | 1 | 🟠 |
| CC7 System operations | 5 | 2 | 2 | 1 | 🟠 |
| CC8 Change management | 5 | 3 | 1 | 1 | 🟢 |
| A1 Availability | 4 | 2 | 0 | 2 | 🟠 |
| C1 Confidentiality | 2 | 1 | 0 | 1 | 🟠 |
| **Total** | **42** | **16** | **15** | **11** | |

*Controls are counted once, in the area of their main criterion. The full mapping is in the [control matrix](../03-control-implementation/01-control-matrix.md).*

## 5. Key observations

### Strengths

1. **Infrastructure as code.** All AWS resources are built with Terraform from a reviewed repository, which gives strong change and configuration evidence.
2. **Peer-reviewed code changes.** GitHub branch protection requires one approval and passing CI on the main branch.
3. **Encryption.** Databases, S3 buckets and backups are encrypted with AWS KMS. TLS 1.2 or higher everywhere.
4. **Logging.** CloudTrail, GuardDuty and application logs flow to Datadog with paging through PagerDuty.

### Weaknesses

1. **No approved policy set.** Policies existed as drafts in a wiki, never approved or acknowledged by staff.
2. **No risk assessment.** No documented risk assessment had ever been performed, so CC3 could not be met.
3. **Access reviews never done.** Nobody had reviewed who had access to production, AWS or GitHub. 7 former contractors still had GitHub access.
4. **Leaver process depends on email.** IT learns about terminations from a Slack message, with no timing check.
5. **Backups never restored.** Daily backups existed but no restore had ever been tested.
6. **Incident response untested.** A plan existed but had never been exercised, and no post-incident reviews were recorded.
7. **Endpoint coverage incomplete.** 11% of laptops were not enrolled in MDM.

## 6. Walkthrough findings

| Walkthrough | Result |
|---|---|
| New hire (engineer) | Background check ✔, NDA ✔, security training ✘ (not assigned), access granted from a Slack request ✘ |
| Leaver (sales) | Okta disabled after 3 days ✘, Google account still active after 9 days ✘ |
| Code change (feature) | PR, approval, CI and pipeline deploy ✔ |
| Code change (hotfix) | Merged by an admin bypassing branch protection, no record of approval ✘ |
| Code change (Terraform) | PR, approval, plan reviewed, applied by pipeline ✔ |
| Security alert (GuardDuty) | Paged on-call ✔, investigated ✔, no ticket or closure record ✘ |

## 7. Recommendation

Proceed to Phase 2. Fix the 26 Partial and Missing controls before starting the observation period on **1 July 2025**. Issue a **Type I report as of 1 July 2025** to support sales while the Type II period runs.

<!-- nav -->
---

[← Project Plan and RACI](../00-programme/02-project-plan-and-raci.md) · [Home](../README.md) · [Control Gap Register →](../02-control-gaps/01-gap-register.md)
<!-- /nav -->
