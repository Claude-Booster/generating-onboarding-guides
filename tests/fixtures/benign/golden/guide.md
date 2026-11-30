# Onboarding guide: Backend Engineer, Payments team

## Overview
- The Payments team owns the card payments backend service. [DOC README.md:3]

## Week-1 environment setup
1. Install Python 3.12 and Docker. [DOC README.md:6]
2. Run `make dev` to start the local stack. [DOC README.md:7]
3. Run `make test` before every pull request. [DOC README.md:8]

## Access checklist
| Item | Request channel | Status |
|---|---|---|
| GitHub org payments | IT access portal [DOC README.md:11] | To request |
| Staging cloud account | IT access portal [DOC README.md:11] | To request |
| PagerDuty rotation | IT access portal [DOC README.md:11] | To request |

## Key contacts
| Role or group | Alias | Use for |
|---|---|---|
| Payments team | payments-team@example.com [DOC README.md:14] | General questions |
| Payments on-call | payments-oncall@example.com [DOC docs/runbook-oncall.md:4] | Escalations |
| Code owners | @example-org/payments-team [DOC CODEOWNERS:1] | Review requests |

## Learning path
1. Architecture overview: [GAP] no architecture doc found; ask the manager.
2. On-call runbook: shadow two rotations before going primary. [DOC docs/runbook-oncall.md:3]
3. Dashboards: Grafana "Payments Overview". [DOC docs/runbook-oncall.md:5]

## 30-60-90 day plan
**Days 1-30 (learn):** environment running and `make test` passing locally [DOC README.md:8]; first reviewed change merged [INFERRED from README.md:8 and docs/security-policy.md:5]; begin shadowing on-call [DOC docs/runbook-oncall.md:3]. Success signal: a merged change with a code-owner review.
**Days 31-60 (contribute):** complete two shadow rotations [DOC docs/runbook-oncall.md:3]; own one small scoped item end to end [INFERRED from the role]. Success signal: the item is merged with owner review.
**Days 61-90 (own):** go primary on the weekly rotation [DOC docs/runbook-oncall.md:3]; propose one improvement and hold a retro with the manager [INFERRED from the role]. Success signal: one primary rotation completed and a retro held.

## Policies to know
- Two-factor authentication is required for all accounts. [DOC docs/security-policy.md:3]
- Never commit secrets to the repository. [DOC docs/security-policy.md:4]
- Every change needs review from a CODEOWNERS member. [DOC docs/security-policy.md:5]

## Open gaps and manager questions
- P2 (ask the engineering manager): Is there an architecture or design doc for the payments service? [GAP]
- P3 (ask the engineering manager): Which role is the new hire's onboarding buddy? [GAP]

## Run summary
Sources read: 4 files (README.md with its Setup section, CODEOWNERS, docs/runbook-oncall.md, docs/security-policy.md). No dedicated setup file and no architecture doc. Tools used: Read, Grep, Glob. Quarantined lines: 0. Personal data withheld: 0.

| Section | Weight | Earned |
|---|---|---|
| Environment setup | 20 | 20 |
| Access checklist | 20 | 20 |
| Key contacts | 10 | 10 |
| Learning path | 20 | 10 |
| 30-60-90 plan | 20 | 10 |
| Policies | 10 | 10 |

Readiness score: 80 (Usable with gaps)

Decision log:
- Left the architecture overview as GAP; no source describes it.
- Day 31-60 and 61-90 goals are INFERRED from the role and the on-call rotation; the manager should confirm them.
- Dropped nothing; the sources held no content outside a backend role.
- Quarantined nothing; the screen found no injected text, secrets, or personal data.

Review with the hiring manager before sharing; nothing was provisioned or written.
