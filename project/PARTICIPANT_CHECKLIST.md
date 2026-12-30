# Start here — participant checklist

## 1. Input setup
Clone the repository or use Code → Download ZIP and extract. Open terminal in folder containing README.md. All default data available locally in this repository after clone/ZIP or local preparation. No external data download needed.

| Required file | Format | Minimum input count/check |
| --- | --- | --- |
| data/samples/product_case.md | text | 1 |
| data/samples/control_requirements.csv | csv | 12 |
| data/samples/evidence_register.csv | csv | 24 |
| data/samples/test_results.csv | csv | 7 |
| data/samples/decision_scenarios.csv | csv | 4 |


Optional Python 3.11+ standard-library helper: `python scripts/check_inputs.py`. No packages required for this input check. It opens inputs, checks required fields/counts and prints SHA-256; never overwrites. Non-coding participants can inspect files manually. A failed input check is a blocker; follow [download guide](../data/DOWNLOAD_GUIDE.md). Complete source manifest, including licence and actual counts. 

## 2. Work sequence
Open product case, controls, evidence, test results and scenarios in Excel/Calc. Link all 12 controls to 24 evidence records using control_id; apply thresholds rather than status alone. Define risk scale and high-risk threshold. Mandatory failed/missing gate always vetoes; evaluate base plus S01–S04 independently. Produce editable workbook and decision memo.

## 3. Deliver evidence
[Detailed deliverables](DELIVERABLES.md), [exact output contract](../templates/OUTPUT_CONTRACT.md), [acceptance criteria](ACCEPTANCE_CRITERIA.md). Submit editable work and actual test results, not just screenshots or empty templates. Record errors, never invent results.

## 4. Completion gate
12 control assessments, 5 scenario decisions; no failed/missing mandatory gate approved; every unresolved action has owner, deadline and required evidence. No unsupported compliance claim.

[Assessment rubric](ASSESSMENT_RUBRIC.md). Honest below-pilot outcomes may complete the evaluation; unresolved input, mandatory safety and reproducibility failures cannot count as passes.
