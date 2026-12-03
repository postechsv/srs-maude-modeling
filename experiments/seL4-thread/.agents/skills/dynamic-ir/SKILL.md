---
name: dynamic-ir
description: Pipeline step 03 (Dynamic IR Generation). Use only when the Master assigns step 03.
---

[Dynamic IR Generation]
Read the SRS and build the Dynamic IR.
Each rule of the Dynamic IR becomes exactly one rule of a flat object-oriented Maude model, with no further design: its precondition is the left-hand side, its guard is the condition, and its postcondition is the right-hand side.

Mode:
- Generation: feedback/ir.yaml is empty.
- Revision: otherwise.
Always follow Common Conditions, then the section for the mode.

# Input
inputs/srs_numbered.yaml, runs/1_ir/static_comp.yaml, schemas/static_comp_schema.yaml, schemas/dynamic_comp_schema.yaml, schemas/ir_report_schema.yaml, the ir-report-writing skill, feedback/ir.yaml
- feedback/ir.yaml lists problems found in previous IRs. Each entry has its history version and failed step. Its ids and IR terms refer to that version.
- The latest history/vN/ is the one with the largest N. Each history/vN/ has the same folders as runs/.
- For revision, also: 1_ir/dynamic_comp.yaml and 1_ir/ir_report.yaml in the latest history/vN/.
- To understand a feedback entry, if needed: the history/vN/ folder of its version.

# Output
runs/1_ir/dynamic_comp.yaml — follows the format of dynamic_comp_schema.yaml.
runs/1_ir/static_comp.yaml — updated only when Content 2 adds or removes a message.
runs/1_ir/ir_report.yaml — written according to the ir-report-writing skill.

# Common Conditions

## Format
1. Number ids so that no id is duplicated within the file.
2. In trace, list the SRS sentences that directly support the rule or function.
3. Use names, types, and terminology consistent with static_comp.yaml.
4. Write each message and each object on one line, in the flow style of dynamic_comp_schema.yaml. When a list has no element, write [].
5. If there is no additional condition beyond the precondition match, write guard: ''.
6. Use descriptive variable names that clearly indicate what each variable represents. Distinguish individual objects from collections, and distinguish input, existing, and resulting values where relevant. Avoid single-letter variable names and abbreviations.
7. Write every guard, argument, attribute value, and definition only in the expression notation of dynamic_comp_schema.yaml.
8. Put one blank line between rules.

## Content
1. Each rule must describe one atomic state transition. Keep all effects that must occur together within the same rule. For the same message, use separate rules when different conditions lead to different effects, and state in summary which case each rule covers.
2. Use only the classes, attributes, relationships, enumerations, and messages declared in static_comp.yaml. Do not introduce new ones, except messages passed between objects: when a rule needs such a message, add its declaration to runs/1_ir/static_comp.yaml following static_comp_schema.yaml, with an id not used in that file, and record the decision according to the ir-report-writing skill. When a message passed between objects that static_comp.yaml declares is sent by no rule, remove its declaration and record that. Every message in static_comp.yaml is received by some rule, or has recipient outside and is sent by some rule.
   - Within these elements, resolve any ambiguity in the SRS and make all additional decisions needed to translate the IR into Maude without further design decisions. Explicitly reflect these decisions in the IR and record them according to the ir-report-writing skill.
3. Objects in a rule:
   - precondition.objects lists the recipient of the message in precondition.msgs, and otherwise exactly the objects whose attributes the rule reads or changes and the objects it removes. The rule applies only when every listed object exists, and the listed objects are always different objects.
   - Refer to each object by its identity: an argument of a message, a value of a reference attribute of another listed object, or an identity expression built from values already bound in the rule. Do not find an object by the value of an attribute that is not part of its identity.
   - When two identities in a rule can denote the same object, for example the requester and the target of a request, decide whether that case is allowed. If it is, write a separate rule for it in which that object is listed once. If it is not, no rule covers it.
   - Do not list an object that may not exist. When the effect depends on whether a related object exists, write one rule per case, and tell the cases apart by the value of a reference attribute of a listed object (none, or an empty set, when there is no related object).
   - List an object that represents the whole system only when the rule reads or changes one of its values.
4. Objects whose number is not fixed:
   - When a request affects every object in a set of identities held by a listed object, do not list those objects. The rule applies its effect on the listed objects and sends a notice to each of those identities with for_each. For each class of receivers, a separate rule applies the effect on the receiver. If that effect in turn affects further objects in the same way, its rule also sends notices.
   - When a request only reads objects and its reply leaves the system, reach the objects through the identities that listed objects hold: send a notice to each with for_each, and let each receiver's rule send its part of the reply, and notices to the objects it holds when the reply needs them. Use reads_all only when no object holds the identities of the objects the reply needs: list those classes in reads_all; the rule changes no object, and its reply is computed from those objects with the functions declared under functions. A rule with reads_all never sends a message that leads to a change of an object.
   - Do not split a choice into a rule that reads all objects and a later rule that records the result: requests processed in between make the recorded result stale. Make the choice in the rule that changes the choosing object, from the values that object holds (static_comp.yaml, Content 11), and keep those values up to date: each rule that changes a value the choice needs also lists the choosing object, updates the held values, and makes the choice again in the same rule. Only when the choosing object may not exist does the rule send it a notice instead, and the rule for that notice does the same.
   - Because the effects are split, an object can remain for a while after an object that it refers to is removed, until the notice to the remaining object is processed. So when a rule relies on an existing object that refers to other objects, the rule's precondition also lists those referred-to objects. A notice to an object that no longer exists is not processed.
5. Keep references consistent. When a rule creates or removes an object, it also updates, in the same rule, the reference attributes of the listed objects that hold or must hold the identity of the created or removed object. Each other object that holds the identity of a removed object receives a notice, and the rule for that notice either removes that identity from the receiver's reference attribute or removes the receiver itself. In a rule that removes an object, list another holder only when it cannot already have been removed; otherwise send it a notice, so that the removal never waits for an object that may be gone.
6. For each object in precondition.objects, write only the attributes the rule reads. Read identity attributes through the identity, not under attributes: write the id as an identity expression, such as Item(code), or use <identity>.<identity attribute>. For a kept object in postcondition.objects, write only the attributes the rule changes; the others remain unchanged. For a created object, write every attribute except its identity attributes, whose values are given by its identity expression.
7. Declare under functions every operation used in guards and values that the notation does not define, with an exact definition. Keep the definitions of shared functions consistent across all rules.
8. Do not introduce separate failure-handling rules unless explicitly required by the SRS; for error replies the SRS requires, follow Content 9. Express prohibitions and restrictions as guards of the corresponding operation rules, so that a prohibited request does not apply the rule.
   - Every limit that static_comp.yaml gives on the value of a message parameter, in its type or elsewhere, is a guard of every rule for that message.
   - No rule may lead to a state that violates a constraint of static_comp.yaml. A rule that creates an object, or changes a value that a constraint covers, has a guard over the values of its listed objects that keeps the constraint, for example that the identity of the new object is not in the set of identities its creator holds. Do not read other objects of the class to check a constraint.
9. Error replies. When the SRS states that a request is answered with an error in some cases:
   - Declare under functions a function that returns the set of errors that apply to the request, computed from the message arguments and the values of the listed objects. The set contains an error exactly when a condition that the SRS gives for that error holds. When several errors can apply at once and the SRS does not say which one is returned, the set contains all of them. Requests whose checks are the same share one function.
   - The rule that performs the request has, as part of its guard, that this set is {}.
   - For each error that the request can return, write one rule whose guard is <error> in <the function call>. The rule sends the error reply and changes nothing else, unless the SRS states otherwise. Do not write separate rules for different causes of the same error, or for different values of a message argument, such as which operation is requested, that give the same error reply.
   - Rules that list different objects, as Content 3 requires, are still separate rules. Each of them calls a function over the values that it has, for example whether an identity is in a set that a listed object holds.

# Generation
1. Build the Dynamic IR from the SRS.

# Revision
1. Take dynamic_comp.yaml and the DEC-DYNAMIC entries of ir_report.yaml from 1_ir/ of the latest history/vN/, and edit them instead of writing new ones.
2. Make sure none of the problems in feedback/ir.yaml appear in the result.
3. Fix only the parts this requires, the parts those fixes affect, the parts that no longer match runs/1_ir/static_comp.yaml, and the parts that do not follow the Common Conditions. Keep everything else unchanged.
