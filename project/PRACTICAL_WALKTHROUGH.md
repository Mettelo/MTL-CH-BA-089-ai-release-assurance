# Practical implementation walkthrough

This is step-by-step guidance, not completed solution code. One fictional knowledge assistant release. Use supplied synthetic product case, 24 evidence records and 12 risk/control rows; no real personal data, legal compliance determination or real production approval.

## Phase 0 — make inputs ready
Read product_case.md and control_requirements.csv. Check C01 against evidence E01/E02; if a required threshold is not met, classify fail even if other controls pass. Complete [source manifest](../data/metadata/SOURCE_MANIFEST.md); record file hashes, field mapping and baseline counts before selecting evaluation examples.

### First practical check: spreadsheet route
Open control_requirements.csv, evidence_register.csv and test_results.csv in Calc/Excel as separate sheets or import as CSV tables. Verify 12 controls and 24 evidence records. Build a new assessment sheet with control_id, mandatory_gate, threshold, evidence IDs, actual result, disposition and owner. Review C01, C02 and C05 manually first: pass, fail, missing respectively, based on supplied evidence. No formulas should turn missing into pass. Then apply the gate decision rule and four scenario tests. Keep original records unchanged.

## Phase 1 — Prepare

Read case and control policy; distinguish simulated evidence from assertion. Confirm scope, stakeholders and release decision authority.

**Checkpoint:** Read product_case.md and control_requirements.csv. Check C01 against evidence E01/E02; if a required threshold is not met, classify fail even if other controls pass.

## Phase 2 — Design

Build traceability matrix mapping each control to evidence; classify met, unmet, missing or not applicable (justify N/A). Apply thresholds from control policy to reported test counts.

**Checkpoint:** Save decisions and working artefact; verify one example independently.

## Phase 3 — Build and execute

Assess risk using consistent likelihood/impact scale; record residual risk and mitigation owner. Treat critical gates as vetoes, not weighted averages.

**Checkpoint:** Record commands, settings and raw evidence before scoring.

## Phase 4 — Validate and compare

Apply decision rule to base case and four decision scenarios. Define conditional release only for nonmandatory gaps with named owner, deadline and monitoring; verify mandatory failures prevent release.

**Checkpoint:** Reconcile actual vs expected including failures; retain denominators.

## Phase 5 — Review and hand over

Prepare executive memo and editable workbook, including mitigation actions, ongoing monitoring/rollback and evidence needed for reassessment.

**Checkpoint:** Link to evidence and write honest stakeholder decision with limitations.


## Metrics
evidence coverage=controls with verified evidence / applicable controls; mandatory pass count / mandatory applicable count; open high-risk count; decision is gate-based, not weighted score.

| ID | Acceptance evidence |
| --- | --- |
| AC1 | All 12 controls assessed and mapped to evidence or explicitly missing; no invented sign-off. |
| AC2 | One failed/missing mandatory gate forces defer, even with high score; demonstrate all four scenario decisions. |
| AC3 | Every unresolved risk/action has owner, due date and specific evidence needed; no unsupported compliance claim. |
| AC4 | Base decision traceable to supplied metrics and stated rule; decision conditions exclude unresolved mandatory gates. |


Save clean rerun instructions. If criterion unmet, report gap rather than claim readiness.
