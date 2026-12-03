---
name: ml-tc-report-writing
description: ML TC Report Writing rules. Use only when a pipeline step's Input lists this skill.
---

[ML TC Report Writing]
Record in ml_tc_report.yaml what you wrote in the ML TC because it could not be determined from the high-level test cases alone.

# Output
runs/2_tc/ml_tc_report.yaml — follows the format of ml_tc_report_schema.yaml.

# Conditions
1. Write one entry per decision.
2. Number ids as DEC-MLTC-01, DEC-MLTC-02, ...
3. For a decision not reflected in the ML TC, leave target as an empty list.
4. Record every decision the ML TC makes that the high-level test case does not determine, however minor (for example, values, initial states, expected states, orderings, and so on). Write each as concretely as the ML TC, with the exact details the ML TC uses for it, and set target to every test case that uses it.
5. The decisions of Condition 4 include each of the following that the test case does not give:
   - which objects exist in an initial state, and that no other objects exist;
   - the value of every attribute of every object in an initial state;
   - every message, with its recipient and every argument, in order;
   - every value that an expected result states, such as the attribute values of a created object, a flag that is false in a reply, or that other objects stay unchanged;
   - which of several kinds is used.
   Write each message in full; do not summarize several messages by the values they range over. A value used the same way in several test cases may be recorded once, with all those test cases as targets.
