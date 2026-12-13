# ALK-202 SAE detail DOCX skill

An installable Agent Skill for the ALK-202 study workflow. It covers two tasks:

1. Create Chinese and English SAE detail DOCX files from initial SAE PDFs, with or without accompanying follow-up PDFs.
2. Update existing Chinese and English detail DOCX files from a later follow-up PDF, keeping verifiable Word tracked changes in both versions.

The skill includes source/page traceability, field-by-field follow-up reconciliation, bilingual consistency checks, a blank review checklist, and the ALK-202 fixed translation glossary and field definitions. It must only be used for cases confirmed to belong to the ALK-202 study.

## Installation

Download `alk202-sae-detail-docx.skill` from the repository and import it through the target agent workbench's Skills/Extensions interface. The `.skill` file is a ZIP archive containing `SKILL.md` and its reference checklist.

## Contents

- `SKILL.md`: workflow instructions and quality boundaries.
- `references/review-checklist.md`: blank source and update review checklist.
- `references/alk202-terminology-and-field-rules.md`: project fixed translations and Chinese definitions for disease and medication categories.

No real case files or participant data are included.
