---
description: Synthesize Markdown into reviewable HTML
---

Use the `synthesizing-reviewable-html` skill and the `writing-style` skill.

Synthesize the Markdown source specified in `$ARGUMENTS` into a single, self-contained, reviewable HTML artifact.

Requirements:

- Read the source Markdown in full before writing HTML.
- Preserve meaning, evidence, tables, decisions, open questions, and source references.
- Organize the result for human review, scanning, annotation, printing, and offline use.
- Write the initial output under `.artifacts/` unless the user explicitly provides a different destination.
- Embed all CSS in the HTML file and avoid external dependencies.
- Apply the verification checklist from the HTML synthesis skill before reporting completion.

If `$ARGUMENTS` is empty, ask the user which Markdown file or files to translate.
