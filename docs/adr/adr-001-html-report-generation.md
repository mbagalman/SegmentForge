# ADR-001: HTML Report Generation Strategy
**Stage:** ADR-001
**Project:** SegmentForge
**Date:** 2026-05-22
**Upstream artifacts:** tech-spec-segmentforge-draft.md
**Originating question-id:** Q-001

---

## Assumptions and inferred inputs

| Input | Source | Notes |
|---|---|---|
| Candidate options | user-confirmed | User confirmed the four options during ADR elicitation; Option D added during discussion. |
| Decision rationale | user-confirmed | User stated charts are valuable, interactivity is not a v1 requirement. |
| Reversibility classification | user-confirmed | User confirmed Type 2 after cost-of-reversal walk-through. |

---

## Status

accepted

---

## Context

SegmentForge produces a self-contained HTML report consumed by two personas: a Data Analyst who generates it programmatically and an Analytics Lead who reads it to make a go/no-go decision on proposed segments. The PRD requires the report to be self-contained (no runtime CDN calls), render correctly in Chrome and Firefox, and stay under 5 MB for inputs up to 100K rows and 20 columns.

The report must convey a scorecard table, a distinctiveness ranking, a segment similarity matrix, actionability verdicts, and a warnings list. The similarity matrix in particular is significantly clearer as a visual heatmap than as a color-coded table, and bar charts make segment comparison faster for a non-technical reader than raw numbers. Interactivity (hover, zoom, sort) was considered and set out of scope for v1 — the report is a document for review, not a dashboard for exploration.

Four approaches were on the table. The forces in tension are: chart quality vs. dependency footprint, file size vs. visual richness, and implementation simplicity vs. output fidelity. SegmentForge's existing dep footprint is intentionally lean (pandas, numpy, scipy, openpyxl); adding a heavy JS-based charting library runs against that posture. At the same time, a pure-table report is a meaningful step down in readability for the Analytics Lead persona.

---

## Decision

We will use Jinja2 for HTML templating and matplotlib for chart generation, with all charts embedded as base64-encoded PNG images directly in the HTML file.

---

## Consequences

**Reversibility:** Type 2 (reversible). The chart generation and HTML rendering logic lives entirely within the `ReportRenderer` internal component. The public API (`report.to_html(path)`) is unaffected by any future swap of the charting library. Reversing this decision requires rewriting `ReportRenderer` internals only — no public API changes, no data model changes.

### Positive

- matplotlib is already a near-certain transitive dependency for a data-science library in this space; adding it to the explicit dependency list adds no meaningful installation friction.
- Base64-embedded PNGs produce a genuinely self-contained file with no CDN calls and no JS execution required — fully satisfies the PRD's self-contained constraint.
- Static PNGs render identically across browsers and in PDF print views, which matters for sharing reports in non-interactive contexts (email, Confluence, Notion embeds).
- Chart types needed (bar charts for scorecard comparisons, heatmap for similarity matrix) are well within matplotlib's default capabilities with minimal custom code.
- File size is predictable and moderate: a report with 6–8 charts at 150 DPI is typically 300–600 KB of image data, well within the 5 MB target.

### Negative

- No interactivity in v1. An Analytics Lead cannot hover for exact values, sort the scorecard table, or zoom the similarity heatmap. If interactivity becomes a priority in v2, this requires a renderer swap (though reversibility is low-cost per above).
- matplotlib's default aesthetic requires deliberate styling to produce a polished, "executive-ready" look. The `ReportRenderer` must apply consistent figure sizing, color palettes, and label formatting — this is implementation effort, not a blocker, but it is not free.
- Base64 encoding inflates image data by ~33% compared to raw PNG. For a report with many charts or very large segment counts, size could approach the 5 MB ceiling. Monitor during implementation; reduce DPI or figure count if needed.

### Neutral

- Jinja2 becomes an explicit runtime dependency. It is widely used and stable, but it is a new addition to the package's dep graph.
- Template files (`.html.jinja` or similar) become a maintained artifact in the repo. Changes to report layout require editing templates, not Python code — a different skill than the rest of the codebase.
- The `ReportRenderer` component owns both template rendering and chart generation. These could be split into two sub-components internally if the renderer grows complex, without any public API impact.

---

## Options considered

### Option A — Jinja2 + static HTML tables only

- **Description:** HTML layout via Jinja2 templates; all data presented as styled HTML tables with color scaling. No charts.
- **Why rejected:** The similarity matrix as a color-coded table is meaningfully harder to read than a heatmap. Segment comparison across the scorecard is slower without bar charts. The Analytics Lead persona's readability needs are not well served by tables alone, and the gap between a table-only report and a chart-enhanced one is large relative to the cost of adding matplotlib.

### Option B — Jinja2 + Plotly Express (interactive charts, bundled JS)

- **Description:** Jinja2 layout with Plotly Express charts; Plotly's JS bundle inlined in the HTML for self-containment.
- **Why rejected:** The Plotly bundle is ~3 MB, which consumes the majority of the 5 MB file size budget before any data is written. Interactivity was identified as a non-requirement for v1, making the overhead unjustified. Plotly also adds a heavier runtime dependency than matplotlib for a use case that does not need it.

### Option C — Great Tables (rich static tables, no charts)

- **Description:** Use the Great Tables library for publication-quality HTML tables with conditional formatting and embedded sparklines.
- **Why rejected:** Great Tables produces excellent tables but does not generate standalone charts. It addresses the same gap as Option A (styled tables) without closing it. The library is also newer and less proven in production environments than either matplotlib or Jinja2. Adding a less-established dependency for partial benefit is not the right trade.

### Option D — Jinja2 + matplotlib, charts as base64 PNG ✓ (chosen)

- **Description:** Jinja2 templates for HTML structure; matplotlib generates charts (bar charts, heatmaps) which are base64-encoded and embedded as `<img>` tags in the HTML. No runtime JS, no CDN calls.
- **Why accepted:** Provides chart-quality output that serves the Analytics Lead persona without adding JS overhead or a heavy new dependency. matplotlib is already likely in the dependency neighborhood of this package's user base; the file size is predictable and within budget; reversibility is low-cost if interactivity requirements change in v2.

---

## Related ADRs

- **Influences:** ADR-002 (extension architecture) — if custom report sections become possible via an extension mechanism, the `ReportRenderer`'s template structure will need to accommodate injected chart or table blocks. The Jinja2 template architecture should anticipate this extensibility surface even if ADR-002 resolves to "no extensions in v1."
