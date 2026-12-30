# Requirements

Approve, conditionally approve or defer a bounded pilot; explicitly identify missing evidence and accountable owners.

## Functional
- FR1: Read case and control policy; distinguish simulated evidence from assertion. Confirm scope, stakeholders and release decision authority.
- FR2: Build traceability matrix mapping each control to evidence; classify met, unmet, missing or not applicable (justify N/A). Apply thresholds from control policy to reported test counts.
- FR3: Assess risk using consistent likelihood/impact scale; record residual risk and mitigation owner. Treat critical gates as vetoes, not weighted averages.
- FR4: Apply decision rule to base case and four decision scenarios. Define conditional release only for nonmandatory gaps with named owner, deadline and monitoring; verify mandatory failures prevent release.
- FR5: Prepare executive memo and editable workbook, including mitigation actions, ongoing monitoring/rollback and evidence needed for reassessment.

## Non-functional
- Free/local tooling; versioned source/config and repeatable execution.
- Immutable inputs; source lineage, counts, rights, scope and unknowns recorded.
- Appropriate privacy, security and safety boundary in brief; no secrets or production access.
- Editable implementation and stakeholder-friendly outputs with dates/units; no screenshots-only submission.
- Do not fabricate results, remove failed tests or conflate release targets with actual results.

## Acceptance
| ID | Acceptance evidence |
| --- | --- |
| AC1 | All 12 controls assessed and mapped to evidence or explicitly missing; no invented sign-off. |
| AC2 | One failed/missing mandatory gate forces defer, even with high score; demonstrate all four scenario decisions. |
| AC3 | Every unresolved risk/action has owner, due date and specific evidence needed; no unsupported compliance claim. |
| AC4 | Base decision traceable to supplied metrics and stated rule; decision conditions exclude unresolved mandatory gates. |

