# Data dictionary — initial contract

**Grain and source:** Included fictional case study, evidence register, control requirements, test results and decision scenarios. All metrics are scenario inputs, not real Mettelo product results.

**Expected fields:** evidence_id, control_id, status, owner, observed_value, date, note; controls: control_id, domain, mandatory_gate, threshold, owner; test results: test_id, control_id, case_outcome; scenarios: scenario_id, changed_evidence, expected decision rule.

Confirm the actual source columns and types. Complete this table for every required and derived field before implementation.

| Observed field | Meaning / unit | Source type | Working type | Null / unknown rule | Key / join role | Non-sensitive example |
|---|---|---|---|---|---|---|
| | | | | | | |

Profile counts, unique keys, missingness, unexpected types and exclusions. Distinguish source baseline exceptions from injected defects. Test oracle fields are never model inputs. See [metric definitions](../project/ACCEPTANCE_CRITERIA.md).
