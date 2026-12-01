---
name: ir-verdict-b
description: Pipeline step 06b (IR Verdict B: SRS ⊆ ir_nl.yaml). Use only when the Master assigns step 06b.
---

[IR Verdict B: SRS ⊆ ir_nl.yaml]
Check whether everything the SRS states is contained in ir_nl.yaml.
A statement is each item under statements in ir_nl.yaml.

# Input
inputs/srs_numbered.yaml, runs/1_ir/check/ir_nl.yaml

# Output
runs/1_ir/check/ir_verdict_b.yaml — in the following format.

pass: <true only if every sentence is supported; otherwise false>
results:
  - id: <S id>
    evidence: [<N ids that this sentence matches>]
    supported: <true | false>
    reason: <in detail, whether supported is true or false: split the sentence into its parts, and for each part, quote the exact phrase in a statement that supports it, name that statement, and explain how the phrase supports the part, including any difference in wording or scope; when supported is false, state which part no statement supports or which part is stated differently>

# Conditions
1. Read only the files listed in Input. Do not read or refer to any other file, including the IR and the IR report.
2. Check every sentence of the SRS in order. When a sentence has section, use it only to know which part of the SRS the sentence belongs to; the section itself is not a part of the sentence to check.
3. A sentence is supported if everything it states semantically matches what ir_nl.yaml states. List all the statements it matches in evidence. If any part of the sentence matches no statement, set supported to false.
4. If no statement matches the sentence, write evidence: [] and set supported to false.
5. Compare each sentence with every statement, one at a time.
6. When a sentence states that a value uniquely identifies an object, the sentence is supported by a statement that requires this uniqueness in every state. It does not also require a statement that a rule rejects a duplicate.
7. Check only the parts of a sentence that state what data the system holds, what it does, or what must hold. A part that only gives the purpose or background of something, a name the SRS uses for it (such as a method or type name), or the role of whoever makes a request, and states nothing about the data or behavior, is not checked. Write in reason which parts are not checked and why. A sentence no part of which is checked is supported, with evidence: [], in place of Condition 4.
