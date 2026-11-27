# Phase 4 · Evidence Collection Plan

| Field | Value |
|---|---|
| Set up | April – June 2025 |
| Live from | 1 July 2025 (start of the observation period) |
| Owner | GRC Lead |
| Evidence store | Compliance automation platform, with a folder per control and month |

## Principles

1. **Collect as you go, not at audit time.** Every control produces evidence on its own schedule. Nobody recreates evidence later.
2. **Automate where the system already knows.** 24 of 42 controls send evidence to the compliance platform automatically through integrations.
3. **Show the whole population.** For per-event controls (hires, leavers, changes), keep the complete list for the period so the auditor can pick samples.
4. **Date everything.** Screenshots must show the date, time and system. Exports keep the system's own timestamps.
5. **One owner per control.** The control owner is responsible for evidence. GRC checks it every month.

## Evidence by control

**Collection:** Auto = pulled by the compliance platform. Manual = uploaded by the owner.

| ID | Evidence | Source | Collection | Frequency |
|---|---|---|---|---|
| CTL-01 | Committee minutes and attendance | Google Drive | Manual | Quarterly |
| CTL-02 | Code of Conduct acknowledgements | HR system | Auto | Hire, annual |
| CTL-03 | Org chart and roles page with review date | Google Drive | Manual | Annual |
| CTL-04 | Background check completion before start date | Screening vendor via HR system | Auto | Per hire |
| CTL-05 | Training completion report | Training platform | Auto | Monthly |
| CTL-06 | Sample of completed performance reviews with security objective | HR system | Manual | Annual |
| CTL-07 | Approved policies and acknowledgement report | HR system | Auto | Annual |
| CTL-08 | MSA template, trust page and status page snapshots | Website, Legal | Manual | Annual |
| CTL-09 | Reporting channel page and log of reports | Intranet, ticketing | Manual | Quarterly |
| CTL-10 | Risk assessment and risk register with approval | Google Drive | Manual | Annual |
| CTL-11 | Vendor inventory, tiering and annual reviews of critical vendors | Compliance platform | Manual | Onboarding, annual |
| CTL-12 | BC plan with review date; insurance certificate | Google Drive | Manual | Annual |
| CTL-13 | Continuous check results; quarterly self-review sign-off | Compliance platform | Auto | Continuous, quarterly |
| CTL-14 | Deficiency log and steering committee report | Compliance platform | Manual | Quarterly |
| CTL-15 | Penetration test report and remediation tickets | Test firm, Jira | Manual | Annual |
| CTL-16 | SSO app list, MFA policy, enforcement report | Okta | Auto | Continuous |
| CTL-17 | Access request tickets with approvals | Jira | Auto | Per request |
| CTL-18 | Terminations list with deprovisioning timestamps | HR system, Okta | Auto | Per termination |
| CTL-19 | Signed access review for each system, with removals | Jira, system exports | Manual | Quarterly |
| CTL-20 | Just-in-time access requests, approvals and expiry | AWS IAM Identity Center | Auto | Per request |
| CTL-21 | Encryption settings for RDS, S3, EBS and backups | AWS | Auto | Continuous |
| CTL-22 | TLS configuration and scan results | AWS, external scanner | Auto | Continuous |
| CTL-23 | Security group check results; quarterly review record | AWS, compliance platform | Auto | Continuous, quarterly |
| CTL-24 | MDM compliance report (encryption, EDR, OS version) | MDM, CrowdStrike | Auto | Continuous |
| CTL-25 | AWS SOC 2 report review; office badge system report | AWS Artifact, facilities | Manual | Annual |
| CTL-26 | Deletion tickets with confirmation | Jira | Manual | Per request |
| CTL-27 | Logging configuration; sample alerts and pages | Datadog, PagerDuty | Auto | Continuous |
| CTL-28 | Weekly scan reports; fix tickets with dates | Scanner, Jira | Auto | Weekly |
| CTL-29 | Incident response plan; tabletop report | Google Drive | Manual | Annual |
| CTL-30 | Incident tickets with root cause and lessons learned | Jira | Manual | Per incident |
| CTL-31 | Terraform repository history; drift alerts | GitHub, Terraform Cloud | Auto | Continuous |
| CTL-32 | Branch protection settings; merged pull requests with approvals | GitHub | Auto | Per change |
| CTL-33 | CI results for merged pull requests | GitHub Actions | Auto | Per change |
| CTL-34 | Deployment log; IAM showing no manual deploy rights | CI/CD, AWS | Auto | Per change |
| CTL-35 | Bypass events and retrospective approval tickets | GitHub, Jira | Auto | Per change |
| CTL-36 | Pipeline scan results and blocked builds | GitHub Actions | Auto | Per change |
| CTL-37 | Autoscaling configuration; capacity alerts | AWS, Datadog | Auto | Continuous |
| CTL-38 | Backup job history and cross-region copies | AWS Backup | Auto | Daily |
| CTL-39 | Restore test records with time to restore | Jira, runbook | Manual | Quarterly |
| CTL-40 | Failover test report | Google Drive | Manual | Annual |
| CTL-41 | Data classification policy; data inventory | Google Drive | Manual | Annual |
| CTL-42 | Signed confidentiality agreements | HR system | Auto | Per hire |

**Totals:** 24 automated, 18 manual.

## Populations prepared for the auditor (observation period)

| Population | Count | Control |
|---|---|---|
| New hires | 44 | CTL-02, CTL-04, CTL-05, CTL-42 |
| Terminations | 31 | CTL-18 |
| Access requests | 412 | CTL-17 |
| Just-in-time production access requests | 638 | CTL-20 |
| Merged pull requests to production repositories | 1,846 | CTL-32, CTL-33 |
| Emergency changes (branch protection bypass) | 6 | CTL-35 |
| Days of backups | 184 | CTL-38 |
| Weekly vulnerability scans | 26 | CTL-28 |
| Security incidents | 2 | CTL-30 |
| Customer data deletion requests | 19 | CTL-26 |

## Monthly evidence check

On the 5th working day of each month, GRC checks that every control due that month has evidence. Missing evidence is chased within 2 days and logged as a deficiency (CTL-14) if not found within 10 days.

## PBC list preparation

The auditor's "provided by client" (PBC) request list was mapped to this plan in December 2025. 118 of 131 requests could be answered directly from the evidence store on day one of fieldwork.

<!-- nav -->
---

[← Remediation Tracker](../03-control-implementation/03-remediation-tracker.md) · [Home](../README.md) · [Running the Audit Period →](../05-audit-period/01-observation-period-monitoring.md)
<!-- /nav -->
