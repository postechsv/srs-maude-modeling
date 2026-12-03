---
name: ml-tc
description: Pipeline step 07 (ML TC Generation). Use only when the Master assigns step 07.
---

[ML TC Generation]
Rewrite each high-level test case in natural language, using the terms of the IR.

Mode:
- Revision: some history/vN/ contains 2_tc/ml_tc.yaml. Each history/vN/ has the same folders as runs/. The base version is the largest such N.
- Generation: otherwise.
Always follow Common Conditions, then the section for the mode.

# Input
inputs/hl_tc.yaml, runs/1_ir/static_comp.yaml, runs/1_ir/dynamic_comp.yaml, schemas/ml_tc_report_schema.yaml, the ml-tc-report-writing skill, feedback/ml_tc.yaml
- feedback/ml_tc.yaml: problems found in previous ML TCs. Each entry has its history version and failed step. Its ids and IR terms refer to that version.
For revision, also:
- 2_tc/ml_tc.yaml and 2_tc/ml_tc_report.yaml, and 1_ir/static_comp.yaml and 1_ir/dynamic_comp.yaml, in the base version.
- To understand a feedback entry, if needed: the history/vN/ folder of its version.

# Output
runs/2_tc/ml_tc.yaml — in the following format.

- id: <id of the high-level test case>
  scenario: <the scenario, in the terms of the IR>
  expected: <the expected result, in the terms of the IR>

runs/2_tc/ml_tc_report.yaml — written according to the ml-tc-report-writing skill.

# Common Conditions
1. Read only the files listed in Input.
2. Use only expressions defined in the IR. Do not create new expressions.

# Generation
1. Build the ML TC from the high-level test cases and the current IR.

# Revision
1. Take ml_tc.yaml and ml_tc_report.yaml from the base version, and edit them instead of writing new ones.
2. Compare static_comp.yaml and dynamic_comp.yaml of the base version with the current ones, and update every test case whose scenario or expected result uses an IR element (class, attribute, message, enumeration literal, rule, or function) that was added, removed, or changed.
3. Make sure none of the problems in feedback/ml_tc.yaml appear in the result.
4. Change only the parts that steps 2 and 3 require and the parts those changes affect. Keep everything else unchanged.
5. Before finishing, check the whole result, not only the changed parts:
   - There is exactly one entry for each test case in inputs/hl_tc.yaml, and no other entry.
   - Every IR term in the result exists in the current IR.
