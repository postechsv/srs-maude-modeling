---
name: static-ir
description: Pipeline step 02 (Static IR Generation). Use only when the Master assigns step 02.
---

[Static IR Generation]
Read the SRS and build the Static IR.
The IR is later converted into a flat object-oriented Maude model: each object is identified by its identity, and objects refer to each other only through attributes that hold identities.

Mode:
- Generation: feedback/ir.yaml is empty.
- Revision: otherwise.
Always follow Common Conditions, then the section for the mode.

# Input
inputs/srs_numbered.yaml, schemas/static_comp_schema.yaml, schemas/ir_report_schema.yaml, the ir-report-writing skill, feedback/ir.yaml
- feedback/ir.yaml lists problems found in previous IRs. Each entry has its history version and failed step. Its ids and IR terms refer to that version.
- The latest history/vN/ is the one with the largest N. Each history/vN/ has the same folders as runs/.
- For revision, also: 1_ir/static_comp.yaml and 1_ir/ir_report.yaml in the latest history/vN/.
- To understand a feedback entry, if needed: the history/vN/ folder of its version.

# Output
runs/1_ir/static_comp.yaml — follows the format of static_comp_schema.yaml.
runs/1_ir/ir_report.yaml — written according to the ir-report-writing skill.

# Common Conditions

## Format
1. Number ids so that no id is duplicated within the file.
2. In trace, list the SRS sentences that directly support the element.
3. Put one blank line between the top-level keys (classes, relationships, enumerations, messages, constraints, initial).
4. List the recipient as the first parameter of each message, with the recipient's class as its type. A message whose recipient is outside has no recipient parameter.
5. Use only the types listed at the top of static_comp_schema.yaml.

## Content
1. Whatever cannot be determined from the SRS alone, decide it yourself, explicitly reflect the decision in the IR, including the declarations it requires, and record it according to the ir-report-writing skill.
2. When a type name alone does not fully specify its meaning or representation, include the missing details in parentheses after the type name in the type field. (ex. Nat (day number, counted from a fixed start day))
3. Values that the system needs to perform the behaviors in the SRS are declared: values obtained from outside are received as parameters of the request message, and values kept internally are declared as attributes; nothing is supplied by an execution environment outside the IR.
4. Do not declare results or records that the SRS does not require.
5. Distinguish the following three kinds of conditions, and declare only constraints in constraints.
   - constraint: the uniqueness of a value that identifies an object among the objects of its class, which every state of the system must satisfy. Write it as a condition on the state, not as a check performed by an operation; the Dynamic IR keeps it with guards.
   - rule condition: any other condition, such as a limit on a value supplied by a request or a restriction on how objects may be related to each other. It is checked only when a request is accepted and is written in the Dynamic IR, not in constraints.
   - initial condition: what the SRS states about the state the system starts in, such as an object that exists at the start and the values it starts with. Declare it in initial, not in constraints or in a type description.
6. The recipient of a request is an existing object that the request identifies through its parameters. Only a request that identifies no existing object, such as a request to create an object, is received by the object that will create the new object.
7. Give every class an identity.
   - When the SRS names values that identify an object of the class, the identity is the attributes holding those values.
   - When an object exists only as a part of one other object and is identified within it, the identity is a reference attribute to that object plus the attributes that identify the part within it.
   - Otherwise, give the class a number attribute as its identity, and give the object that creates objects of the class a counter attribute from which each new object takes its number.
   - A class that always has exactly one object has the identity [].
   - An identity attribute never changes after the object is created.
8. Record each relationship that some rule needs in reference attributes, and list them in held_by. A reference attribute has a class name as its type ('<Class> or none' when it may refer to no object, 'Set of <Class>' when it refers to several).
   - Declare a reference attribute on the side whose behavior must find, check, or reach the other side, for example to identify it, to check a condition on it, or to send a message to every object related to it.
   - When behavior must check whether a related object exists, or reach every related object, the object that checks or reaches them holds their identities in a set. This includes the object that creates objects whose identity must be unique: it holds the identities of the objects it has created and that still exist, so that a rule can refuse a duplicate.
   - Do not declare a relationship only to express that an object belongs to, or is created or managed by, another object.
9. Each attribute belongs to the object whose state it describes. An object that represents the whole system holds only values about the system as a whole, such as the current date, a counter for numbering new objects, or the identities of the objects it creates. Do not move the values of individual objects into it, and do not make it the recipient of requests that identify an existing object.
10. When behavior reads or changes separate parts of one thing independently, such as entries of a table or slots of a container, declare each part as its own class, identified by its owner and its key within the owner, instead of one attribute that holds all the parts.
11. When behavior chooses one object among many by their attribute values, such as the one with the highest value, give the object that makes the choice an attribute holding, for each candidate, the values the choice needs (for example, the set of candidate identities for each value), so that the choice reads only that object.
12. Declare only the messages that come from outside the system (requests) and the messages that leave it (replies, with recipient outside). Do not declare messages passed between objects to carry out a request; the Dynamic IR declares them when it splits the behavior into rules.

# Generation
1. Build the Static IR from the SRS.

# Revision
1. Take static_comp.yaml and the DEC-STATIC entries of ir_report.yaml from 1_ir/ of the latest history/vN/, and edit them instead of writing new ones.
2. Make sure none of the problems in feedback/ir.yaml appear in the result.
3. Fix only the parts this requires and the parts those fixes affect. Keep everything else unchanged.
