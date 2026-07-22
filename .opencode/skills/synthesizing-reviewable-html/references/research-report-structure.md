# Research Report Structure

Full outline template for documents produced by the `synthesizing-reviewable-html` skill.

---

## Top-Level Document Outline

```
<html lang="en">
  <head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1">
    <title>[Document Title] -- [Product or Context]</title>
    <style>/* embedded CSS -- see template */</style>
  </head>
  <body>
    <a href="#main-content" class="skip-link">Skip to main content</a>
    <header>
      <h1>[Document Title]</h1>
      <dl class="doc-meta">
        <dt>Purpose</dt>   <dd>[Why this document exists]</dd>
        <dt>Audience</dt>  <dd>[Who will read it]</dd>
        <dt>Status</dt>    <dd><span class="badge badge--[status]">[Status]</span></dd>
        <dt>Date</dt>      <dd><time datetime="YYYY-MM-DD">YYYY-MM-DD</time></dd>
        <dt>Thesis</dt>    <dd>[One sentence: central finding or recommendation]</dd>
        <dt>Answer</dt>    <dd>[Two to four sentences answering the core question directly]</dd>
      </dl>
    </header>

    <nav aria-label="Table of contents">
      <h2>Contents</h2>
      <ol>
        <li><a href="#executive-summary">Executive Summary</a></li>
        <li><a href="#background">Background</a></li>
        <li><a href="#verified-facts">Verified Facts</a></li>
        <li><a href="#interpretation">Interpretation</a></li>
        <li><a href="#options">Options</a></li>
        <li><a href="#current-status">Current Status / Decision</a></li>
        <li><a href="#open-questions">Open Questions</a></li>
        <li><a href="#sources">Sources</a></li>
        <li><a href="#appendix">Appendix</a></li>
      </ol>
    </nav>

    <main id="main-content">
      <section id="executive-summary" aria-labelledby="h-executive-summary">
        <h2 id="h-executive-summary">Executive Summary</h2>
        <!-- Overview before detail. State the conclusion first. -->
      </section>

      <section id="background" aria-labelledby="h-background">
        <h2 id="h-background">Background</h2>
        <!-- Context, scope, constraints, prior decisions. -->
      </section>

      <section id="verified-facts" aria-labelledby="h-verified-facts">
        <h2 id="h-verified-facts">Verified Facts</h2>
        <!-- Statements directly supported by cited sources.
             Each claim links to or cites its source immediately. -->
      </section>

      <section id="interpretation" aria-labelledby="h-interpretation">
        <h2 id="h-interpretation">Interpretation</h2>
        <!-- Inferences drawn from verified facts. Label each as interpretation.
             Do not mix with verified facts. -->
      </section>

      <section id="options" aria-labelledby="h-options">
        <h2 id="h-options">Options</h2>
        <!-- Each option: description, trade-offs, relevant evidence.
             Use a comparison table when three or more options exist. -->
      </section>

      <section id="current-status" aria-labelledby="h-current-status">
        <h2 id="h-current-status">Current Status / Decision</h2>
        <!-- ONE instance only. State the current leaning or resolved decision.
             Include date and decision maker if known. -->
      </section>

      <section id="open-questions" aria-labelledby="h-open-questions">
        <h2 id="h-open-questions">Open Questions</h2>
        <!-- Unresolved items. Each entry: question, owner, target date. -->
        <ul>
          <li><strong>[Question]</strong> -- Owner: [Name or role], Target: [Date or milestone]</li>
        </ul>
      </section>

      <section id="sources" aria-labelledby="h-sources">
        <h2 id="h-sources">Sources</h2>
        <!-- Ordered list of all cited references.
             Include: title, URL or file path, line numbers, access date. -->
        <ol>
          <li id="src-1"><cite>[Source title]</cite>. <a href="[URL]">[URL]</a>. Accessed [Date].</li>
        </ol>
      </section>
    </main>

    <section id="appendix" class="appendix" aria-labelledby="h-appendix">
      <h2 id="h-appendix">Appendix</h2>
      <!-- Full tables, raw data, expanded reference lists,
           print-only URL list, large diagrams. -->
      <section class="print-only" aria-labelledby="h-urls">
        <h3 id="h-urls">Full URLs</h3>
        <!-- Hyperlinked URLs written out for print. Populated via CSS ::after or manually. -->
      </section>
    </section>

    <footer>
      <!-- Document metadata, revision history if relevant. -->
    </footer>

    <script>
    /* Optional: expand all details before printing */
    if (typeof window !== 'undefined') {
      window.addEventListener('beforeprint', function () {
        document.querySelectorAll('details').forEach(function (d) { d.open = true; });
      });
    }
    </script>
  </body>
</html>
```

---

## Section Guidance

### Executive Summary

Write overview before detail. State the conclusion or recommendation in the first sentence. Follow with two to four supporting points. This section is written last but placed first.

### Background

Establish scope, constraints, and the question the document answers. Reference prior decisions by anchor link, not by copying their content.

### Verified Facts

Each fact is a discrete item with an inline citation: `<cite><a href="#src-N">[N]</a></cite>` or a superscript footnote. Group related facts under `<h3>` subheadings. Do not editorialize in this section.

### Interpretation

Open with a sentence such as "The following interpretations are inferred from the verified facts above." Label each item explicitly: "Interpretation:" or use `<span class="badge badge--interpretation">Interpretation</span>`.

### Options

For two options, use paired `<section>` blocks. For three or more, use a comparison table (see `evidence-and-table-patterns.md`). Each option includes: description, trade-offs (pros and cons), and links to supporting evidence in the Verified Facts section.

### Current Status / Decision

If a decision has been made: state it, date it, and name the decision maker. If a leaning exists but is not final: label it as a leaning, not a decision. If neither exists: state that the decision is pending and reference Open Questions.

### Open Questions

Each entry is actionable: it names the question, the person or team responsible for resolving it, and a target date or milestone. Questions resolved since the last revision are removed, not left as "answered".

### Sources

Use a numbered `<ol>` with `id="src-N"` on each `<li>` so inline citations can link back. Include the access date for web sources.

---

## Companion File Policy

Create a companion HTML file only when:

- The primary document would exceed roughly 1 MB with all content included.
- A separate interactive data appendix is requested.
- A standalone slide deck is requested for presentation use.

Each companion file must be self-contained (all CSS embedded) and must cross-link to the primary document.
