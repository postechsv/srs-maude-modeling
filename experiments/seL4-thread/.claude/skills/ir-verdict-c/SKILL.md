---
name: ir-verdict-c
description: Pipeline step 06c (IR Verdict C: Final Verdict). Use only when the Master assigns step 06c.
---

[IR Verdict C: Final Verdict]
Combine the results of 06a and 06b into the final verdict, and find for each finding whether the IR or its explanation causes it.

# Input
runs/1_ir/check/ir_verdict_a.yaml, runs/1_ir/check/ir_verdict_b.yaml, runs/1_ir/check/ir_nl.yaml, runs/1_ir/static_comp.yaml, runs/1_ir/dynamic_comp.yaml

# Output
runs/1_ir/check/ir_verdict.yaml — in the following format. Write findings only when pass is false.

pass: <true only if every result in both files has supported: true; otherwise false>
findings:
  - id: <N id or S id>
    evidence: [<as written in the result>]
    reason: <as written in the result>
    source: <ir | ir_nl>

# Conditions
1. Read only the files listed in Input.
2. Collect every result whose supported is false from both files into findings. Copy id, evidence, and reason as they are. Do not add, remove, or change any judgment.
3. Use the IR only to fill source. For each finding, write ir_nl when ir_nl.yaml misstates the IR: for an N id, the IR does not state what the statement adds or changes; for an S id, the IR states what the sentence requires, but ir_nl.yaml leaves it out or states it differently. Also write ir_nl for an N id whose statement describes how the IR represents something, such as how objects are identified or refer to each other, which object receives a message, or how an effect is split into notices, instead of what it means for the system. Otherwise write ir.
