---
name: ml-tc-verdict-b
description: Pipeline step 10b (ML TC Verdict B: HL TC ⊆ ml_tc_nl.yaml). Use only when the Master assigns step 10b.
---

[ML TC Verdict B: HL TC ⊆ ml_tc_nl.yaml]
Check whether everything the high-level test cases state is contained in ml_tc_nl.yaml.
A statement is each item under statements in ml_tc_nl.yaml.

# Input
inputs/hl_tc.yaml, runs/2_tc/check/ml_tc_nl.yaml

# Output
runs/2_tc/check/ml_tc_verdict_b.yaml — in the following format.

pass: <true only if every test case is supported; otherwise false>
results:
  - id: <test case id>
    evidence: [<N ids that this test case matches>]
    supported: <true | false>
    reason: <in detail, whether supported is true or false: split the test case into its parts, and for each part, quote the exact phrase in a statement that supports it, name that statement, and explain how the phrase supports the part, including any difference in wording or scope; when supported is false, state which part no statement supports or which part is stated differently>

# Conditions
1. Read only the files listed in Input. Do not read or refer to any other file, including the ML TC, the IR, the SRS, and the ML TC report.
2. Check every test case of hl_tc.yaml in order.
3. A test case is supported if everything that its scenario and its expected result state semantically matches what the statements for that test case state. List all the statements it matches in evidence. If any part of the test case matches no statement, set supported to false.
4. If no statement matches the test case, write evidence: [] and set supported to false.
5. Check only the parts of a test case that state what data the system holds, what it does, or what must hold. A part that only gives the purpose or background of something, a name the test case uses for it (such as a method or type name), or the role of whoever makes a request, and states nothing about the data or behavior, is not checked. Write in reason which parts are not checked and why. A test case no part of which is checked is supported, with evidence: [], in place of Condition 4.
