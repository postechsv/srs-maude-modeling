---
name: maude-verdict
description: Pipeline step 15 (Maude Test Verdict). Use only when the Master assigns step 15.
---

[Maude Test Verdict]
Decide the result of each test case from the Maude output, and find which file causes each failure.

# Input
runs/1_ir/static_comp.yaml, runs/1_ir/dynamic_comp.yaml, runs/2_tc/ml_tc.yaml, runs/3_maude/model.maude, runs/3_maude/initial_state.maude, runs/3_maude/property.maude, runs/3_maude/check/maude_output.txt
- runs/3_maude/model.maude loads the files in runs/3_maude/model/. Read them as part of the model; in this skill, model.maude means model.maude together with those files.

# Output
runs/3_maude/check/maude_result.yaml — in the following format. Write failures only when pass is false.

pass: <true | false>
failures:
  - id: <id of the high-level test case>
    kind: <violation | inconclusive | error>
    source: <ir | model.maude | initial_state.maude | property.maude>   # not for inconclusive
    reason: <what the test expected, what happened instead, and why source causes it>

# Conditions
1. Decide each test by the pass criterion written in the comment before its search in property.maude.
2. For a test that passes when no solution is found, require exhaustive completion of the search without a depth limit. A search that found no solution does not establish a pass if it timed out, was interrupted, or was limited in depth.
3. A test whose reduce of valid for its initial state does not give true does not pass, whatever its searches give. A test whose search for a state with valid false finds a solution does not pass either: some rule leads to a state that violates a constraint.
4. List each test that does not pass in failures with one of the following kinds:
   - violation: the search was executed, and its result contradicts the pass criterion.
   - inconclusive: the search was executed but did not complete, for example because of a timeout, interruption, or depth limit.
   - error: Maude did not execute the search, for example because of a parse error, or property.maude has no search for the test, or valid of the initial state is not true.
5. For a violation or an error, find the first file, in the order below, that does not do its part, and write it in source:
   - initial_state.maude: the initial state does not match the scenario of the test case in ml_tc.yaml, or does not satisfy valid.
   - property.maude: the search does not express the scenario and the expected result of the test case in ml_tc.yaml, or does not parse.
   - model.maude: model.maude does not do what the IR rules and functions say, for example a rule or equation that differs from its IR rule, is missing, or does not parse.
   - ir: model.maude does what the IR says, and the IR itself leads to the result, for example because a rule is missing, a guard is wrong, or a rule has a different effect.
