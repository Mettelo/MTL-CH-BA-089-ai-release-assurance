# Deliverables specification

Create these in your delivery repository (not the master brief).

| ID | Submission path | Required contents |
| --- | --- | --- |
| D1 | analysis/traceability.csv; config/assessment_policy.md | All 12 controls, evidence IDs, disposition, thresholds and rationale. |
| D2 | analysis/risk_register.csv; analysis/action_plan.csv | Risk, impact, likelihood, mitigation, owner, due date and residual risk. |
| D3 | outputs/scenario_decisions.csv; outputs/readiness_summary.xlsx (or .ods/.csv) | Base + 4 scenarios, gate status, decision and reasons; editable assessment. |
| D4 | reports/executive_decision.md | 1–2 page decision, conditions, evidence gaps, owners and monitoring/rollback. |


D1: source/fixture version, rights, retrieval date/hash, observed counts, stakeholder decision and assumptions. D2: executable entry point or editable workbook with refresh/run steps and actual software versions. D3: case IDs, actual and expected results, failures, traceable evidence and reconciliations; retain full denominator. D4: 1–2 page stakeholder recommendation for AI product governance board, measured results, limitations and next actions, demonstration.

## Submission extras
- Delivery README with setup/run instructions and D1–D4 file mapping.
- reports/final_submission.md using [template](../templates/FINAL_SUBMISSION.md).
- reports/test_report.md using [test template](../templates/TEST_RESULTS.md).
- reports/self_assessment.md with rubric evidence links.

Equivalent editable formats acceptable if mapped explicitly. Do not commit external raw data unless rights permit redistribution and Mettelo approves; use source manifest and retrieval instructions.

**Derived-data handover:** data/processed is ignored by default to avoid accidentally publishing source-derived personal or restricted data. For a small approved non-sensitive derived artefact, explicitly add it with `git add -f data/processed/<filename>` only after rights/checks; otherwise provide the manifest, schema, small permitted example and reproducible processing command instead. Do not force-add an entire raw or processed directory.

## Exact submission evidence

Use the [output contract](../templates/OUTPUT_CONTRACT.md) and blank CSV headers. 12 control assessments, 5 scenario decisions; no failed/missing mandatory gate approved; every unresolved action has owner, deadline and required evidence. No unsupported compliance claim.
