---
name: initial-state
description: Pipeline step 12 (Initial State Generation). Use only when the Master assigns step 12.
---

[Initial State Generation]
Write the initial state of each ML test case in Maude.

Mode:
- Revision: some history/vN/ contains 3_maude/initial_state.maude. Each history/vN/ has the same folders as runs/. The base version is the largest such N.
- Generation: otherwise.
Always follow Common Conditions, then the section for the mode.

# Input
runs/2_tc/ml_tc.yaml, runs/3_maude/model.maude, the maude-reference skill, feedback/initial_state.yaml
- runs/3_maude/model.maude loads the files in runs/3_maude/model/. Read them as part of the model; in this skill, model.maude means model.maude together with those files.
- feedback/initial_state.yaml: problems found in previous initial states. Each entry has its history version and failed step. Its ids and IR terms refer to that version.
For revision, also:
- 3_maude/initial_state.maude, and 2_tc/ml_tc.yaml and 3_maude/model.maude with 3_maude/model/, in the base version.
- To understand a feedback entry, if needed: the history/vN/ folder of its version.

# Output
runs/3_maude/initial_state.maude — a module importing the module in model.maude, defining one initial state per test case named init-<test case id>.

# Common Conditions
1. Construct the initial state from the scenario, without assuming the expected outcome of the actions being tested.
   - Include in the initial state the objects the scenario starts with, and only the requests the scenario lets be processed in any order from the start. When the scenario requires a request to be processed after another one, leave the later request out; the property adds it to a state reached after the earlier one.
2. Do not modify the model or add new behavior.
3. Name every object with the Oid constructors of model.maude, and keep references consistent: an attribute that holds the names of related objects holds exactly the names of the objects that the scenario relates to it.
4. When model.maude declares the whole-state operator {_}, write each initial state as {_} applied to its configuration.
5. Every initial state must satisfy valid. Check it with reduce in Maude, and fix the initial state when the result is not true.

# Generation
1. Build the initial states from the current ML TC and model.maude.

# Revision
1. Take initial_state.maude from the base version, and edit it instead of writing a new one.
2. Compare ml_tc.yaml and model.maude of the base version with the current ones, and update the initial state of every test case whose ML TC changed, and every part that uses a sort, constructor, class, attribute, or message of model.maude that was added, removed, or changed.
3. Make sure none of the problems in feedback/initial_state.yaml appear in the result.
4. Change only the parts that steps 2 and 3 require and the parts those changes affect. Keep everything else unchanged.
5. Before finishing, check the whole result, not only the changed parts:
   - There is exactly one initial state for each test case in runs/2_tc/ml_tc.yaml, and no other initial state.
   - The module loads without errors or warnings, and valid of every initial state reduces to true.
