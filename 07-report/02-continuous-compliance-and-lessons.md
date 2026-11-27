# After the Report · Continuous Compliance and Lessons Learned

## Year 2 plan

| Item | Plan |
|---|---|
| Next period | 1 January – 31 December 2026 (12 months). Report expected March 2027 |
| Criteria | Add **Processing Integrity** (PI1) for payment and invoice processing |
| New controls | Input validation, payment file reconciliation, processing error monitoring (about 6 new controls) |
| Exceptions | Retest CTL-18, CTL-19 and CTL-35 internally every quarter |
| Automation | Move CTL-19 access reviews into the compliance platform so reviewers certify in the tool |
| Other frameworks | Map the 42 controls to ISO/IEC 27001:2022 Annex A for a certification decision in Q4 2026. About 70% of Annex A is already covered |

## Operating rhythm

| Frequency | Activity | Owner |
|---|---|---|
| Continuous | Compliance platform checks and alerts | GRC Lead |
| Monthly | Evidence completeness check | GRC Lead |
| Quarterly | Internal pre-testing, access reviews, steering committee | GRC Lead, control owners |
| Annually | Risk assessment, policy review, pen test, DR test, vendor reviews, training | Control owners |
| On change | New system or vendor: assess scope impact before go-live | GRC Lead, Platform |

## Maturity

| Area | Feb 2025 | Mar 2026 |
|---|---|---|
| Governance and policies | Ad hoc | Defined and approved |
| Risk management | None | Annual, with fraud scenarios |
| Access management | Manual, untracked | Automated provisioning, quarterly reviews |
| Change management | Strong but bypassable | Strong with logged emergency path |
| Monitoring | None | Continuous checks plus quarterly self-review |
| Resilience | Untested | Quarterly restore, annual failover |

## Lessons learned

1. **Readiness first saves money.** The readiness assessment found 26 control weaknesses. Fixing them before the auditor arrived avoided a qualified opinion and a second, costly audit.
2. **Write policies you can keep.** Every "must" in a policy is something the auditor will test. Changing access reviews from monthly to quarterly before approval avoided an exception for every month the team could not keep up.
3. **Automate evidence early.** 24 controls collected evidence automatically from day one of the period, and 90% of auditor requests were answered on the first day of fieldwork.
4. **Test yourself every quarter.** Internal pre-testing found all three issues the auditor later reported, which meant the root causes were fixed and the management responses were ready.
5. **Integrations are controls too.** The worst exception came from a silent failure in the HR-to-Okta sync. Any automation a control depends on needs its own failure alert.
6. **Exceptions are normal.** A clean opinion with a few well-explained exceptions is common for a first Type II report. Buyers cared more about the fixes than the exceptions.

<!-- nav -->
---

[← SOC 2 Type II Report Issued](01-soc2-report-summary.md) · [Home](../README.md)
<!-- /nav -->
