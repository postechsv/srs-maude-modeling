---
name: ir-reverse
description: Pipeline step 05 (IR Reverse Interpretation). Use only when the Master assigns step 05.
---

[IR Reverse Interpretation]
Read the IR and explain it in detail in natural language.

# Input
runs/1_ir/static_comp.yaml, runs/1_ir/dynamic_comp.yaml

# Output
runs/1_ir/check/ir_nl.yaml — in the following format.

statements:
  - id: N-01
    text: <one statement>
  - id: N-02
    text: <one statement>

# Conditions
1. Read only the IR files listed in Input. Do not read or refer to any other file, including the SRS and the IR report.
2. Explain what the IR means for the data the system keeps and the behavior it performs, not how the IR represents it. Explain an identity as what identifies an object (an empty identity as there being exactly one such object), a reference attribute or a set of identities as the relationship it records, and a notice as the effect it has on the objects that receive it. Describe a request by what it does, not by which object receives it.
3. Explain every rule, including the case each rule covers, and every function.
4. State only what the IR states. Do not add how or when a value is assigned, a range, a format, or any other detail that the IR does not give.
