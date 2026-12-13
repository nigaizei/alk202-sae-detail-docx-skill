# ALK-202 SAE detail DOCX skill

Version 1.3.1. Laboratory results stay under “实验室数据”. Source page citations and verification notes belong in the separate review checklist, not in the narrative. This installable Agent Skill covers two ALK-202 workflows:

1. Create Chinese and English SAE detail DOCX files from initial SAE PDFs, with or without accompanying follow-up PDFs.
2. Update existing Chinese and English detail DOCX files from a later follow-up PDF, keeping verifiable Word tracked changes in both versions.

The skill includes source/page traceability, field-by-field follow-up reconciliation, bilingual consistency checks, preservation of the supplied DOCX layout (or the bundled de-identified blank template when no template is supplied), and complete itemized laboratory/assessment results. All examination results stay under the exact heading “实验室数据” and in the template’s existing text area, unless the template or user explicitly requires a table. The skill also includes consistent Chinese and English date formats, a blank review checklist, and the ALK-202 fixed translation glossary and field definitions. It must only be used for cases confirmed to belong to the ALK-202 study.

## Installation

Download `alk202-sae-detail-docx.skill` from the repository and import it through the target agent workbench's Skills/Extensions interface. The `.skill` file is a ZIP archive containing `SKILL.md` and the referenced workflow materials.

## Contents

- `SKILL.md`: workflow instructions and quality boundaries.
- `references/review-checklist.md`: blank source and update review checklist.
- `references/alk202-terminology-and-field-rules.md`: project fixed translations and Chinese definitions for disease and medication categories.
- `references/format-laboratory-date-rules.md`: preserve the supplied or bundled DOCX layout, transcribe assessment results item by item, and format Chinese/English dates consistently.
- `assets/alk202-detail-template-blank.docx`: de-identified, fillable default layout template for new reports when the user supplies no template.

The bundled DOCX template has been de-identified. Its case text, custom XML, metadata, and hidden case-specific package parts were removed or replaced with fill-in prompts. No source case file is included.
