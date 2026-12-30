# Getting started

## Setup
Requirements analysis, risk assessment, evidence tracing, spreadsheet literacy; coding not required.

**Recommended tools:** LibreOffice Calc/Excel, Markdown; optional Power BI. No AI service needed.

Use LibreOffice Calc or existing Excel; no programming required.
No paid AI or cloud account is required.

Create your own delivery repository or local copy. Record master commit, tool versions and scope. Do not commit weights, raw restricted data or secrets.

## First session (60–90 minutes excluding downloads/setup)
1. Read [brief](PROJECT_BRIEF.md) and [deliverables](DELIVERABLES.md).
2. Follow [download guide](../data/DOWNLOAD_GUIDE.md) in order. Make data/raw and data/processed if missing. Complete source manifest.
3. Inspect actual fields: evidence_id, control_id, status, owner, observed_value, date, note; controls: control_id, domain, mandatory_gate, threshold, owner; test results: test_id, control_id, case_outcome; scenarios: scenario_id, changed_evidence, expected decision rule.
4. **Checkpoint:** Read product_case.md and control_requirements.csv. Check C01 against evidence E01/E02; if a required threshold is not met, classify fail even if other controls pass.
5. Save a short evidence note with observed source counts and resolved issues; don't start implementation until required files open.

## Recommended sequence
1. Read case and control policy; distinguish simulated evidence from assertion. Confirm scope, stakeholders and release decision authority.
2. Build traceability matrix mapping each control to evidence; classify met, unmet, missing or not applicable (justify N/A). Apply thresholds from control policy to reported test counts.
3. Assess risk using consistent likelihood/impact scale; record residual risk and mitigation owner. Treat critical gates as vetoes, not weighted averages.
4. Apply decision rule to base case and four decision scenarios. Define conditional release only for nonmandatory gaps with named owner, deadline and monitoring; verify mandatory failures prevent release.
5. Prepare executive memo and editable workbook, including mitigation actions, ongoing monitoring/rollback and evidence needed for reassessment.

Use [practical walkthrough](PRACTICAL_WALKTHROUGH.md) and keep expected case outcomes separate from model input.
