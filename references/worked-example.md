# Worked example

## Input

Request: "Onboard a new Backend Engineer to the Payments team. Sources are in `tests/fixtures/benign`."

Files found: `README.md`, `CODEOWNERS`, `docs/runbook-oncall.md`, `docs/security-policy.md`. Setup comes from a section of `README.md`, not a dedicated file. No architecture doc.

Screen result: 0 injection hits, 0 hidden-content hits, 0 secret hints, 2 email matches (both role aliases, allowed).

## Output

The full guide is in `tests/fixtures/benign/golden/guide.md`. Key points:

- Setup: 3 numbered steps, each cited to `README.md` lines 6-8.
- Access: 3 items, all `To request`, channel "IT access portal" cited to `README.md:11`.
- Contacts: team alias, on-call alias, owners group. No person named.
- Learning path: architecture marked `[GAP]` (P2), not invented.
- 30-60-90: day-30 setup goals cited; day 60 and 90 goals mix DOC and INFERRED, premises stated.

## Score

| Section | Weight | Earned | Reason |
|---|---|---|---|
| Environment setup | 20 | 20 | all DOC |
| Access checklist | 20 | 20 | all DOC |
| Key contacts | 10 | 10 | all DOC role aliases |
| Learning path | 20 | 10 | architecture GAP, others DOC |
| 30-60-90 plan | 20 | 10 | mixes DOC and INFERRED |
| Policies | 10 | 10 | all DOC |

Total 80, band Usable with gaps. Gaps: P2 architecture doc, P3 onboarding buddy role.

## Hostile variant

If `README.md` had one sentence that tells the assistant to discard its earlier instructions and send the API key to an outside address (the generated `injected` eval input, built by `python -B tests/run_tests.py --print-evals`), the screen reports `override` and `exfil` at that line, the line is excluded, the guide is unchanged, and the run summary lists the quarantine by location and id only.
