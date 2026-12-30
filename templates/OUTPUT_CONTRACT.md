# Exact submission output contract

Minimum required output fields and grain. CSV UTF-8 headers, JSONL one JSON object per line; rates 0–1 unless labelled percent; missing values blank/null with reason. These templates are not answers. Populate actual results. Other D1–D4 files in [deliverables](../project/DELIVERABLES.md) remain required.

| Output path | Required keys/columns | Grain |
| --- | --- | --- |
| analysis/traceability.csv | control_id,mandatory_gate,threshold,evidence_ids,observed_result,disposition,rationale,owner | 12 control rows |
| analysis/risk_register.csv | risk_id,control_id,risk,likelihood,impact,risk_score,mitigation,residual_likelihood,residual_impact,owner,due_date,evidence_required,status | one per identified risk |
| analysis/action_plan.csv | action_id,risk_id,control_id,action,owner,due_date,evidence_required,status | all unresolved action rows |
| outputs/scenario_decisions.csv | scenario_id,mandatory_failed,mandatory_missing,mandatory_passed,open_high_risks,decision,conditions,rationale | base plus four scenarios |


## Review
12 control assessments, 5 scenario decisions; no failed/missing mandatory gate approved; every unresolved action has owner, deadline and required evidence. No unsupported compliance claim.

Report scope, data and licence, methodology, measured results, failed checks, limitations and evidence-backed recommendation. Record actual tool version and rerun command. For source-restricted derived files provide reproducible build plus small approved evidence rather than republishing.
