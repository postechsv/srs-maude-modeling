---
name: maude-property
description: Pipeline step 13 (Maude Property Generation). Use only when the Master assigns step 13.
---

[Maude Property Generation]
Write the test of each ML test case as Maude search commands.

Mode:
- Revision: some history/vN/ contains 3_maude/property.maude. Each history/vN/ has the same folders as runs/. The base version is the largest such N.
- Generation: otherwise.
Always follow Common Conditions, then the section for the mode.

# Input
runs/2_tc/ml_tc.yaml, runs/3_maude/model.maude, runs/3_maude/initial_state.maude, the maude-reference skill, feedback/property.yaml
- runs/3_maude/model.maude loads the files in runs/3_maude/model/. Read them as part of the model; in this skill, model.maude means model.maude together with those files.
- feedback/property.yaml: problems found in previous properties. Each entry has its history version and failed step. Its ids and IR terms refer to that version.
For revision, also:
- 3_maude/property.maude, and 2_tc/ml_tc.yaml, 3_maude/model.maude with 3_maude/model/, and 3_maude/initial_state.maude, in the base version.
- To understand a feedback entry, if needed: the history/vN/ folder of its version.

# Output
runs/3_maude/property.maude — for each test case, one reduce command for valid of its initial state, followed by its search commands.

# Common Conditions
1. For each test case, start from init-<test case id>. Construct the test using the initial state and the requests required by the scenario. Do not duplicate requests already included in the initial state, and preserve any ordering required by the scenario: a request that must come after another is added to a state reached after the earlier one has been processed, by a search to that state followed by a search from it.
2. Before each search command, write a comment with the test case id and whether the test passes when a solution is found or when no solution is found.
3. Do not modify model.maude or initial_state.maude, and do not add new behavior.
4. Use =>* to search for violations of prohibitions or invariants. When checking results after all requests have been processed, explicitly require that no scenario request remains; use =>! only if the scenario also requires a terminal state.
   - To check that a request is refused, search for a reachable state in which its effect appears, which passes when no solution is found. Do not check a refusal with a search that its own start state already satisfies. A later stage of the scenario starts from the state before the refused request, without that request.
5. Before the searches of each test case, write red valid(init-<test case id>) . so that the output shows whether the initial state satisfies the constraints. Then write one search from init-<test case id> for a reachable state whose valid is false, with a comment that the test passes when no solution is found. This search is part of every test case.
6. A request that only reads, and that model.maude answers with an equation, is answered as soon as it is present. When the scenario places it after other requests, add it to a state reached after those requests, not to the initial state.
7. Write every search at the object level, in the module of initial_state.maude. Do not use the META-LEVEL module, metaSearch, or metaParse.
8. Start the file with set show advisories off .

# Generation
1. Build the search commands from the current ML TC, model.maude, and initial_state.maude.

# Revision
1. Take property.maude from the base version, and edit it instead of writing a new one.
2. Compare ml_tc.yaml, model.maude, and initial_state.maude of the base version with the current ones, and update the commands of every test case whose ML TC or initial state changed, and every command that uses an element of model.maude that was added, removed, or changed.
3. Make sure none of the problems in feedback/property.yaml appear in the result.
4. Change only the parts that steps 2 and 3 require and the parts those changes affect. Keep everything else unchanged.
5. Before finishing, check the whole result, not only the changed parts:
   - Each test case in runs/2_tc/ml_tc.yaml has its reduce command and at least one search, and no command remains for another test case.
   - The file loads after initial_state.maude without parse errors.
