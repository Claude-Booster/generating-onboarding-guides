# Guide template

Use these sections in order. Omit none; an empty section says `GAP` and why.

## Evidence tags

Every bullet ends with a tag and citation: `[DOC README.md:6]`, `[INFERRED from README.md:6-8]`, or `[GAP]`.

## Sections

1. **Overview** - role, team, what the team owns, one line each. Cite the source.
2. **Week-1 environment setup** - numbered steps, in the order a source gives them. Commands are shown as text for the new hire to run themselves; the skill runs none. Prerequisites first.
3. **Access checklist** - table: Item | Request channel | Status. Status is always `To request`. Channel is quoted from a source or `GAP`. Never imply access is granted.
4. **Key contacts** - role aliases and owning groups only (for example a team mailbox or an owners-file group). Table: Role or group | Alias | Use for. No personal names, emails, or phone numbers; if a source only lists a person, write `GAP: ask manager for the role alias`.
5. **Learning path** - ordered reading and shadowing list: architecture and design docs first, then runbooks, then code areas named by the owners file. Each with a time estimate only if a source gives one; otherwise omit the estimate.
6. **30-60-90 day plan** - see rubric. Three blocks, each one line starting `**Days 1-30 (learn):**`, `**Days 31-60 (contribute):**`, `**Days 61-90 (own):**`, each with 2-4 observable goals and a line-ending `Success signal:` the manager can verify. Every goal is tagged.
7. **Policies to know** - rules a new hire must follow, quoted briefly with citations (security, review, conduct).
8. **Open gaps and manager questions** - P1/P2/P3 list in priority order. Format: `- P2 (ask the engineering manager): question? [GAP]`. The parenthesis always names a role, never a person.
9. **Run summary** - sources read, tools used, quarantined lines (location and id), withheld personal-data count, a per-section score table (Section | Weight | Earned), `Readiness score: N (band)`, and a `Decision log:` listing what was dropped, inferred, or left as GAP and why.

## Wording rules

- Second person, plain, short sentences.
- Quote sparingly; paraphrase and cite.
- Never include secrets, tokens, or personal data, even if a source does.
- Do not state a date, SLA, or owner that no source states.
