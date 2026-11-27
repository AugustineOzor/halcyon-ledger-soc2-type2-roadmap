# 01 · Scenario and Scope

> **Fictional case study.** Halcyon Ledger, its people, auditors, figures and findings are invented for this portfolio. The AICPA SOC 2 framework, Trust Services Criteria and named cloud services are real.

## The company

**Halcyon Ledger, Inc.** is a B2B spend-management SaaS company based in Austin, Texas.

| Item | Detail |
|---|---|
| Product | Corporate cards, expense approvals and accounts-payable automation for mid-market finance teams |
| Customers | About 1,400 companies, mainly in the US and UK |
| Staff | 180 employees, 62 in engineering |
| Hosting | AWS (us-east-1 primary, us-west-2 recovery) |
| Key tools | Okta (SSO), Google Workspace, GitHub, Jira, Datadog, PagerDuty, CrowdStrike, Terraform, a compliance automation platform |
| Data held | Customer company details, employee names and emails, transaction records, invoice files, bank account references |

## Why SOC 2

In Q4 2024 Halcyon lost or delayed **9 enterprise deals worth about $3.1M in annual revenue** because the prospects' security teams required a SOC 2 Type II report. Security questionnaires were taking the sales engineering team about 30 hours a week.

The CEO set one goal: **a clean SOC 2 Type II report by Q1 2026.**

## Scope decisions

| Decision | Choice | Reason |
|---|---|---|
| Report type | **Type II**, preceded by a Type I | Enterprise buyers require Type II. A Type I as of 1 July 2025 gives sales something to share during the observation period |
| Trust Services Criteria | **Security** (Common Criteria), **Availability**, **Confidentiality** | Customers rely on uptime for payment runs and expect financial data to stay confidential. Processing Integrity and Privacy were deferred to year 2 |
| Observation period | **6 months**: 1 July – 31 December 2025 | Shortest period buyers accepted for a first Type II report |
| System in scope | The Halcyon Ledger production platform: web app, APIs, data stores, CI/CD pipeline and the people and processes that support it | Corporate IT is in scope only where it controls access to production |
| Subservice organisations | AWS (hosting) and Okta (identity), **carve-out method** | Both have their own SOC 2 reports. Halcyon monitors them instead of including their controls |
| Auditor | Brightline Assurance LLP (fictional CPA firm) | Chosen from 3 proposals on SaaS experience, price and fieldwork dates |

## Trust Services Criteria in scope

| Category | Criteria | Topic |
|---|---|---|
| CC1 | CC1.1 – CC1.5 | Control environment |
| CC2 | CC2.1 – CC2.3 | Communication and information |
| CC3 | CC3.1 – CC3.4 | Risk assessment |
| CC4 | CC4.1 – CC4.2 | Monitoring activities |
| CC5 | CC5.1 – CC5.3 | Control activities |
| CC6 | CC6.1 – CC6.8 | Logical and physical access |
| CC7 | CC7.1 – CC7.5 | System operations |
| CC8 | CC8.1 | Change management |
| CC9 | CC9.1 – CC9.2 | Risk mitigation |
| A1 | A1.1 – A1.3 | Availability |
| C1 | C1.1 – C1.2 | Confidentiality |

## Roadmap at a glance

| # | Phase | Dates | Output |
|---|---|---|---|
| 1 | Readiness assessment | 6 Jan – 14 Feb 2025 | [Readiness report](../01-readiness-assessment/01-readiness-assessment-report.md) |
| 2 | Identify control gaps | 17 Feb – 7 Mar 2025 | [Gap register](../02-control-gaps/01-gap-register.md) |
| 3 | Implement required controls | 10 Mar – 20 Jun 2025 | [Control matrix](../03-control-implementation/01-control-matrix.md), [policies](../03-control-implementation/02-policy-set.md), [remediation tracker](../03-control-implementation/03-remediation-tracker.md) |
| 4 | Collect operational evidence | Set up Apr – Jun 2025, then continuous | [Evidence collection plan](../04-evidence/01-evidence-collection-plan.md) |
| 5 | Run the audit period | 1 Jul – 31 Dec 2025 | [Observation period log](../05-audit-period/01-observation-period-monitoring.md) |
| 6 | Independent auditor testing | Interim Oct 2025; fieldwork 12 Jan – 6 Feb 2026 | [Auditor testing results](../06-auditor-testing/01-auditor-testing-and-exceptions.md) |
| 7 | SOC 2 report issued | 13 Mar 2026 | [Report summary](../07-report/01-soc2-report-summary.md) |

## Budget (year 1)

| Item | Cost (USD) |
|---|---|
| Auditor fees (Type I and Type II) | 62,000 |
| Compliance automation platform | 24,000 |
| Penetration test | 18,000 |
| MDM and tooling changes | 11,500 |
| Training platform | 4,500 |
| **Total external cost** | **120,000** |

Internal effort: about 1.4 full-time equivalents across GRC, platform engineering and IT for 14 months.

<!-- nav -->
---

[Home](../README.md) · [Project Plan and RACI →](02-project-plan-and-raci.md)
<!-- /nav -->
