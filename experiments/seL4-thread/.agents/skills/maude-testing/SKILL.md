---
name: maude-testing
description: Pipeline step 14 (Maude Testing). Use only when the Master assigns step 14.
---

[Maude Testing]
Run the Maude tests.

# Input
runs/3_maude/model.maude, runs/3_maude/initial_state.maude, runs/3_maude/property.maude

# Output
runs/3_maude/check/maude_output.txt — the output of the command below.

# Conditions
1. Run the following command inside runs/3_maude/:
   maude -no-banner model.maude initial_state.maude property.maude < /dev/null > check/maude_output.txt 2>&1
