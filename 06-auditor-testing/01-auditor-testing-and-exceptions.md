# Phase 6 · Independent Auditor Testing

| Field | Value |
|---|---|
| Auditor | Brightline Assurance LLP (fictional) |
| Standard | AICPA attestation standards (AT-C 105 and AT-C 205), SOC 2 guide |
| Interim testing | 20–24 October 2025 (July–September sample) |
| Final fieldwork | 12 January – 6 February 2026 |
| Halcyon lead | GRC Lead |

## 1. How the auditor tested

For each control the auditor used one or more of four methods:

| Method | Example |
|---|---|
| **Inquiry** | Asked the IT Manager how leavers are removed |
| **Observation** | Watched an engineer request just-in-time production access |
| **Inspection** | Examined approval records on sampled pull requests |
| **Re-performance** | Re-ran the Q4 access review export and compared it with the signed review |

Inquiry alone is never enough for a Type II report. Every control was tested by inspection or re-performance as well.

## 2. Sample sizes

The auditor's sampling guide, by how often a control runs:

| Control frequency | Sample |
|---|---|
| Annual | 1 |
| Quarterly | 2 (both quarters in a 6-month period) |
| Monthly | 2 |
| Weekly | 5 |
| Daily | 25 |
| Many times a day or per event | 25 to 40, depending on population |

| Population | Total | Sampled |
|---|---|---|
| New hires | 44 | 25 |
| Terminations | 31 | 25 |
| Access requests | 412 | 25 |
| Just-in-time production access | 638 | 25 |
| Merged pull requests | 1,846 | 40 |
| Emergency changes | 6 | 6 (all) |
| Daily backups | 184 | 25 |
| Weekly vulnerability scans | 26 | 5 |
| Security incidents | 2 | 2 (all) |
| Deletion requests | 19 | 10 |

## 3. Results

| Result | Controls |
|---|---|
| Tested, no exceptions | 39 |
| Tested, exception noted | 3 |
| **Total tested** | **42** |

### Exceptions

| # | Control | Criteria | Exception noted by the auditor | Management response |
|---|---|---|---|---|
| 1 | CTL-18 Access removed within 24 hours of termination | CC6.2, CC6.3 | For 2 of 25 terminations sampled, Okta access was removed after 31 hours and 52 hours. Neither user logged in after their termination date | An integration failure between the HR system and Okta delayed deprovisioning for 2 days in September 2025. Management found this through internal testing, added an alert on sync failure on 14 October 2025, and confirmed no further late removals in Q4 |
| 2 | CTL-19 Quarterly user access reviews | CC6.2, CC6.3 | For 1 of 2 quarters, the access review was completed 19 days after quarter end | The Q3 review was completed late because the reviewer was on leave and no backup was assigned. Review dates are now calendar-tracked with a named backup and escalation to the CTO. The Q4 review was completed on time |
| 3 | CTL-35 Emergency changes approved retrospectively within 2 business days | CC8.1 | For 1 of 6 emergency changes, retrospective approval was obtained 75 days after the change (on 22 November 2025) | The change on 8 September 2025 fixed a payment outage. The approval ticket was not linked to the change. A reminder now escalates to the Head of Engineering if approval is not recorded within 2 business days. A review of the change confirmed it was appropriate |

### Why these exceptions did not lead to a qualified opinion

The auditor considered whether each exception meant a criterion was not met. In each case:

- the deviation rate was low (2 of 25, 1 of 2, 1 of 6),
- other controls reduced the risk: MFA and device trust limited what a leaver could do (CTL-16, CTL-24); just-in-time access limited standing privileges (CTL-20); peer review, CI and logging still covered the emergency change (CTL-27, CTL-33),
- management had already found and fixed the root causes.

So the criteria were still met, and the exceptions are disclosed in Section 4 of the report.

## 4. Requests during fieldwork

| Measure | Result |
|---|---|
| PBC requests | 131 |
| Answered on day one from the evidence store | 118 (90%) |
| Follow-up requests | 27 |
| Average time to answer a follow-up | 1.4 business days |
| Fieldwork finished | On schedule, 6 February 2026 |

## 5. Lessons from fieldwork

1. **Populations matter.** The auditor rejected the first termination list because it came from Okta, not the HR system. The population must come from the system that records the event (HR for leavers), not the system being tested.
2. **Screenshots need context.** 9 screenshots were sent back because they did not show the date or the system's URL.
3. **Internal testing paid off.** All 3 exceptions had already been found by Halcyon, so the management responses were ready, with evidence of the fix.

<!-- nav -->
---

[← Running the Audit Period](../05-audit-period/01-observation-period-monitoring.md) · [Home](../README.md) · [SOC 2 Type II Report Issued →](../07-report/01-soc2-report-summary.md)
<!-- /nav -->
