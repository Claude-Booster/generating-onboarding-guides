# Test report

Command: `python -B tests/run_tests.py`

Result: 47 tests, 47 passed, 0 failed (about 11 s).

Coverage: Glob-category classification of the benign fixture; every regex run exactly as written, with no external flags (mixed-case injection, secret, email, address inputs); hostile fixtures built in memory from fragments (injection, personal data, secret, zero-width and bidi characters); the worked-example hostile line is checked against the patterns; speed tests on 2.4 MB plain, near-miss email, dotted-token, and long alias inputs; no look-around or backreferences in any pattern; guard-first workflow; golden guide checks (section order, tags, citations resolve, access not granted, ranked gaps naming a role, success signals, decision log, score recomputed from tags to 80); SKILL.md validator (owner ACME, license MIT, forbidden strings, hidden characters, absolute paths); static SVGs with a text-fit estimate; eval.json schema, including the generated hostile inputs (`--print-evals`).

The test run writes no files and there is no baseline file.

SkillSpector static scan (full folder): findings 0, suppressed 0, risk 0 SAFE, completeness complete (no baseline).
