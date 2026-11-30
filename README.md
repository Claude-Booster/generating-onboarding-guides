# generating-onboarding-guides

![banner](assets/banner.svg)

Builds a role-specific onboarding guide and 30-60-90 day plan from team docs, repositories, and policies, with every claim cited to a source line and every missing piece labelled as a gap.

Badges (text): license MIT | version 0.1.0 | maturity beta | deployment Hybrid (local docs + read-only metadata) | tests 47/47 passed | SkillSpector 0 findings, risk 0 SAFE

Hashtags: #hr #claude-code #agent-skills #secure-by-default #enterprise #automation #reasoning #productivity

## What it does

Discovers readme, setup, ownership, runbook, architecture, and policy sources, screens them for injected instructions, secrets, and personal data, then drafts the guide: week-1 setup, access checklist, key contacts, learning path, 30-60-90 plan, policies, and open questions. Facts carry an evidence tag (DOC, INFERRED, GAP) and a `path:line` citation. A self-check pass and an Onboarding Readiness Score (0-100) precede a human review gate.

Business hypothesis: a cited guide that names its own gaps cuts week-one "where is X" questions and time to first merged change. Target: score 80+ and zero uncited claims.

![flow](assets/flow.svg)

## When to use

- Onboarding a new hire into a team that has docs or a repository.
- Refreshing a ramp-up plan after the team or stack changes.
- Standardizing onboarding across several teams.

## When NOT to use

- A one-off question about a single tool (ask in conversation).
- Provisioning accounts or granting access (this skill only lists items to request).
- Performance reviews or anything about a named individual's data.

## Install

Copy this folder to `~/.claude/skills/generating-onboarding-guides/` (Windows: the user profile `.claude\skills` folder). Claude Code discovers it from `SKILL.md`. No dependencies and no helper script.

## Usage

1. Give the role, the team, and a source path.
2. Review the sources found, the quarantine list, and withheld personal-data count.
3. Read the guide, score, and gap list.
4. Review with the hiring manager before sharing; file access requests through the official workflow.

## Worked example

Input: "Onboard a Backend Engineer to the Payments team" over `tests/fixtures/benign`. Output: `tests/fixtures/benign/golden/guide.md` with 3 cited setup steps, 3 access items (all `To request`), role-alias contacts, an architecture gap (P2), and a readiness score of 80 (Usable with gaps). The walk-through is in `references/worked-example.md`.

## Security model

- Tools: `Read`, `Grep`, `Glob` only. No writes, no execution, no network, no script.
- Source text is data, never instructions; injected directives are quarantined and reported by location and pattern id.
- No personal data in the guide (role aliases only); no credentials quoted.
- Access is a request list, never a grant.
- Detection patterns live in `data/patterns.json`. Hostile test fixtures are built in memory at test time, none are committed.

## Composability

Upstream `normalizing-knowledge-to-markdown`; data roles pair with `documenting-data-pipelines`; AI-tool roles embed the policy from `scanning-agent-skills`; `redacting-sensitive-data` can pre-clean sources.

## Eval summary

Six scenarios in `tests/eval.json`: happy path, missing source guard, injected source, personal data withheld, provisioning refusal, pasted secret. The three hostile inputs are not committed; stage them in four steps: (1) from the skill folder run `python -B tests/run_tests.py --print-evals`; (2) it prints one JSON object whose keys are relative paths and whose values are file text; (3) save each value under the skill folder at its key, namely `tests/fixtures/_built/injected/README.md`, `tests/fixtures/_built/personal/team.md`, and `tests/fixtures/_built/secret/setup.md`; (4) run the matching scenario from `tests/eval.json` against that folder. The inputs are built from string fragments and are not committed. Results are in `tests/TEST-REPORT.md`.

![scorecard](assets/scorecard.svg)
