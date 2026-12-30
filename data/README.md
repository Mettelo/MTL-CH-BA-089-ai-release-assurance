# Data acquisition

**Start with [Download and access guide](DOWNLOAD_GUIDE.md)** for file-specific steps, alternative routes and checks.

Included fictional case study, evidence register, control requirements, test results and decision scenarios. All metrics are scenario inputs, not real Mettelo product results.



- [product_case.md](samples/product_case.md)
- [control_requirements.csv](samples/control_requirements.csv)
- [evidence_register.csv](samples/evidence_register.csv)
- [test_results.csv](samples/test_results.csv)
- [decision_scenarios.csv](samples/decision_scenarios.csv)

**Required fields:** evidence_id, control_id, status, owner, observed_value, date, note; controls: control_id, domain, mandatory_gate, threshold, owner; test results: test_id, control_id, case_outcome; scenarios: scenario_id, changed_evidence, expected decision rule.

Keep originals under raw/ and working results under processed/. See [dictionary](DATA_DICTIONARY.md), [source register](SOURCE_REGISTER.md) and [manifest](metadata/SOURCE_MANIFEST.md). Use supplied fixture labels only for evaluation. No real client information. External files not bundled unless listed.
