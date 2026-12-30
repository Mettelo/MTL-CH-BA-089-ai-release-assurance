# Project brief

## Business problem
A product team wants to launch an AI assistant but evidence is incomplete across accuracy, user oversight, data handling, security and service support. A high aggregate readiness score cannot substitute for critical release gates.

**Scenario:** A simulated internal support knowledge-assistant team. **Decision owner:** AI product governance board. Fictional professional assignment, not a live commission.

## Decision
Approve, conditionally approve or defer a bounded pilot; explicitly identify missing evidence and accountable owners.

## Scope
One fictional knowledge assistant release. Use supplied synthetic product case, 24 evidence records and 12 risk/control rows; no real personal data, legal compliance determination or real production approval.

**Delivery window:** 5–7 days (8–14 hours)

## Work packages
1. Read case and control policy; distinguish simulated evidence from assertion. Confirm scope, stakeholders and release decision authority.
2. Build traceability matrix mapping each control to evidence; classify met, unmet, missing or not applicable (justify N/A). Apply thresholds from control policy to reported test counts.
3. Assess risk using consistent likelihood/impact scale; record residual risk and mitigation owner. Treat critical gates as vetoes, not weighted averages.
4. Apply decision rule to base case and four decision scenarios. Define conditional release only for nonmandatory gaps with named owner, deadline and monitoring; verify mandatory failures prevent release.
5. Prepare executive memo and editable workbook, including mitigation actions, ongoing monitoring/rollback and evidence needed for reassessment.

## Outputs
| ID | Submission path | Required contents |
| --- | --- | --- |
| D1 | analysis/traceability.csv; config/assessment_policy.md | All 12 controls, evidence IDs, disposition, thresholds and rationale. |
| D2 | analysis/risk_register.csv; analysis/action_plan.csv | Risk, impact, likelihood, mitigation, owner, due date and residual risk. |
| D3 | outputs/scenario_decisions.csv; outputs/readiness_summary.xlsx (or .ods/.csv) | Base + 4 scenarios, gate status, decision and reasons; editable assessment. |
| D4 | reports/executive_decision.md | 1–2 page decision, conditions, evidence gaps, owners and monitoring/rollback. |


Out of scope: production deployment, unrelated analysis, paid services, real confidential or personal data, unsupported claims. See [acceptance](ACCEPTANCE_CRITERIA.md). A negative result is valid if honestly evidenced and release is deferred where required.
