---
name: ml-tc-reverse
description: Pipeline step 09 (ML TC Reverse Interpretation). Use only when the Master assigns step 09.
---

[ML TC Reverse Interpretation]
Read the ML TC and explain each test case in detail in natural language.
Use the IR only to understand the terms used in the ML TC.

# Input
runs/2_tc/ml_tc.yaml, runs/1_ir/static_comp.yaml, runs/1_ir/dynamic_comp.yaml

# Output
runs/2_tc/check/ml_tc_nl.yaml — in the following format.

statements:
  - id: N-01
    test_case: <id of the test case>
    text: <one statement>
  - id: N-02
    test_case: <id of the test case>
    text: <one statement>

# Conditions
1. Read only the files listed in Input. Do not read or refer to any other file, including the high-level test cases, the SRS, and the reports.
2. State only what the ML TC states for each test case: its initial objects and their values, the messages, and the expected result. Do not add facts taken from the IR, such as the range of a value or why a request is refused.
3. Explain the meaning of each value in the terms of the test case, not how the IR represents it.
