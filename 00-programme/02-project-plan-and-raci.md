# 02 · Project Plan and RACI

## Team

| Role | Name (fictional) | Time on project |
|---|---|---|
| Executive sponsor | CEO, Maya Lindqvist | Steering only |
| Programme owner | CISO, Daniel Osei | 30% |
| GRC lead (project manager) | GRC Lead (author of this repository) | 100% |
| Platform engineering | Head of Platform, Ravi Menon, plus 2 engineers | 40% |
| IT | IT Manager, Carla Ruiz | 30% |
| People | Head of People, Jonah Weiss | 10% |
| Legal | General Counsel, Amara Bello | 10% |
| External | Brightline Assurance LLP (auditor), penetration test firm | – |

## Phase gates

Each phase ends with a gate reviewed by the Security Steering Committee. The next phase starts only when the gate is passed.

| Phase | Gate criteria | Gate date | Result |
|---|---|---|---|
| 1 Readiness | All 42 target controls assessed; report accepted by CISO | 14 Feb 2025 | Passed |
| 2 Gaps | Every gap has an owner, fix and due date; budget approved | 7 Mar 2025 | Passed |
| 3 Implement | All Critical and High gaps closed; policies approved; Type I readiness confirmed by auditor walkthrough | 20 Jun 2025 | Passed with 2 Medium gaps open (closed 30 Jun) |
| 4 Evidence | Evidence owner, source and frequency set for every control; automated collection live for 24 controls | 30 Jun 2025 | Passed |
| 5 Audit period | 6 months of operation; quarterly internal pre-tests completed; exceptions logged | 31 Dec 2025 | Passed |
| 6 Testing | All auditor requests (PBC list) answered; management responses to exceptions written | 6 Feb 2026 | Passed |
| 7 Report | Draft report reviewed; management assertion signed | 13 Mar 2026 | Passed |

## Timeline

```
2025      Jan  Feb  Mar  Apr  May  Jun  Jul  Aug  Sep  Oct  Nov  Dec | 2026 Jan  Feb  Mar
Phase 1   ████████
Phase 2             ███
Phase 3                ████████████████
Phase 4                     ███████████ ─────── continuous ─────────────────
Type I                                  ◆ 1 Jul (report issued 15 Aug)
Phase 5                                 ████████████████████████████████
Phase 6                                                ▲ interim      ████████
Phase 7                                                                       ◆ 13 Mar
```

## RACI

R = Responsible, A = Accountable, C = Consulted, I = Informed

| Activity | CEO | CISO | GRC lead | Platform | IT | People | Legal | Auditor |
|---|---|---|---|---|---|---|---|---|
| Set scope and criteria | A | R | R | C | C | I | C | C |
| Readiness assessment | I | A | R | C | C | C | C | – |
| Gap register and plan | I | A | R | C | C | C | C | – |
| Write and approve policies | I | A | R | C | C | C | C | – |
| Implement technical controls | I | A | C | R | R | – | – | – |
| Implement people controls | I | A | C | – | C | R | C | – |
| Evidence collection | – | A | R | R | R | R | – | – |
| Internal pre-testing | I | A | R | C | C | C | – | – |
| Answer auditor requests | I | A | R | R | R | R | C | C |
| Management responses to exceptions | I | A | R | R | R | – | C | I |
| Sign management assertion | A | R | C | – | – | – | C | I |
| Issue opinion | I | I | I | – | – | – | – | R/A |

## Governance

- **Security Steering Committee:** CEO, CISO, CTO, COO, General Counsel. Monthly during the project, quarterly after.
- **Weekly stand-up:** GRC lead with control owners. Tracks the [remediation tracker](../03-control-implementation/03-remediation-tracker.md).
- **Status reporting:** red, amber or green by phase to the steering committee.

<!-- nav -->
---

[← Scenario and Scope](01-scenario-and-scope.md) · [Home](../README.md) · [Readiness Assessment Report →](../01-readiness-assessment/01-readiness-assessment-report.md)
<!-- /nav -->
