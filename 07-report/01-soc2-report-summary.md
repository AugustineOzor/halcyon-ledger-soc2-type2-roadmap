# Phase 7 · SOC 2 Type II Report Issued

| Field | Value |
|---|---|
| Report | SOC 2 Type II: Report on Halcyon Ledger's Description of its Spend Management Platform and the Suitability of Design and Operating Effectiveness of its Controls Relevant to Security, Availability and Confidentiality |
| Period | 1 July – 31 December 2025 |
| Report date | 13 March 2026 |
| Auditor | Brightline Assurance LLP (fictional) |
| Opinion | **Unqualified** |
| Distribution | Restricted to customers, prospects under NDA and their auditors |

## Structure of the report

| Section | Content | Prepared by |
|---|---|---|
| 1 · Independent service auditor's report | The opinion: the description is fairly presented, and controls were suitably designed and operated effectively throughout the period to meet the service commitments and system requirements | Auditor |
| 2 · Management's assertion | Signed by the CEO and CISO, confirming the description and the controls | Halcyon |
| 3 · System description | Services, infrastructure, software, people, data, processes, principal service commitments, subservice organisations, complementary controls | Halcyon (reviewed by auditor) |
| 4 · Criteria, controls, tests and results | Each criterion, the 42 controls, the auditor's tests and results, including the 3 exceptions and management responses | Auditor, with management responses from Halcyon |
| 5 · Other information | Additional management information, not covered by the opinion | Halcyon |

## Principal service commitments (from Section 3)

| Commitment | Source |
|---|---|
| 99.9% monthly uptime for the web app and API | Master Services Agreement |
| Customer data encrypted at rest and in transit | MSA, security page |
| Customer notified within 72 hours of a confirmed security breach affecting their data | MSA, Data Processing Addendum |
| Customer data deleted within 90 days of contract end | Data Processing Addendum |
| Access to customer data limited to authorised personnel with a business need | MSA |

## Subservice organisations (carve-out method)

| Subservice organisation | Service | Complementary subservice organisation controls (CSOCs) Halcyon relies on |
|---|---|---|
| Amazon Web Services | Hosting, storage, backups, physical security | Physical access to data centres, environmental controls, hardware disposal, hypervisor security |
| Okta | Identity, SSO and MFA | Availability and integrity of the authentication service, security of Okta's own infrastructure |

Halcyon monitors both by reviewing their SOC 2 reports every year (CTL-11, CTL-25).

## Complementary user entity controls (CUECs)

Controls Halcyon's **customers** must operate for the criteria to be met. Customers' own auditors use this list.

| # | Customer responsibility |
|---|---|
| 1 | Enable SSO or MFA for their users of the Halcyon app |
| 2 | Grant Halcyon admin roles only to authorised staff and review them regularly |
| 3 | Remove leavers from their Halcyon account promptly |
| 4 | Review approval workflows and payment limits configured in their account |
| 5 | Protect API keys issued to them and rotate them if exposed |
| 6 | Tell Halcyon promptly about suspected unauthorised use of their account |

## Exceptions disclosed (Section 4)

| Control | Exception |
|---|---|
| CTL-18 | 2 of 25 leavers removed after more than 24 hours |
| CTL-19 | 1 of 2 quarterly access reviews completed late |
| CTL-35 | 1 of 6 emergency changes approved late |

Full detail and management responses are in the [auditor testing results](../06-auditor-testing/01-auditor-testing-and-exceptions.md).

## Business outcome

| Measure | Before | After (Q2 2026) |
|---|---|---|
| Enterprise deals blocked by missing SOC 2 | 9 (about $3.1M annual revenue) | 0. 7 of the 9 closed |
| Sales engineering time on security questionnaires | About 30 hours a week | About 8 hours a week, using the report and trust page |
| Average security review time in enterprise deals | 6 weeks | 2 weeks |

## Sharing the report

- Shared through the trust page after the prospect accepts an NDA.
- A **bridge letter** (management's letter covering the gap between the end of the period and today) is provided with the report until the next report is issued.
- Customers' questions about exceptions are answered with the management responses, not new explanations.

<!-- nav -->
---

[← Independent Auditor Testing](../06-auditor-testing/01-auditor-testing-and-exceptions.md) · [Home](../README.md) · [Continuous Compliance and Lessons Learned →](02-continuous-compliance-and-lessons.md)
<!-- /nav -->
