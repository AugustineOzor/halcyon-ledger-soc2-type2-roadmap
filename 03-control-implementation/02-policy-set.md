# Phase 3 · Policy Set

Closes gap **G-04**. Approved by the Security Steering Committee on **16 May 2025**. All 180 staff acknowledged the policies in the HR system by 13 June 2025 (100%).

| # | Policy | Owner | Main criteria | Main controls | Key commitments |
|---|---|---|---|---|---|
| POL-01 | Information Security Policy (umbrella) | CISO | CC1.1, CC5.3 | CTL-07 | Security objectives, roles, annual review, exceptions process |
| POL-02 | Code of Conduct | Head of People | CC1.1 | CTL-02 | Ethics, conflicts of interest, reporting concerns |
| POL-03 | Acceptable Use Policy | IT Manager | CC1.4, CC6.8 | CTL-24 | Approved devices, no customer data on personal devices, MDM required |
| POL-04 | Access Control Policy | IT Manager | CC6.1–CC6.3 | CTL-16 to CTL-20 | SSO and MFA, least privilege, approval, 24-hour removal, quarterly reviews |
| POL-05 | Risk Management Policy | CISO | CC3.1–CC3.4 | CTL-10 | Annual assessment, 5x5 scale, fraud risk, risk acceptance by CISO or CEO |
| POL-06 | Vendor Management Policy | GRC Lead | CC9.2 | CTL-11 | Vendor tiers, due diligence, annual review of critical vendors |
| POL-07 | Change Management Policy | Head of Engineering | CC8.1 | CTL-31 to CTL-35 | Peer review, CI, pipeline-only deploys, emergency changes |
| POL-08 | Secure Development Policy | Head of Engineering | CC8.1, CC7.1 | CTL-36 | SAST, dependency scanning, secure coding training for engineers |
| POL-09 | Vulnerability Management Policy | Security Engineer | CC7.1 | CTL-15, CTL-28 | Weekly scans, annual pen test, fix SLAs: Critical 7 days, High 30, Medium 90 |
| POL-10 | Incident Response Policy and Plan | CISO | CC7.3–CC7.5 | CTL-29, CTL-30 | Severity levels, roles, customer notice within 72 hours of a confirmed breach, annual test |
| POL-11 | Business Continuity and Disaster Recovery Policy | Head of Platform | CC9.1, A1.2, A1.3 | CTL-12, CTL-38 to CTL-40 | RTO 4 hours, RPO 24 hours, quarterly restore, annual failover |
| POL-12 | Data Classification and Handling Policy | GRC Lead | C1.1 | CTL-41 | Public, Internal, Confidential, Restricted; customer data is Confidential |
| POL-13 | Data Retention and Deletion Policy | General Counsel | C1.2, CC6.5 | CTL-26 | Customer data deleted within 90 days of contract end, with evidence |
| POL-14 | Encryption and Key Management Standard | Head of Platform | CC6.1, CC6.7 | CTL-21, CTL-22 | AES-256 at rest, TLS 1.2+, KMS keys rotated yearly |

## How the policies were written

1. Started from the readiness gaps, not from a template. Each policy states only what Halcyon actually does or will do by 30 June 2025.
2. Every "must" in a policy maps to a control in the [control matrix](01-control-matrix.md), so the auditor can test it.
3. Control owners reviewed their policy before approval.
4. Policies are short: the longest is 6 pages. Procedures and runbooks hold the detail.

## Lesson

An early draft of the Access Control Policy promised access reviews **monthly**. Platform engineering could only sustain quarterly. A policy that promises more than the team does creates an exception for every month missed, so the commitment was changed to quarterly before approval.

<!-- nav -->
---

[← Control Matrix](01-control-matrix.md) · [Home](../README.md) · [Remediation Tracker →](03-remediation-tracker.md)
<!-- /nav -->
