# Phase 3 · Control Matrix

| Field | Value |
|---|---|
| Version | 2.0 (as tested in the Type II period) |
| Controls | 42 |
| Owner | GRC Lead |

**Columns:** *Readiness* is the rating in February 2025. *Gap* links to the [gap register](../02-control-gaps/01-gap-register.md). *Type:* A = automated, M = manual, IT-dep = manual review of system-generated data.

## Control environment and communication (CC1, CC2)

| ID | Control | Criteria | Owner | Frequency | Type | Readiness | Gap |
|---|---|---|---|---|---|---|---|
| CTL-01 | Security Steering Committee meets quarterly to oversee security and compliance; minutes kept | CC1.2, CC2.2 | CISO | Quarterly | M | Partial | G-01 |
| CTL-02 | Staff acknowledge the Code of Conduct at hire and every year | CC1.1 | Head of People | Hire, annual | M | In place | – |
| CTL-03 | Organisation chart and security roles documented and reviewed every year | CC1.3 | CISO | Annual | M | Partial | G-01 |
| CTL-04 | Background checks completed before start date | CC1.4 | Head of People | Per hire | M | In place | – |
| CTL-05 | Security awareness training within 30 days of hire and every year | CC1.4, CC2.2 | IT Manager | Hire, annual | IT-dep | Partial | G-02 |
| CTL-06 | Performance reviews include security responsibilities | CC1.5 | Head of People | Annual | M | Missing | G-03 |
| CTL-07 | Information security policies approved every year, published and acknowledged by staff | CC5.3, CC2.2 | GRC Lead | Annual | M | Missing | G-04 |
| CTL-08 | Security commitments communicated to customers (MSA, trust page, status page) | CC2.3 | General Counsel | Ongoing | M | In place | – |
| CTL-09 | Staff can report security issues and concerns through a monitored channel and a whistleblower line | CC2.2 | CISO | Ongoing | M | In place | – |

## Risk assessment and mitigation (CC3, CC9)

| ID | Control | Criteria | Owner | Frequency | Type | Readiness | Gap |
|---|---|---|---|---|---|---|---|
| CTL-10 | Annual risk assessment covering threats, fraud and changes to the business; risks treated and tracked | CC3.1–CC3.4, CC5.1 | CISO | Annual | M | Missing | G-05 |
| CTL-11 | Vendors tiered by risk; critical vendors reviewed at onboarding and every year, including SOC reports and complementary controls | CC9.2 | GRC Lead | Onboarding, annual | M | Partial | G-06 |
| CTL-12 | Business continuity plan maintained and reviewed every year; cyber insurance in place | CC9.1 | COO | Annual | M | Partial | G-07 |

## Monitoring (CC4)

| ID | Control | Criteria | Owner | Frequency | Type | Readiness | Gap |
|---|---|---|---|---|---|---|---|
| CTL-13 | Compliance platform checks key controls continuously; GRC runs a quarterly control self-review | CC4.1, CC2.1 | GRC Lead | Continuous, quarterly | A + M | Missing | G-08 |
| CTL-14 | Control deficiencies logged, assigned and reported to the Security Steering Committee | CC4.2 | GRC Lead | Quarterly | M | Missing | G-08 |
| CTL-15 | Annual external penetration test; findings tracked to closure | CC4.1, CC7.1 | Security Engineer | Annual | M | In place | – |

## Logical and physical access (CC6)

| ID | Control | Criteria | Owner | Frequency | Type | Readiness | Gap |
|---|---|---|---|---|---|---|---|
| CTL-16 | Okta SSO with MFA enforced for all production and production-supporting apps | CC6.1, CC5.2 | IT Manager | Continuous | A | Partial | G-09 |
| CTL-17 | Access granted only through an approved Jira request (manager approval, role-based) | CC6.2 | IT Manager | Per request | IT-dep | Partial | G-10 |
| CTL-18 | Access removed within 24 hours of termination, triggered from the HR system | CC6.2, CC6.3 | IT Manager | Per termination | A + M | Partial | G-10 |
| CTL-19 | Quarterly user access reviews of AWS, GitHub, production database and admin consoles | CC6.2, CC6.3 | Head of Platform | Quarterly | IT-dep | Missing | G-11 |
| CTL-20 | Production access through just-in-time roles with approval and 4-hour expiry | CC6.3 | Head of Platform | Per request | A | Partial | G-12 |
| CTL-21 | Data encrypted at rest with AWS KMS (AES-256) for databases, S3 and backups | CC6.1, C1.1 | Head of Platform | Continuous | A | In place | – |
| CTL-22 | Data encrypted in transit with TLS 1.2 or higher | CC6.7 | Head of Platform | Continuous | A | In place | – |
| CTL-23 | Network access restricted by security groups and WAF; reviewed quarterly; public exposure checked automatically | CC6.6 | Head of Platform | Quarterly | A + M | Partial | G-13 |
| CTL-24 | Laptops managed by MDM with disk encryption and EDR; non-compliant devices blocked from Okta | CC6.8 | IT Manager | Continuous | A | Partial | G-14 |
| CTL-25 | Physical security of data centres provided by AWS (subservice); office access by badge | CC6.4 | IT Manager | Ongoing | – | In place | – |
| CTL-26 | Customer data deleted after contract end under the retention procedure, with deletion evidence | CC6.5, C1.2 | Head of Platform | Per request | M | Partial | G-15 |

## System operations (CC7)

| ID | Control | Criteria | Owner | Frequency | Type | Readiness | Gap |
|---|---|---|---|---|---|---|---|
| CTL-27 | Centralised logging (CloudTrail, GuardDuty, application logs) with alerts paged to on-call | CC7.2 | Security Engineer | Continuous | A | In place | – |
| CTL-28 | Weekly vulnerability scans of infrastructure and containers; fixes within severity SLAs | CC7.1 | Security Engineer | Weekly | A + M | Partial | G-16 |
| CTL-29 | Incident response plan maintained and tested every year with a tabletop exercise | CC7.3, CC7.4 | CISO | Annual | M | Partial | G-17 |
| CTL-30 | Security incidents ticketed with root cause analysis and lessons learned | CC7.4, CC7.5 | CISO | Per incident | M | Missing | G-17 |
| CTL-31 | Infrastructure defined in Terraform; configuration drift detected and alerted | CC5.2, CC7.1, CC8.1 | Head of Platform | Continuous | A | In place | – |

## Change management (CC8)

| ID | Control | Criteria | Owner | Frequency | Type | Readiness | Gap |
|---|---|---|---|---|---|---|---|
| CTL-32 | Code changes need a pull request approved by a peer other than the author; branch protection enforced | CC8.1 | Head of Engineering | Per change | A | In place | – |
| CTL-33 | Automated tests must pass in CI before merge | CC8.1 | Head of Engineering | Per change | A | In place | – |
| CTL-34 | Production deploys only through the CI/CD pipeline | CC8.1 | Head of Platform | Per change | A | Partial | G-12 |
| CTL-35 | Emergency changes logged automatically and approved retrospectively within 2 business days | CC8.1 | Head of Engineering | Per change | M | Missing | G-18 |
| CTL-36 | Static analysis and dependency scanning run in the pipeline; Critical findings block release | CC8.1, CC7.1 | Security Engineer | Per change | A | In place | – |

## Availability (A1)

| ID | Control | Criteria | Owner | Frequency | Type | Readiness | Gap |
|---|---|---|---|---|---|---|---|
| CTL-37 | Capacity monitored with autoscaling and alerts | A1.1 | Head of Platform | Continuous | A | In place | – |
| CTL-38 | Daily automated backups, retained 35 days and copied to a second region | A1.2 | Head of Platform | Daily | A | In place | – |
| CTL-39 | Backup restore tested every quarter | A1.3 | Head of Platform | Quarterly | M | Missing | G-07 |
| CTL-40 | Disaster recovery plan tested every year with a regional failover | A1.2, A1.3 | Head of Platform | Annual | M | Missing | G-07 |

## Confidentiality (C1)

| ID | Control | Criteria | Owner | Frequency | Type | Readiness | Gap |
|---|---|---|---|---|---|---|---|
| CTL-41 | Data classification policy; customer data classed Confidential and handled accordingly | C1.1 | GRC Lead | Annual | M | Missing | G-04 |
| CTL-42 | Employees and contractors sign confidentiality agreements before access | C1.1 | Head of People | Per hire | M | In place | – |

## Criteria coverage

Every criterion in scope is met by at least one control.

| Criterion | Controls |
|---|---|
| CC1.1 · CC1.2 · CC1.3 · CC1.4 · CC1.5 | CTL-02 · CTL-01 · CTL-03 · CTL-04, CTL-05 · CTL-06 |
| CC2.1 · CC2.2 · CC2.3 | CTL-13 · CTL-01, CTL-05, CTL-07, CTL-09 · CTL-08 |
| CC3.1 – CC3.4 | CTL-10 |
| CC4.1 · CC4.2 | CTL-13, CTL-15 · CTL-14 |
| CC5.1 · CC5.2 · CC5.3 | CTL-10 · CTL-16, CTL-31 · CTL-07 |
| CC6.1 – CC6.8 | CTL-16 to CTL-26 |
| CC7.1 · CC7.2 · CC7.3 · CC7.4 · CC7.5 | CTL-15, CTL-28, CTL-31, CTL-36 · CTL-27 · CTL-29 · CTL-29, CTL-30 · CTL-30 |
| CC8.1 | CTL-31 to CTL-36 |
| CC9.1 · CC9.2 | CTL-12 · CTL-11 |
| A1.1 · A1.2 · A1.3 | CTL-37 · CTL-38, CTL-40 · CTL-39, CTL-40 |
| C1.1 · C1.2 | CTL-21, CTL-41, CTL-42 · CTL-26 |

<!-- nav -->
---

[← Control Gap Register](../02-control-gaps/01-gap-register.md) · [Home](../README.md) · [Policy Set →](02-policy-set.md)
<!-- /nav -->
