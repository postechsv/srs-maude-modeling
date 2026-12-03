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
- 3_maude/model.maude and the files in 3_maude/model/, and 1_ir/static_comp.yaml and 1_ir/dynamic_comp.yaml, in the base version.
- To understand a feedback entry, if needed: the history/vN/ folder of its version.

# Output
runs/3_maude/model.maude and the files in runs/3_maude/model/ that it loads — Maude modules, laid out as Format 1 says.

# Common Conditions

## Format
1. Split the model into the following files, one module per file:
   - runs/3_maude/model/types.maude: omod TYPES — the sorts and their constructors, the set and list operations, and the functions of the IR with their equations. It is an omod so that the sort Oid is available; do not declare Oid yourself.
   - runs/3_maude/model/classes.maude: omod CLASSES, protecting TYPES — the classes and their Oid constructors, the messages (with the auxiliary messages of Additional Rule 6 and their equations), {_} when it is used, and valid.
   - runs/3_maude/model/rules/<message name>.maude: omod RULES-<message name>, protecting CLASSES — one file for each message that appears in precondition.msgs of some IR rule, holding the variables it needs and the Maude rules (and the equations of Additional Rule 7) converted from the IR rules whose precondition has that message. IR rules whose precondition has no message go to runs/3_maude/model/rules/internal.maude, omod RULES-INTERNAL.
   - runs/3_maude/model.maude: a load command for each file above with a path relative to model.maude, types.maude first, then classes.maude, then the rule files; then omod MODEL, protecting every RULES- module. Nothing else.
   Within a module, write sorts and constructors, classes, messages, operations, variables, equations, and rules in this order.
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
8. Preserve the variable names used in the IR exactly. Do not rename or abbreviate them. Write the names of classes, messages, functions, and constructors as in the IR but without _, because Maude reads _ in an operator name as an argument position and does not allow it in a class name (for example, Set_Value becomes SetValue); if two names become the same, keep them distinct.
9. At the top level of each side of a rule, write only objects and messages; do not wrap them in an operator or a function call. Inside attribute values and conditions, functions may be used.
10. Write the constraints declared in static_comp.yaml as one operation valid : Configuration -> Bool defined only by equations, so that valid of a configuration is false exactly when the configuration violates one of the constraints. Because object names are built from identities, a duplicated identity appears as two objects with the same name. Match such a pair with two different name variables and an equality condition, for example ceq valid(< item(code) : Item | > < item(otherCode) : Item | > C) = false if code == otherCode ., because two patterns with the same name do not match objects with attributes. When the model declares {_}, also declare valid : State -> Bool with the equation valid({ C }) = valid(C). Do not use valid in any rule.
11. Do not define an initial state. It is written separately.
12. Load the model in Maude with maude -no-banner runs/3_maude/model.maude < /dev/null and fix every error and warning before finishing. This loads every file of Format 1.

# Generation
1. Build the Maude model from the current IR.

# Revision
1. Take model.maude and the files in model/ from the base version, and edit them instead of writing new ones.
2. Compare static_comp.yaml and dynamic_comp.yaml of the base version with the current ones, and update the parts of the model files that convert an IR element (class, attribute, identity, enumeration, message, constraint, function, or rule) that was added, removed, or changed. Add or remove a rule file, and its load command and protecting line in model.maude, when a message gains its first rule or loses its last one.
3. Make sure none of the problems in feedback/maude_model.yaml appear in the result.
4. Change only the parts that steps 2 and 3 require and the parts those changes affect. Keep everything else unchanged.
5. Before finishing, check the whole result, not only the changed parts:
   - Each rule of the current Dynamic IR has exactly one Maude rule labeled with its id (an equation for a rule with reads_all), in the rule file of its message, and no other rule label exists.
   - Format 1 holds.
   - Each function and message of the current IR has exactly one declaration, and no declaration remains for an element the IR no longer has.
   - Content 12 holds.
