# Acceptance criteria

| ID | Acceptance evidence |
| --- | --- |
| AC1 | All 12 controls assessed and mapped to evidence or explicitly missing; no invented sign-off. |
| AC2 | One failed/missing mandatory gate forces defer, even with high score; demonstrate all four scenario decisions. |
| AC3 | Every unresolved risk/action has owner, due date and specific evidence needed; no unsupported compliance claim. |
| AC4 | Base decision traceable to supplied metrics and stated rule; decision conditions exclude unresolved mandatory gates. |


## Metric contract
evidence coverage=controls with verified evidence / applicable controls; mandatory pass count / mandatory applicable count; open high-risk count; decision is gate-based, not weighted score.

## Procedure
1. Freeze scope and expected results before scoring. Do not feed reference answers to model/validator.
2. Execute every required case, record failure/time-out and keep full denominator.
3. Independently inspect at least five applicable source/fixture checks. For a workbook trace evidence to original input.
4. Save actual vs expected, pass/fail, evidence path and reason using [test template](../templates/TEST_RESULTS.md).
5. Clean rerun representative cases; report actual command, date and outcome. No fabricated pass.

A below-threshold model can be an honest completed evaluation; do not recommend release if target fails. Mandatory safety/source/reproducibility failures are incomplete until resolved.

## Participant completion gate

12 control assessments, 5 scenario decisions; no failed/missing mandatory gate approved; every unresolved action has owner, deadline and required evidence. No unsupported compliance claim.

Validate the [output contract](../templates/OUTPUT_CONTRACT.md). Pilot targets are decision rules, not achieved results. Retain full failure denominators.
