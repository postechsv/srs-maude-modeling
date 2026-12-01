---
name: srs-numbering
description: Pipeline step 01 (SRS Numbering). Use only when the Master assigns step 01.
---

[SRS Numbering]
Split the SRS into sentences, number them, and keep only the sentences that state system requirements.

# Input
The SRS text file in inputs/ (the .txt file).

# Output
inputs/srs_numbered.yaml — in the following format, containing only the kept sentences.

sentences:
  - id: S-01
    section: "<headings of the section that contains the sentence>"   # only when the SRS has section headings
    text: "<sentence>"

# Conditions
1. Number every sentence of the SRS body in order as S-01, S-02, ..., before excluding any. Do not number the title or section headings.
2. Exclude a sentence if it states neither data the system keeps nor behavior the system performs, for example a sentence that only describes the background or purpose of the system. Keep its id unused in srs_numbered.yaml.
3. Copy each sentence exactly as written. Do not rephrase, merge, or split it further, except as Condition 5 says for table rows.
4. When the SRS has section headings, write in section the heading of the section that contains the sentence, preceded by the headings of the sections that contain that section, joined by " > ", each exactly as written. When the SRS has no section headings, do not write section.
5. Treat each row of a table as one sentence. Write each cell as "<column header>: <cell>", using the header row of the table, and separate the cells with " | ". Do not number the header row itself.
