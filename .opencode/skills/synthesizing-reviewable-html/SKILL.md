---
name: synthesizing-reviewable-html
description: Converts Markdown research, architecture, comparison, or planning documents into a polished HTML review artifact optimized for human scanning, annotation, and offline consumption. Use when asked to produce an HTML review artifact, Markdown-to-HTML synthesis, research synthesis, architecture report, structured HTML document, or reviewable HTML from one or more Markdown sources.
---

# Synthesizing Reviewable HTML

Produce a single, self-contained, semantically structured HTML artifact from one or more Markdown source documents. The output must be suitable for human review, offline consumption, printing, and annotation without any external dependencies.

Load and apply the `writing-style` skill alongside this skill when it is available.

---

## Purpose and Scope

This skill governs synthesis, not mere conversion. You are extracting meaning, resolving duplication, and organizing content into a document structure that helps a human reader scan, decide, and annotate efficiently.

Applicable source types:

- Research notes and literature reviews
- Architecture decision records and design documents
- Comparison matrices and option analyses
- Planning documents and roadmaps
- Security audits and code reviews written in Markdown

---

## Content Model

Every synthesized document separates content into distinct zones. Do not mix zones or let one bleed into another.

| Zone | Contents |
|---|---|
| **Verified facts** | Statements directly supported by a cited source or observation |
| **Interpretation** | Inferences drawn from verified facts; labeled as such |
| **Options** | Alternatives under consideration; each with trade-offs |
| **Current leaning / Decision** | The preferred option or resolved decision; dated |
| **Open questions** | Unresolved items requiring further investigation |
| **Sources** | Full references, including URLs, file paths, and line numbers where applicable |

There is exactly one `Current Status` section per document. Conclusions are never repeated verbatim across sections.

---

## Document Structure

Lead every document with a header block:

```
Purpose       -- Why this document exists
Audience      -- Who will read it
Status        -- Draft / Review / Final / Archived
Date          -- ISO 8601
Thesis        -- One sentence summarizing the central finding or recommendation
Executive answer -- Two to four sentences answering the core question directly
```

Follow the header block with:

1. Executive summary (overview before detail)
2. Table of contents with skip-to anchors
3. Background / context
4. Content zones (facts, interpretation, options, decision, open questions)
5. Evidence and sources
6. Appendices (expanded URLs, full tables, raw data, print-only material)

See `references/research-report-structure.md` for a full outline template.

---

## HTML Authoring Requirements

### Semantics and Accessibility

- Use semantic HTML5 elements throughout: `<main>`, `<nav>`, `<article>`, `<section>`, `<aside>`, `<header>`, `<footer>`, `<figure>`, `<figcaption>`, `<details>`, `<summary>`.
- Provide a visible skip link as the first focusable element: `<a href="#main-content" class="skip-link">Skip to main content</a>`.
- Use logical heading hierarchy. The document title is `<h1>`; top-level sections are `<h2>`; subsections `<h3>` and so on. Never skip levels.
- Use `<nav>` with `aria-label` for the table of contents. Use `<main id="main-content">` for primary content.
- All interactive elements must be keyboard accessible and show a visible focus ring. Do not suppress `:focus` or `:focus-visible` without providing an equivalent replacement.
- Accessible contrast: body text at minimum 4.5:1 against its background; large text at minimum 3:1. Status badges must not rely on color alone -- include a text label.
- All tables must use `<thead>`, `<th scope="col">` or `<th scope="row">`, and a `<caption>` or `aria-labelledby`. Wide tables must scroll horizontally within a `<div role="region" aria-label="..." tabindex="0">` wrapper with sticky column headers where supported.
- Images and SVG diagrams must have descriptive `alt` text. Decorative images use `alt=""` and `aria-hidden="true"`.
- Provide `lang` on `<html>`. Use `lang` attributes on any foreign-language passages.
- Honor `prefers-reduced-motion`: any animation or transition must be suppressed or minimized when that media query matches.
- Reflow: at 400% zoom and 320px viewport width, content must remain readable without horizontal scroll (except data tables in their scroll containers).

See `references/accessibility-print-offline-checklist.md` for the full verification checklist.

### Self-Contained Offline Safety

- Embed all CSS in a `<style>` block in `<head>`. No external stylesheets, no CDN links, no `@import` from remote URLs.
- No web fonts loaded from external servers. Use system font stacks.
- No JavaScript frameworks or external scripts. Minimal inline `<script>` is acceptable only for non-critical enhancement (for example, expanding all `<details>` elements before printing). Feature-detect before use.
- No Mermaid runtime unless the Mermaid JavaScript bundle is physically embedded. Prefer diagrams rendered as accessible SVG, HTML flow, or `<pre>` ASCII art.
- All image assets must be data-URI encoded or described textually.

### Wide Tables and Long Content

- Wrap wide tables in a horizontally scrollable `<div role="region">`. Apply `position: sticky; left: 0` to the first column for row-label orientation.
- For tables exceeding roughly 20 rows, consider splitting into subtables by category with a summary table at the top.
- Preserve every row and cell from the source; never silently drop data to save space.
- Source evidence (file path, line number, commit, URL) must appear near each claim, either inline as a `<cite>` or superscript footnote linking to a references section.

See `references/evidence-and-table-patterns.md` for markup patterns and examples.

### Diagrams

Include a diagram only when it communicates structure that prose cannot. Render diagrams as:

1. Inline SVG with `<title>` and `<desc>` for screen readers (preferred)
2. HTML flow layout using CSS grid or flexbox
3. `<pre role="img" aria-label="...">` ASCII art for simple flows

Never include a diagram that requires a JavaScript runtime to render unless that runtime is fully embedded.

### Status Badges and Callouts

Use `<span class="badge badge--status">` elements for status indicators. Always pair color with a text label. Supported badge classes: `badge--verified`, `badge--interpretation`, `badge--decision`, `badge--open`, `badge--deprecated`.

Use `<aside class="callout callout--note">`, `callout--warning`, `callout--risk`, `callout--decision` for highlighted blocks.

### Print Styles

- At `@media print`, show all `<details>` content expanded, hide navigation and skip links, expand `<a href>` URLs in an appendix (use `::after` content), remove sticky positioning, and ensure all text is black on white.
- Include a print-only appendix `<section class="print-only">` listing all hyperlinked URLs in full.

---

## Context Pollution Prevention

- One `Current Status` section only.
- Conclusions stated once; cross-references by anchor link, not repetition.
- Never blindly concatenate source documents. Read all sources first, identify duplication, then write the unified synthesis.
- Companion HTML files are produced only when they serve a unique purpose not covered by the primary document (for example, a separate data appendix or a standalone slide deck).

---

## Authoring Workflow

### Step 1: Read all sources

Read every Markdown source document in full before writing a single line of HTML. Map each document's content to the content zones defined above. Note duplication across sources.

### Step 2: Draft the synthesis outline

Write a brief internal outline identifying: thesis, key sections, content zones, tables required, diagrams warranted, and open questions. Resolve duplication now.

### Step 3: Write the HTML to `.artifacts/<name>.html`

Always write the initial output to `.artifacts/<name>.html`. Create the `.artifacts/` directory if it does not exist. Use `assets/research-report.template.html` as the starting point. Fill in all placeholder sections with synthesized content.

Never write directly to the final destination before review is complete.

### Step 4: Review loop
1. Open the file in a browser and visually inspect all sections.
2. Resize the viewport to 320px width and verify reflow.
3. Check all scrollable table containers.
4. Print to PDF and verify print styles.
5. Disable CSS and verify semantic structure is readable.
6. Run the full checklist in `references/accessibility-print-offline-checklist.md` manually.

### Step 5: Copy to final destination

Only after all checks pass, copy or move the file to the destination the user requested.

### Step 6: Final verification checklist

Before reporting the file as complete, confirm each item:

- [ ] All Checks completed
- [ ] Offline test passed (no external requests)
- [ ] Print/PDF test passed
- [ ] Skip link present and functional
- [ ] All tables have captions and proper `<th>` headers
- [ ] No color-only status indicators
- [ ] Visible focus ring on all interactive elements
- [ ] `prefers-reduced-motion` respected
- [ ] No em dashes in prose (use "and", "to", "because", or restructure)
- [ ] One `Current Status` section only
- [ ] All sources cited near their claims
- [ ] No external dependencies in the HTML file

---

## Handling Large Source Documents

When source Markdown exceeds roughly 10,000 words or contains tables with more than 50 rows:

- Summarize dense prose sections in the main document; preserve full text in a collapsible `<details>` block or a linked appendix section within the same file.
- For large tables, include a summary table (key columns only) in the main flow, with the full table in an appendix `<section>` at the bottom of the same file.
- Never truncate or drop rows from a table silently. If a table is too large to render comfortably inline, move it to the appendix -- do not omit it.
- Split very large documents across multiple companion HTML files only when a single file would exceed roughly 1 MB. Each companion file must be self-contained and cross-link to the others.

---

## Supporting Files

| File | Purpose |
|---|---|
| `references/research-report-structure.md` | Full outline template for document structure |
| `references/accessibility-print-offline-checklist.md` | Detailed accessibility, print, and offline verification checklist |
| `references/evidence-and-table-patterns.md` | Markup patterns for evidence citation and wide table handling |
| `assets/research-report.template.html` | Self-contained HTML starter template |
