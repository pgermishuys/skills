# Accessibility, Print, and Offline Checklist

Verification checklist for documents produced by the `synthesizing-reviewable-html` skill. Work through every item before reporting a document as complete.

---

## 1. Semantics and Structure

- [ ] `<html lang="en">` (or correct BCP 47 tag) is present.
- [ ] Exactly one `<h1>` per page; it contains the document title.
- [ ] Heading levels are sequential with no skipped levels.
- [ ] All sections use `<section>`, `<article>`, `<aside>`, `<nav>`, `<header>`, or `<footer>` as appropriate.
- [ ] `<main id="main-content">` wraps the primary content.
- [ ] `<nav aria-label="Table of contents">` wraps the TOC.
- [ ] All landmark elements carry meaningful `aria-label` or are differentiated by heading.

---

## 2. Skip Link

- [ ] A skip link `<a href="#main-content" class="skip-link">Skip to main content</a>` is the first focusable element in `<body>`.
- [ ] The skip link is visible when focused (not just when hovered).
- [ ] Clicking or activating the skip link moves focus to `<main id="main-content">`.

---

## 3. Keyboard Navigation

- [ ] Tab order follows the visual reading order.
- [ ] All interactive elements (links, buttons, `<details>/<summary>`, form controls) are reachable by keyboard.
- [ ] No keyboard traps; pressing Escape or Tab always allows the user to move on.
- [ ] `<details>/<summary>` elements are activatable with Enter and Space.

---

## 4. Focus Visibility

- [ ] Every focusable element displays a visible focus ring when focused via keyboard.
- [ ] `:focus-visible` is used in CSS rather than suppressing `:focus` globally.
- [ ] Focus ring has at least 3:1 contrast ratio against its adjacent colors.

---

## 5. Color and Contrast

- [ ] Body text: minimum 4.5:1 contrast ratio against background.
- [ ] Large text (18pt+ or 14pt+ bold): minimum 3:1 contrast ratio.
- [ ] All status badges include a text label in addition to any color.
- [ ] Links are distinguishable from surrounding text by more than color alone (underline or icon).
- [ ] No information is conveyed exclusively through color.

---

## 6. Tables

- [ ] Every table has a `<caption>` or is associated with a heading via `aria-labelledby`.
- [ ] Column headers use `<th scope="col">`.
- [ ] Row headers (where applicable) use `<th scope="row">`.
- [ ] `<thead>` and `<tbody>` are present.
- [ ] Wide tables are wrapped in `<div role="region" aria-label="[Table name]" tabindex="0" style="overflow-x: auto;">`.
- [ ] The first column of wide tables uses `position: sticky; left: 0` with a background color that matches the table, so scrolling does not overlap the row label.
- [ ] No table cells are left blank without explanation; use "N/A" or a dash with an `aria-label`.

---

## 7. Images and SVG

- [ ] All informative images have descriptive `alt` text (not "image of" or filename).
- [ ] Decorative images use `alt=""` and `aria-hidden="true"`.
- [ ] Inline SVG has `<title>` (short name) and `<desc>` (longer description) as the first children.
- [ ] SVG `<title>` is referenced by `aria-labelledby` on the `<svg>` element.
- [ ] SVG does not use color as the only means of distinguishing data series.

---

## 8. Motion and Animation

- [ ] No animations or transitions play by default when `prefers-reduced-motion: reduce` is active.
- [ ] CSS block: `@media (prefers-reduced-motion: reduce) { *, *::before, *::after { animation-duration: 0.01ms !important; transition-duration: 0.01ms !important; } }` is present.

---

## 9. Reflow

- [ ] At 400% browser zoom and 320px viewport width, all content is readable without horizontal scrolling.
- [ ] Exception: data tables in their scroll containers may scroll horizontally -- this is permitted.
- [ ] Navigation TOC collapses or stacks vertically at narrow widths without overlapping content.

---

## 10. Language and Text

- [ ] No em dashes in prose. Use "and", "to", "because", a colon, or restructure the sentence.
- [ ] No smart/curly apostrophes that may render incorrectly in some environments (use `'` or `&apos;` if needed).
- [ ] Abbreviations are expanded on first use with `<abbr title="...">`.
- [ ] Code, paths, and line numbers are wrapped in `<code>`.

---

## 11. Offline Safety

- [ ] Open the file in a browser with network access disabled (airplane mode or DevTools offline).
- [ ] All content renders correctly with no network requests in the browser console.
- [ ] All CSS is in a `<style>` block in `<head>` -- no `<link rel="stylesheet">` pointing to external URLs.
- [ ] No external scripts (CDN, analytics, fonts, or frameworks).
- [ ] No `@import` rules loading from remote URLs.
- [ ] All images are data URIs or replaced by accessible text descriptions.
- [ ] Mermaid diagrams: either the runtime JS is fully embedded, or the diagram is rendered as SVG, HTML, or ASCII art.

---

## 12. Print

- [ ] Open the file in a browser and use File > Print (or Ctrl+P) to preview.
- [ ] All `<details>` elements are expanded in print (via `@media print` or the `beforeprint` JavaScript event).
- [ ] Navigation, skip links, and interactive chrome are hidden in print (`@media print { nav, .skip-link { display: none; } }`).
- [ ] Hyperlink URLs are expanded inline after the link text in print (`@media print { a[href]::after { content: " (" attr(href) ")"; } }`).
- [ ] A print-only appendix `<section class="print-only">` lists all hyperlinked URLs in full.
- [ ] `position: sticky` is removed for print (sticky headers do not make sense on paper).
- [ ] All text is black on white in print; no dark backgrounds.
- [ ] Page breaks are applied before major `<h2>` sections where appropriate (`page-break-before: always`).
- [ ] Font size is at least 10pt for printed body text.

---

## 13. Lavish Layout Validation

When Lavish CLI is available:

- [ ] `npx -y lavish-axi design` run; appropriate playbook selected.
- [ ] `npx -y lavish-axi .lavish/<name>.html` opened.
- [ ] `poll .lavish/<name>.html` returned no overflow, clipping, or overlap warnings.
- [ ] All error annotations and layout warnings resolved before export.
- [ ] `export .lavish/<name>.html` tested offline and in print if standalone export was requested.
- [ ] `end .lavish/<name>.html` run to close the session.
- [ ] `share` was NOT run unless explicitly requested by the user.

---

## 14. Content Integrity

- [ ] Every row and cell from the source tables is present in the output.
- [ ] No claims appear without a nearby source citation.
- [ ] Exactly one `Current Status` section in the document.
- [ ] No conclusions repeated verbatim in multiple sections.
- [ ] Open questions are listed and each has an owner and target date.
