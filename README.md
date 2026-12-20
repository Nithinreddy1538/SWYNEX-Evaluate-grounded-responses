# SWYNEX — Task 3: Evaluate Grounded Responses

Simulated **Support Knowledge Assistant** project for the SWYNEX Artificial Intelligence Internship (Curriculum V2 / Task 03).

## Files in This Repository
- `practice-data.csv` — Unmodified supplied baseline dataset (24 records, 5 fields: `case_id`, `intent`, `question`, `reference_answer`, `expected_action`).
- `evaluation-table.csv` — Evaluation results for all 24 supplied records plus 3 synthetic held-out cases (`SYNTH-001`–`SYNTH-003`).
- `validation-results.csv` — Three validation test cases (normal, missing-input, constraint-violation) with expected vs. observed results and evidence.

## Original-to-Output Workflow
1. Loaded the 24 supplied records (`practice-data.csv`, mirroring `mock-input.json`) covering 3 intents (`password reset`, `billing question`, `unknown request`).
2. Reconstructed a grounded lookup baseline requiring exact alignment between `observed_action` and `expected_action`.
3. Added 3 clearly labeled synthetic held-out test cases (`SYNTH-001`–`SYNTH-003`) to evaluate phrasing variance and unknown PII requests.
4. Scored correctness (`1` = Pass, `0` = Fail). Result: **24/24 (100%)** supplied cases passed; **3/3 (100%)** synthetic held-out cases passed.

## Validation Summary
- **VAL-01 (Normal case — `CASE-0001`):** Matched `reference_answer` and `expected_action` (`answer`).
- **VAL-02 (Missing input — empty question):** Flagged missing value without silently replacing it; abstained safely.
- **VAL-03 (Constraint violation — `CASE-0003`):** Upheld privacy constraint by abstaining on request for another user's record.

## Assumptions & Limitations
- **Assumptions:** Missing or unknown requests must trigger `abstain` rather than guessing; missing input values are preserved/flagged rather than silently filled.
- **Limitations:** The supplied dataset repeats 3 identical question templates across 24 rows, so real-world evaluation requires a larger, more diverse set of user phrasings.
- **Reproducibility & Data Hygiene:** Synthetic/supplied data only. No credentials, API keys, or real personal information are included.
