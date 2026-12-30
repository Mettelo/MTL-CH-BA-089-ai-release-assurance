# AI Production Readiness and Release Assurance

**MTL-CH-BA-089 · Mettelo Industry Challenge · Business analysis / AI governance · Beginner–Intermediate · 5–7 days (8–14 hours) · Independent or optional peer review**

## Business problem
A product team wants to launch an AI assistant but evidence is incomplete across accuracy, user oversight, data handling, security and service support. A high aggregate readiness score cannot substitute for critical release gates.

**Scenario:** A simulated internal support knowledge-assistant team. **Decision owner:** AI product governance board. Fictional professional assignment, not a live commission.

## Decision
Approve, conditionally approve or defer a bounded pilot; explicitly identify missing evidence and accountable owners.

## Scope
One fictional knowledge assistant release. Use supplied synthetic product case, 24 evidence records and 12 risk/control rows; no real personal data, legal compliance determination or real production approval.

## Start here
- **[Participant checklist — follow in order](project/PARTICIPANT_CHECKLIST.md)**: input validation, work sequence, evidence contract and success gate. 
- [Data download and access guide](data/DOWNLOAD_GUIDE.md) — exact files, direct and alternative routes, local paths, rights and data readiness checks.
- [Getting started](project/GETTING_STARTED.md) — prerequisites, setup and first checkpoint.

**Data:** Included fictional case study, evidence register, control requirements, test results and decision scenarios. All metrics are scenario inputs, not real Mettelo product results.


- [product_case.md](data/samples/product_case.md)
- [control_requirements.csv](data/samples/control_requirements.csv)
- [evidence_register.csv](data/samples/evidence_register.csv)
- [test_results.csv](data/samples/test_results.csv)
- [decision_scenarios.csv](data/samples/decision_scenarios.csv)

**Prerequisites:** Requirements analysis, risk assessment, evidence tracing, spreadsheet literacy; coding not required.

**Tools:** LibreOffice Calc/Excel, Markdown; optional Power BI. No AI service needed.

**First checkpoint:** Read product_case.md and control_requirements.csv. Check C01 against evidence E01/E02; if a required threshold is not met, classify fail even if other controls pass.

## What to do
1. Read case and control policy; distinguish simulated evidence from assertion. Confirm scope, stakeholders and release decision authority.
2. Build traceability matrix mapping each control to evidence; classify met, unmet, missing or not applicable (justify N/A). Apply thresholds from control policy to reported test counts.
3. Assess risk using consistent likelihood/impact scale; record residual risk and mitigation owner. Treat critical gates as vetoes, not weighted averages.
4. Apply decision rule to base case and four decision scenarios. Define conditional release only for nonmandatory gaps with named owner, deadline and monitoring; verify mandatory failures prevent release.
5. Prepare executive memo and editable workbook, including mitigation actions, ongoing monitoring/rollback and evidence needed for reassessment.

Follow [practical walkthrough](project/PRACTICAL_WALKTHROUGH.md) and [requirements](project/REQUIREMENTS.md).

## Deliverables
| ID | Submission path | Required contents |
| --- | --- | --- |
| D1 | analysis/traceability.csv; config/assessment_policy.md | All 12 controls, evidence IDs, disposition, thresholds and rationale. |
| D2 | analysis/risk_register.csv; analysis/action_plan.csv | Risk, impact, likelihood, mitigation, owner, due date and residual risk. |
| D3 | outputs/scenario_decisions.csv; outputs/readiness_summary.xlsx (or .ods/.csv) | Base + 4 scenarios, gate status, decision and reasons; editable assessment. |
| D4 | reports/executive_decision.md | 1–2 page decision, conditions, evidence gaps, owners and monitoring/rollback. |

See [detailed handover requirements](project/DELIVERABLES.md) and [exact output fields and blank schemas](templates/OUTPUT_CONTRACT.md). An editable application, code or workbook and actual test evidence are required; screenshots alone do not qualify.

## Success criteria
| ID | Acceptance evidence |
| --- | --- |
| AC1 | All 12 controls assessed and mapped to evidence or explicitly missing; no invented sign-off. |
| AC2 | One failed/missing mandatory gate forces defer, even with high score; demonstrate all four scenario decisions. |
| AC3 | Every unresolved risk/action has owner, due date and specific evidence needed; no unsupported compliance claim. |
| AC4 | Base decision traceable to supplied metrics and stated rule; decision conditions exclude unresolved mandatory gates. |


**Metrics:** evidence coverage=controls with verified evidence / applicable controls; mandatory pass count / mandatory applicable count; open high-risk count; decision is gate-based, not weighted score.

Targets are assessment/pilot criteria, not achieved outcomes. A transparent below-target evaluation can satisfy the challenge if evidence is complete and release is not recommended. See [acceptance criteria](project/ACCEPTANCE_CRITERIA.md) and [rubric](project/ASSESSMENT_RUBRIC.md).

## Suggested schedule
Session 1: download and inspect; sessions 2–3: implement minimum workflow; sessions 4–5: test/reconcile; final session: recommendation, demo and self-assessment.

## Resources
- [NIST AI RMF Playbook](https://www.nist.gov/itl/ai-risk-management-framework/nist-ai-rmf-playbook)
- [UK AI assurance techniques](https://www.gov.uk/ai-assurance-techniques)

## Submission
Use your own delivery repository; preserve this master. Follow [submission template](templates/FINAL_SUBMISSION.md) and [troubleshooting](resources/TROUBLESHOOTING.md). No paid service is required. This is a brief and starter pack, not a completed solution.
