<p align="center">
  <img src="assets/halcyon-ledger-soc2-banner.jpg" alt="Halcyon Ledger: SOC 2 Type II implementation roadmap" width="100%">
</p>

# Halcyon Ledger · SOC 2 Type II Implementation Roadmap

An end-to-end SOC 2 Type II programme for a fictional B2B fintech SaaS company, taken from first readiness assessment to an issued report in 14 months. It follows the seven stages a real SOC 2 project goes through, with the working documents a GRC lead produces at each stage.

![AICPA SOC 2](https://img.shields.io/badge/AICPA-SOC%202%20Type%20II-1f3a5f)
![TSC](https://img.shields.io/badge/TSC-Security%20%C2%B7%20Availability%20%C2%B7%20Confidentiality-2d6a4f)
![Controls](https://img.shields.io/badge/Controls-42-6b4f1d)
![Opinion](https://img.shields.io/badge/Opinion-Unqualified-2d6a4f)
![AWS](https://img.shields.io/badge/Cloud-AWS-444)

> **Fictional case study.** Halcyon Ledger, its staff, auditor (Brightline Assurance LLP), figures and findings are invented. The AICPA SOC 2 framework, the 2017 Trust Services Criteria and the named cloud services are real. This repository is not an actual SOC 2 report.

---

## The problem

Halcyon Ledger lost or delayed **9 enterprise deals worth about $3.1M in annual revenue** because buyers required a SOC 2 Type II report. Its engineering controls were strong, but it had no approved policies, no risk assessment, no access reviews and untested backups.

## The roadmap

| # | Stage | Dates | Key result |
|---|---|---|---|
| 1 | [Perform readiness assessment](01-readiness-assessment/01-readiness-assessment-report.md) | Jan – Feb 2025 | 42 target controls assessed: 16 in place, 15 partial, 11 missing |
| 2 | [Identify control gaps](02-control-gaps/01-gap-register.md) | Feb – Mar 2025 | 18 gaps: 4 Critical, 7 High, 6 Medium, 1 Low |
| 3 | [Implement required controls](03-control-implementation/01-control-matrix.md) | Mar – Jun 2025 | 14 policies approved, all 18 gaps closed, Type I issued 15 Aug 2025 |
| 4 | [Collect operational evidence](04-evidence/01-evidence-collection-plan.md) | From Jul 2025 | 24 of 42 controls collect evidence automatically |
| 5 | [Run the audit period](05-audit-period/01-observation-period-monitoring.md) | 1 Jul – 31 Dec 2025 | 6-month observation period with quarterly internal pre-testing |
| 6 | [Independent auditor testing](06-auditor-testing/01-auditor-testing-and-exceptions.md) | Oct 2025, Jan – Feb 2026 | 42 controls tested: 39 with no exceptions, 3 with exceptions |
| 7 | [SOC 2 report issuance](07-report/01-soc2-report-summary.md) | 13 Mar 2026 | Unqualified opinion; 7 of 9 blocked deals closed |

## Repository structure

| Folder | Documents |
|---|---|
| `00-programme` | [Scenario and scope](00-programme/01-scenario-and-scope.md) · [Project plan and RACI](00-programme/02-project-plan-and-raci.md) |
| `01-readiness-assessment` | [Readiness assessment report](01-readiness-assessment/01-readiness-assessment-report.md) |
| `02-control-gaps` | [Gap register](02-control-gaps/01-gap-register.md) |
| `03-control-implementation` | [Control matrix](03-control-implementation/01-control-matrix.md) · [Policy set](03-control-implementation/02-policy-set.md) · [Remediation tracker](03-control-implementation/03-remediation-tracker.md) |
| `04-evidence` | [Evidence collection plan](04-evidence/01-evidence-collection-plan.md) |
| `05-audit-period` | [Observation period monitoring](05-audit-period/01-observation-period-monitoring.md) |
| `06-auditor-testing` | [Auditor testing and exceptions](06-auditor-testing/01-auditor-testing-and-exceptions.md) |
| `07-report` | [SOC 2 report summary](07-report/01-soc2-report-summary.md) · [Continuous compliance and lessons learned](07-report/02-continuous-compliance-and-lessons.md) |

**Start here:** the [scenario](00-programme/01-scenario-and-scope.md), then follow the "next" link at the bottom of each document.

## How the pieces connect

```
Readiness (42 controls rated) ─► Gaps (G-01…G-18) ─► Controls (CTL-01…CTL-42) + Policies (POL-01…POL-14)
        ─► Evidence plan ─► Observation period (deficiencies D-01…D-04) ─► Auditor tests (3 exceptions) ─► Report
```

The same IDs are used in every document, so each exception in the report can be traced back to its control, gap and readiness finding.

## Scope at a glance

| Item | Choice |
|---|---|
| Report | SOC 2 Type II (Type I as of 1 July 2025 first) |
| Criteria | Security (CC1–CC9), Availability (A1), Confidentiality (C1) |
| Period | 1 July – 31 December 2025 |
| Subservice organisations | AWS and Okta, carve-out method |
| Stack | AWS, Okta, Google Workspace, GitHub, Terraform, Datadog, PagerDuty, CrowdStrike |

## Skills demonstrated

- SOC 2 scoping: report type, Trust Services Criteria, system boundary, subservice organisations
- Readiness assessment and gap analysis against the 2017 Trust Services Criteria
- Control design and mapping to every criterion in scope
- Policy writing that matches how the company actually operates
- Evidence automation and population management for audit sampling
- Running an observation period with internal pre-testing and deficiency tracking
- Auditor liaison, PBC management and management responses to exceptions
- Reading and explaining a SOC 2 report: opinion, system description, CUECs, CSOCs and exceptions

## Author

**Augustine Ozor** · AI Governance and GRC
[LinkedIn](https://www.linkedin.com/in/augustinetettehozor/) · [Portfolio](https://augustineozor.github.io)
