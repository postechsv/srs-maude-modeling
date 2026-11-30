---
name: maude-model
description: Pipeline step 11 (Maude Conversion). Use only when the Master assigns step 11.
---

[Maude Conversion]
Convert the Static IR and the Dynamic IR into a Maude model.

Mode:
- Revision: the last entry of feedback/maude_model.yaml has the same version as the latest history/vN/.
- Generation: otherwise.
Check only that version to choose the mode. Always follow Common Conditions, then the section for the mode.

# Input
runs/static_comp.yaml, runs/dynamic_comp.yaml, docs/maude_oo_rule_form.md, the maude-reference skill, feedback/maude_model.yaml
- feedback/maude_model.yaml: problems found in previous Maude models. Each entry has its history version and failed step. Its ids and IR terms refer to that version.
- The latest history/vN/ is the one with the largest N.
For revision, also:
- model.maude in the latest history/vN/.
- To understand a feedback entry, if needed: the history/vN/ folder of its version.

# Output
runs/model.maude — a Maude object-oriented module.

# Common Conditions

## Format
1. Order the module as follows: sorts and constructors, classes, messages, operations, variables, equations, rules. Write all rules at the end.
2. Group the equations by purpose, and put a comment line naming the group before each group.
3. Write each rule as follows: the label line; the left-hand side with messages first and then objects, one message or object per line; => on its own line; the right-hand side in the same way; and, for crl, the condition on its own line starting with if.
4. When an equation does not fit on one line, start = on a new line. For ceq, put the condition on its own line starting with if.

## Content
1. Read docs/maude_oo_rule_form.md first and follow it with priority. For any other syntax you need, refer to the maude-reference skill.
2. Convert each rule so that precondition.msgs and precondition.objects become the left-hand side, guard becomes the condition, and postcondition.msgs, postcondition.objects, and postcondition.common become the right-hand side. Use rl when guard is empty, and crl otherwise.
4. Use the rule id as the rule label.
5. Preserve the variable names used in the IR exactly. Do not rename or abbreviate them.
6. Represent the messages declared in static_comp.yaml as Maude messages of sort Msg.
7. Do not define an initial state. It is written separately.
8. At the top level of each side of a rule, write only objects and messages; do not wrap them in a function call. Inside attribute values and conditions, functions may be used.
   - Exception: for objects whose number is not fixed, which the Dynamic IR does not list in one rule, declare a whole-state operator {_} : Configuration -> State and use it only in equations, never in rules.
     - For a rule that sends a notice, put on its right-hand side an auxiliary message that carries the notice's parameters without a recipient. Write an equation on {_} that replaces it with the declared notice message, one for each affected object, with that object as the recipient.
     - For a request that only reads such objects, write an equation on {_} instead of a rule, as an exception to condition 2. The equation replaces the request with its result message, calculated as postcondition.common describes.
     - For a rule whose guard requires that no object of such a kind exists, add to an object that the rule already includes an attribute that holds the identities of those objects, and check the guard on that attribute. Build the identities of those objects from the values the guard compares, and update the attribute in every rule that creates or removes them. This attribute need not be declared in static_comp.yaml.
     - You may declare auxiliary messages and operations that static_comp.yaml does not declare, as long as no rule receives them; only equations may consume them.
10. Write the constraints declared in static_comp.yaml as one operation valid : Configuration -> Bool defined only by equations, so that valid of a configuration is false exactly when the configuration violates one of the constraints. Do not use valid in any rule.

# Generation
1. Build the Maude model from the current IR. Do not use feedback/maude_model.yaml.

# Revision
1. Take model.maude from the latest history/vN/, and edit it instead of writing a new one.
2. Make sure none of the problems in feedback/maude_model.yaml appear in the result.
3. Fix only the parts this requires and the parts those fixes affect. Keep everything else unchanged.
