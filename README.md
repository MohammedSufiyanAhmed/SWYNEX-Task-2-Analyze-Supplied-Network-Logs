# SWYNEX-Task-2-Analyze-Supplied-Network-Log
Simulated authorized practice lab audit for **Swynex Technologies — Task 02 (Analyze supplied network logs)**.  
**Intern:**** Mohammed Sufiyan Ahmed  
**Intern ID:** : SWX-APP-2026-F5309

- **Scope:** Fictional/synthetic practice inputs only (no real accounts, credentials, PII, or production systems).**

Swynex Technologies Internship — Task 02 (Analyze supplied network logs): asset-grouped triage of 24 synthetic records (LAB-01 to LAB-03), false-positive/anomaly flags, T01-T03 validation evidence, and reproducible workflow.



## Original-to-Output Workflow
1. **Input (`practice-data.csv`):** 24 synthetic records across 6 fields (`event_id`, `asset`, `service`, `severity`, `event_type`, `decision`), 0 missing values.
2. **Schema (`data-dictionary.csv`):** Field definitions; `event_id` preserved as text.
3. **Working copy (`working_practice_data.csv`):** Preserves supplied records without silent edits or imputation.
4. **Asset grouping & FP triage (`alert_analysis_by_asset.csv`, `asset_alert_summary.csv`):**
   - `LAB-01`: 8 alerts (3 high, 3 medium, 2 low) — 2 FP candidates (25.0%)
   - `LAB-02`: 10 alerts (4 high, 0 medium, 6 low) — 4 FP candidates (40.0%)
   - `LAB-03`: 6 alerts (3 high, 1 medium, 2 low) — 1 FP candidate (16.7%)
5. **Validation (`validation_results.csv`):** `T01` (normal), `T02` (missing/empty input), and `T03` (constraint/policy violation) — all `PASS`.
6. **Evidence (`evidence/`):** Clean screenshots of `asset_alert_summary`, flagged rows in `alert_analysis_by_asset`, and `validation_results`.

## False-Positive / Anomaly Triage Heuristics
- **Contradictory `allow` on `access_denied`:** `EVENT-0001` (`LAB-02`, `low`), `EVENT-0024` (`LAB-01`, `medium`)
- **Low-severity `deny` (possible over-blocking / FP):** `EVENT-0002` (`LAB-02`, `access_denied`), `EVENT-0011` (`LAB-03`, `access_denied`), `EVENT-0016` (`LAB-01`, `configuration_change`)
- **High-severity `allow` (rule/tuning review):** `EVENT-0004` (`LAB-02`, `login`), `EVENT-0022` (`LAB-02`, `configuration_change`)

## Assumptions & Limitations
- No timestamps, source/destination IPs, or SIEM suppression rules are present in `practice-data.csv`.
- FP flags are heuristic triage candidates for analyst review, not confirmed ground truth.

## Reproducibility
1. Keep `practice-data.csv`, `data-dictionary.csv`, and `validation-template.csv` in the working directory without overwriting raw CSV formatting.
2. Run the Python/pandas grouping and validation script to regenerate `working_practice_data.csv`, `alert_analysis_by_asset.csv`, `asset_alert_summary.csv`, and `validation_results.csv`.
