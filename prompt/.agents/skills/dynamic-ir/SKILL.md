---
name: dynamic-ir
description: Pipeline step 03 (Dynamic IR Generation). Use only when the Master assigns step 03.
---

[Dynamic IR Generation]
Read the SRS and build the Dynamic IR.

Mode:
- Generation: feedback/ir.yaml is empty.
- Revision: otherwise.
Always follow Common Conditions, then the section for the mode.

# Input
inputs/srs_numbered.yaml, runs/static_comp.yaml, schemas/static_comp_schema.yaml, schemas/dynamic_comp_schema.yaml, schemas/ir_report_schema.yaml, the ir-report-writing skill, feedback/ir.yaml
- feedback/ir.yaml lists problems found in previous IRs. Each entry has its history version and failed step. Its ids and IR terms refer to that version.
- The latest history/vN/ is the one with the largest N.
- For revision, also: dynamic_comp.yaml and ir_report.yaml in the latest history/vN/.
- To understand a feedback entry, if needed: the history/vN/ folder of its version.

# Output
runs/dynamic_comp.yaml — follows the format of dynamic_comp_schema.yaml.
runs/static_comp.yaml — updated only when Content 2 adds a message.
runs/ir_report.yaml — written according to the ir-report-writing skill.

# Common Conditions

## Format
1. Number ids so that no id is duplicated within the file.
2. In trace, list the SRS sentences that directly support the rule.
3. Use names, types, and terminology consistent with static_comp.yaml.
4. If a category requested by the template has no applicable elements, explicitly state that there are none rather than inventing elements to fill it.
5. If there is no additional condition beyond the precondition match, leave guard as an empty string instead of filling its sentence template.
6. Use descriptive variable names that clearly indicate what each variable represents. Distinguish individual objects from collections, and distinguish input, existing, and resulting values where relevant. Avoid single-letter variable names and abbreviations.
7. Start each sentence on a new line within each field, keeping all lines of the field value at the same indentation level.
8. Put one blank line between rules.

## Content
1. Each rule must describe one atomic state transition. Keep all effects that must occur together within the same rule. For the same message, use separate rules when different conditions lead to different effects.
   - Exception: when a request reads or affects every object that refers to a given object, or every object of a class, and the number of such objects is not fixed, do not list those objects in one rule.
     - If the request changes them, the rule applies the effect on the object the request identifies and sends a notice message that identifies it. The notice is delivered to each affected object, and for each class of such objects, a separate rule applies the effect on the object that receives the notice. If that effect in turn affects further objects in the same way, its rule also sends a notice.
     - If the request only reads them, the rule changes no object, and postcondition.common describes how its result is calculated from those objects.
     - Because the effects are split, an object can remain for a while after an object it refers to is removed, until its notice is processed. So when a rule relies on an existing object that refers to other objects, its precondition also includes the objects it refers to.
2. Use only the classes, attributes, relationships, enumerations, and messages declared in static_comp.yaml. Do not introduce new ones, except messages: when a rule needs a message that static_comp.yaml does not declare, add its declaration to runs/static_comp.yaml following static_comp_schema.yaml, with an id not used in that file, and record the decision according to the ir-report-writing skill.
   - Within these elements, resolve any ambiguity in the SRS and make all additional decisions needed to translate the IR into Maude without further design decisions. Explicitly reflect these decisions in the IR and record them according to the ir-report-writing skill.
3. Using the definitions in static_comp.yaml, write each field in natural language following the sentence templates in dynamic_comp_schema.yaml. Replace every bracketed placeholder with concrete information. Write precondition, guard, and postcondition in sufficient detail to construct the Maude LHS, condition, and RHS, respectively, without inferring missing information from the other fields.
4. For each object, mention only the attributes the rule reads or changes. Attributes not mentioned remain unchanged.
5. Keep the definitions of shared state structures and elements consistent across all rules.
6. Describe postcondition as the resulting state and its values, not as a sequence of processing steps.
7. Do not introduce separate failure-handling rules unless explicitly required by the SRS. Express prohibitions and restrictions as guards of the corresponding operation rules, so that a prohibited request does not apply the rule. Do not restate or check the constraints declared in static_comp.yaml in any rule.
8. In postcondition.common, write only how each calculated value used in the rule is calculated.

# Generation
1. Build the Dynamic IR from the SRS.

# Revision
1. Take dynamic_comp.yaml and the DEC-DYNAMIC entries of ir_report.yaml from the latest history/vN/, and edit them instead of writing new ones.
2. Make sure none of the problems in feedback/ir.yaml appear in the result.
3. Fix only the parts this requires, the parts those fixes affect, and the parts that no longer match runs/static_comp.yaml. Keep everything else unchanged.
