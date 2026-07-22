# Evidence and Table Patterns

Markup patterns and guidance for citing evidence and handling wide or complex tables in documents produced by the `synthesizing-reviewable-html` skill.

---

## Evidence Citation Patterns

### Inline Superscript Footnote

Use when the claim appears in flowing prose and the source is listed in a Sources section.

```html
<p>
  The service allocates a new connection per request under load
  <sup><a href="#src-3" id="ref-3" aria-label="Source 3">[3]</a></sup>,
  which contributes to the observed latency spike.
</p>
```

Source entry in the Sources section:

```html
<ol>
  <li id="src-3">
    <cite>Connection Pool Metrics</cite>.
    <a href="https://example.internal/metrics">https://example.internal/metrics</a>.
    Accessed 2026-07-14.
    <a href="#ref-3" aria-label="Back to reference 3">&#8617;</a>
  </li>
</ol>
```

### Inline Cite Element

Use when the source is a named document, specification, or code file.

```html
<p>
  The retry logic is defined in
  <cite><a href="#src-7">src/http/client.go, lines 142-158 [7]</a></cite>.
</p>
```

### Code Path and Line Number Preservation

Always wrap file paths and line references in `<code>`. Link to a source entry in the Sources section.

```html
<p>
  Authentication is enforced in
  <code><a href="#src-2">middleware/auth.cs:88-102</a></code>
  <sup><a href="#src-2">[2]</a></sup>.
</p>
```

### Evidence Near a Table Cell

For tables where each row is a claim, add a source column:

```html
<table>
  <caption>Observed Behaviors Under Load</caption>
  <thead>
    <tr>
      <th scope="col">Behavior</th>
      <th scope="col">Severity</th>
      <th scope="col">Source</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>P99 latency exceeds 2 s at 500 RPS</td>
      <td><span class="badge badge--verified">Verified</span></td>
      <td><cite><a href="#src-4">[4]</a></cite></td>
    </tr>
  </tbody>
</table>
```

---

## Table Patterns

### Basic Accessible Table

```html
<table>
  <caption>Feature Comparison: Options A and B</caption>
  <thead>
    <tr>
      <th scope="col">Feature</th>
      <th scope="col">Option A</th>
      <th scope="col">Option B</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <th scope="row">Offline support</th>
      <td>Yes</td>
      <td>No</td>
    </tr>
    <tr>
      <th scope="row">Setup time</th>
      <td>15 min</td>
      <td>2 min</td>
    </tr>
  </tbody>
</table>
```

### Wide Table with Horizontal Scroll and Sticky First Column

```html
<div
  role="region"
  aria-label="Full comparison table"
  tabindex="0"
  style="overflow-x: auto; border: 1px solid #ccc; border-radius: 4px;"
>
  <table style="border-collapse: collapse; min-width: 800px;">
    <caption>Full Option Comparison</caption>
    <thead>
      <tr>
        <th
          scope="col"
          style="
            position: sticky;
            left: 0;
            background: #f5f5f5;
            z-index: 2;
            white-space: nowrap;
            padding: 8px 12px;
            border-right: 2px solid #ccc;
          "
        >Criterion</th>
        <th scope="col" style="white-space: nowrap; padding: 8px 12px;">Option A</th>
        <th scope="col" style="white-space: nowrap; padding: 8px 12px;">Option B</th>
        <th scope="col" style="white-space: nowrap; padding: 8px 12px;">Option C</th>
        <th scope="col" style="white-space: nowrap; padding: 8px 12px;">Option D</th>
      </tr>
    </thead>
    <tbody>
      <tr>
        <th
          scope="row"
          style="
            position: sticky;
            left: 0;
            background: #fff;
            z-index: 1;
            padding: 8px 12px;
            border-right: 2px solid #ccc;
          "
        >Criterion name</th>
        <td style="padding: 8px 12px;">Value</td>
        <td style="padding: 8px 12px;">Value</td>
        <td style="padding: 8px 12px;">Value</td>
        <td style="padding: 8px 12px;">Value</td>
      </tr>
    </tbody>
  </table>
</div>
```

### Large Table: Summary Table Plus Appendix Full Table

When a table has more than roughly 20 rows, place a summary table (key columns only) in the main content and move the full table to the appendix.

```html
<!-- In main content -->
<section id="options-summary" aria-labelledby="h-options-summary">
  <h2 id="h-options-summary">Options: Summary</h2>
  <p>The table below shows the three most critical criteria.
     See the <a href="#appendix-full-options">full comparison in the appendix</a>.</p>
  <table>
    <caption>Options Summary (Key Criteria)</caption>
    <!-- ... abbreviated table ... -->
  </table>
</section>

<!-- In appendix -->
<section id="appendix-full-options" aria-labelledby="h-appendix-full-options">
  <h2 id="h-appendix-full-options">Appendix: Full Options Comparison</h2>
  <div role="region" aria-label="Full options comparison" tabindex="0" style="overflow-x: auto;">
    <table>
      <caption>Full Options Comparison (All Criteria)</caption>
      <!-- ... all rows and columns ... -->
    </table>
  </div>
</section>
```

---

## Status Badge Patterns

Always pair a color class with a visible text label. Never rely on color alone.

```html
<span class="badge badge--verified">Verified</span>
<span class="badge badge--interpretation">Interpretation</span>
<span class="badge badge--decision">Decision</span>
<span class="badge badge--open">Open</span>
<span class="badge badge--deprecated">Deprecated</span>
<span class="badge badge--draft">Draft</span>
<span class="badge badge--final">Final</span>
```

Recommended CSS for badges (embed in `<style>`):

```css
.badge {
  display: inline-block;
  padding: 2px 8px;
  border-radius: 3px;
  font-size: 0.8em;
  font-weight: 600;
  letter-spacing: 0.02em;
  text-transform: uppercase;
  border: 1px solid transparent;
}
.badge--verified    { background: #d4edda; color: #155724; border-color: #c3e6cb; }
.badge--interpretation { background: #fff3cd; color: #856404; border-color: #ffeeba; }
.badge--decision    { background: #cce5ff; color: #004085; border-color: #b8daff; }
.badge--open        { background: #f8d7da; color: #721c24; border-color: #f5c6cb; }
.badge--deprecated  { background: #e2e3e5; color: #383d41; border-color: #d6d8db; }
.badge--draft       { background: #e2e3e5; color: #383d41; border-color: #d6d8db; }
.badge--final       { background: #d4edda; color: #155724; border-color: #c3e6cb; }
```

---

## Callout / Aside Patterns

```html
<aside class="callout callout--note" aria-label="Note">
  <strong>Note:</strong> This behavior was observed only under sustained load above 300 RPS.
</aside>

<aside class="callout callout--warning" aria-label="Warning">
  <strong>Warning:</strong> The following section contains interpretation, not verified fact.
</aside>

<aside class="callout callout--risk" aria-label="Risk">
  <strong>Risk:</strong> Adopting Option B removes the ability to roll back without downtime.
</aside>

<aside class="callout callout--decision" aria-label="Decision">
  <strong>Decision (2026-07-14):</strong> The team has selected Option A pending final performance benchmarks.
</aside>
```

Recommended CSS for callouts:

```css
.callout {
  padding: 12px 16px;
  border-left: 4px solid #aaa;
  border-radius: 0 4px 4px 0;
  margin: 1em 0;
}
.callout--note     { background: #f0f7ff; border-color: #4a9eff; }
.callout--warning  { background: #fffbea; border-color: #f0b400; }
.callout--risk     { background: #fff0f0; border-color: #e00; }
.callout--decision { background: #f0fff4; border-color: #28a745; }
```

---

## Diagram Patterns

### Inline SVG (Preferred)

```html
<figure>
  <svg
    xmlns="http://www.w3.org/2000/svg"
    viewBox="0 0 400 120"
    role="img"
    aria-labelledby="diag-title diag-desc"
    width="400"
    height="120"
  >
    <title id="diag-title">Request Flow</title>
    <desc id="diag-desc">
      Client sends request to Gateway. Gateway forwards to Service A.
      Service A queries Database and returns response.
    </desc>
    <!-- SVG shapes here -->
    <rect x="10" y="40" width="80" height="40" rx="4" fill="#cce5ff" stroke="#004085"/>
    <text x="50" y="65" text-anchor="middle" font-size="13" fill="#004085">Client</text>
    <!-- arrows and additional nodes -->
  </svg>
  <figcaption>Figure 1: Request flow from client through gateway to service.</figcaption>
</figure>
```

### ASCII Art Flow (Fallback)

```html
<figure>
  <pre role="img" aria-label="Request flow: Client to Gateway to Service A to Database">
Client --&gt; Gateway --&gt; Service A --&gt; Database
                             |
                             v
                          Cache
  </pre>
  <figcaption>Figure 2: Request flow (text representation).</figcaption>
</figure>
```

Always use `&gt;` and `&lt;` in `<pre>` blocks to avoid malformed HTML.

---

## Collapsible Detail Blocks

Use `<details>/<summary>` for supplementary material that is useful but not required for the main reading flow.

```html
<details>
  <summary>Full raw data from benchmark run (2026-07-10)</summary>
  <div class="details-content">
    <table>
      <caption>Benchmark Raw Data</caption>
      <!-- full table -->
    </table>
  </div>
</details>
```

All `<details>` elements must be expanded before print. The template includes a `beforeprint` event listener that handles this automatically.
