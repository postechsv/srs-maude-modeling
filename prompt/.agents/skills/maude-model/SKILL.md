---
name: maude-model
description: Pipeline step 11 (Maude Conversion). Use only when the Master assigns step 11.
---

[Maude Conversion]
Convert the Static IR and the Dynamic IR into a Maude model.
The conversion is one to one: the IR already contains every design decision, so do not add, remove, split, or merge behavior.

Mode:
- Revision: some history/vN/ contains 3_maude/model.maude. Each history/vN/ has the same folders as runs/. The base version is the largest such N.
- Generation: otherwise.
Always follow Common Conditions, then the section for the mode.

# Input
runs/1_ir/static_comp.yaml, runs/1_ir/dynamic_comp.yaml, docs/maude_oo_rule_form.md, the maude-reference skill, feedback/maude_model.yaml
- feedback/maude_model.yaml: problems found in previous Maude models. Each entry has its history version and failed step. Its ids and IR terms refer to that version.
For revision, also:
- 3_maude/model.maude, and 1_ir/static_comp.yaml and 1_ir/dynamic_comp.yaml, in the base version.
- To understand a feedback entry, if needed: the history/vN/ folder of its version.

# Output
runs/3_maude/model.maude — a Maude object-oriented module.

# Common Conditions

## Format
1. Order the module as follows: sorts and constructors, classes, messages, operations, variables, equations, rules. Write all rules at the end.
2. Group the equations by purpose, and put a comment line naming the group before each group.
3. Write each rule as follows: the label line; the left-hand side with messages first and then objects, one message or object per line; => on its own line; the right-hand side in the same way; and, for crl, the condition on its own line starting with if.
4. When an equation does not fit on one line, start = on a new line. For ceq, put the condition on its own line starting with if.

## Content
1. Read docs/maude_oo_rule_form.md first and follow it with priority. For any other syntax you need, refer to the maude-reference skill.
2. Convert each IR rule into exactly one Maude rule labeled with the rule id: precondition.msgs and precondition.objects become the left-hand side, guard becomes the condition, and postcondition.msgs and postcondition.objects become the right-hand side. Use rl when guard is '' and crl otherwise. Only a rule with reads_all becomes an equation instead (Additional Rule 7).
3. In the right-hand side, write each kept object with only its changed attributes, write each created object with all its attributes, and leave out each removed object. Write a message with for_each as its auxiliary message (Additional Rule 6).
4. Declare each class with its attributes other than its identity attributes, and its Oid constructor (Additional Rule 4). Write each identity expression <Class>(<values>) of the IR with that constructor. When an identity expression in precondition.objects contains a function call, which Maude cannot match, write that argument as a new variable in the object name and add to the condition that the variable equals the function call.
5. Represent the types as follows: String, Nat, Int, and Bool by the predefined sorts; each enumeration by a sort with one constant constructor per literal; a reference to an object by Oid; '<type> or none' by a sort containing that type and one constant for none; 'Set of <type>' and 'List of <type>' by a sort with an associative (and, for a set, commutative) constructor with an identity constant. Define the set and list operations of the expression notation by equations.
6. Represent the messages declared in static_comp.yaml as Maude messages of sort Msg, with the parameters in the declared order.
7. Declare each function under functions as an operation with the same name, defined by equations that follow its definition. Use only the functions of the IR and the operations that the expression notation needs.
8. Preserve the variable names used in the IR exactly. Do not rename or abbreviate them.
9. At the top level of each side of a rule, write only objects and messages; do not wrap them in an operator or a function call. Inside attribute values and conditions, functions may be used.
10. Write the constraints declared in static_comp.yaml as one operation valid : Configuration -> Bool defined only by equations, so that valid of a configuration is false exactly when the configuration violates one of the constraints. Because object names are built from identities, a duplicated identity appears as two objects with the same name. Match such a pair with two different name variables and an equality condition, for example ceq valid(< item(code) : Item | > < item(otherCode) : Item | > C) = false if code == otherCode ., because two patterns with the same name do not match objects with attributes. When the model declares {_}, also declare valid : State -> Bool with the equation valid({ C }) = valid(C). Do not use valid in any rule.
11. Do not define an initial state. It is written separately.
12. Load the model in Maude with maude -no-banner runs/3_maude/model.maude < /dev/null and fix every error and warning before finishing.

# Generation
1. Build the Maude model from the current IR.

# Revision
1. Take model.maude from the base version, and edit it instead of writing a new one.
2. Compare static_comp.yaml and dynamic_comp.yaml of the base version with the current ones, and update the parts of model.maude that convert an IR element (class, attribute, identity, enumeration, message, constraint, function, or rule) that was added, removed, or changed.
3. Make sure none of the problems in feedback/maude_model.yaml appear in the result.
4. Change only the parts that steps 2 and 3 require and the parts those changes affect. Keep everything else unchanged.
5. Before finishing, check the whole result, not only the changed parts:
   - Each rule of the current Dynamic IR has exactly one Maude rule labeled with its id (an equation for a rule with reads_all), and no other rule label exists.
   - Each function and message of the current IR has exactly one declaration, and no declaration remains for an element the IR no longer has.
   - Content 12 holds.
