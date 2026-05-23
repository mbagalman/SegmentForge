# PRD: SegmentForge
**Stage:** PRD
**Project:** SegmentForge
**Date:** 2026-05-22
**Upstream artifacts:** none (running standalone; no BRD — business context user-confirmed inline)

---

## Assumptions and inferred inputs

| Input | Source | Notes |
|---|---|---|
| Business problem | user-confirmed | Described inline: analysts need a systematic way to evaluate whether existing labeled segments are worth operationalizing. |
| Success criteria | inferred | Inferred from the brief; user confirmed "minor corrections needed" but did not specify them — treated as largely confirmed. Revisit before Tech Spec if any criterion is materially wrong. |
| API contract (`SegmentProfiler(...).fit()`) | user-confirmed (corrected) | Originally marked as a hard interface constraint; user clarified the API shown was illustrative only. API design is deferred to Tech Spec (see OPQ-6). |
| No clustering / no segment creation | user-confirmed | Explicit non-goal stated by user. |
| Personas | user-confirmed | Two personas confirmed: Data Analyst/Data Scientist (primary), Analytics Lead/Segment Owner (secondary). |
| RevOps/Marketing Ops persona | user-confirmed (out of scope) | Explicitly excluded from v1. |
| CRM field mapping in actionability checks | user-confirmed (deferred) | Skipped in v1. Actionability checks are statistical only. |
| Non-functional targets (performance, reliability) | inferred | No explicit targets provided; inferred from in-memory Python library context. Confirm before Tech Spec. |
| Accessibility targets | inferred | HTML report assumed to require basic readability (semantic HTML); no WCAG conformance level stated. |

---

## Product overview

Analysts routinely produce customer segments — via clustering algorithms, business rules, or inherited labels — but lack a standard way to evaluate whether those segments are actually worth acting on. They may ship five clusters when three would suffice, operationalize a segment too small to target, or miss that two segments are statistically indistinct.

SegmentForge is a Python package that takes an existing labeled DataFrame and returns a structured segment-readiness verdict. It does not create segments; it evaluates them. Given a `segment_col` and a set of value, outcome, and behavior columns, it produces a scorecard, distinctiveness analysis, actionability flags, and an optional stability assessment — all summarized in plain English and packaged as an HTML report and Excel workbook a non-technical stakeholder can consume.

The scope boundary is the Python package itself and its outputs. SegmentForge does not integrate with CRM or activation systems in v1, does not run its own clustering, and does not require cloud connectivity.

---

## Target users and personas

### Primary — Data Analyst / Data Scientist
- **Role / title:** Analyst or data scientist who owns or inherits the segment labels.
- **What they do with the product:** Instantiates `SegmentProfiler`, supplies the DataFrame and column metadata, calls `.fit()`, reviews the scorecard and distinctiveness output, and uses the verdict to decide whether to hand the segments to downstream teams or revise them.
- **Context of use:** Programmatic use in a Jupyter notebook or script; comfortable with pandas; runs SegmentForge once or several times per segment iteration cycle. Expects clean Python objects and chainable methods.

### Secondary — Analytics Lead / Segment Owner
- **Role / title:** Team lead, analytics manager, or business owner responsible for the "go / no-go" decision on segments.
- **What they do with the product:** Opens the HTML report or Excel workbook produced by the analyst; reads the plain-English summary and warnings; uses the findings to approve, reject, or request revision of the proposed segments.
- **Context of use:** Typically not writing code; consuming the report artifact in a browser or Excel. Needs clear verdicts, labeled warnings, and an executive summary that requires no statistical background to interpret.

---

## User stories

- As a **data analyst**, I want to pass my labeled DataFrame and column metadata into `SegmentProfiler` in a single constructor call so that I can start evaluation without data wrangling inside the library.
- As a **data analyst**, I want to call `.fit()` and receive a `report` object so that I can access scorecards, distinctiveness results, and actionability flags programmatically.
- As a **data analyst**, I want to call `report.summary()` and get a plain-English verdict so that I can quickly assess overall segment quality before diving into details.
- As a **data analyst**, I want to call `report.to_html("path.html")` so that I can generate a self-contained HTML report to share with stakeholders.
- As a **data analyst**, I want the report to surface which segments are unstable, too small, or indistinct so that I can revise the segmentation before operationalizing it.
- As an **analytics lead**, I want the HTML report to include a plain-English executive summary and labeled warnings so that I can make a go/no-go decision without reading statistical output.
- As an **analytics lead**, I want an Excel workbook export so that I can share segment scorecards in a format familiar to non-technical stakeholders.
- As a **data analyst**, I want stability analysis to be optional so that I can run a quick evaluation without needing time-series data.

---

## Functional requirements

### 1. Data ingestion and configuration

- **FR-1.1** The analyst can instantiate `SegmentProfiler` with a DataFrame, a segment column name, and at least one of: `value_cols`, `outcome_cols`, `behavior_cols`.
  - **Acceptance criterion:** A `SegmentProfiler` with only `data`, `segment_col`, and `value_cols` supplied successfully calls `.fit()` without error. Missing optional column groups are silently skipped with a logged warning, not an exception.
  - **Dependencies:** pandas DataFrame as the only required external data format.

- **FR-1.2** The analyst can supply a `customer_id` column to enable per-customer deduplication and size calculations.
  - **Acceptance criterion:** When `customer_id` is supplied, segment size counts unique customers, not rows. When omitted, size counts rows and a warning is surfaced in the report.
  - **Dependencies:** None.

- **FR-1.3** The analyst can supply a `time_col` to enable optional stability analysis.
  - **Acceptance criterion:** When `time_col` is supplied, stability methods are available on the `report` object. When omitted, stability methods raise a descriptive `NotConfiguredError`, not a generic exception.
  - **Dependencies:** None.

### 2. Segment scorecard

- **FR-2.1** The analyst can access a per-segment scorecard table containing: segment size (count and % of total), revenue share, margin share, mean/median for all `value_cols`, outcome rates for all `outcome_cols`, and mean/median for all `behavior_cols`.
  - **Acceptance criterion:** `report.scorecard` returns a DataFrame (or equivalent) indexed by segment label, with one column per metric. Every supplied value, outcome, and behavior column appears. Segments with missing data in a column show NaN rather than erroring.
  - **Dependencies:** `value_cols`, `outcome_cols`, `behavior_cols` as supplied at construction.

- **FR-2.2** The scorecard includes outcome differences — the delta between each segment's outcome rate and the population mean for each `outcome_col`.
  - **Acceptance criterion:** For each `outcome_col`, the scorecard includes a `[col]_vs_mean` column showing the segment's outcome rate minus the population mean. Sign is consistent (positive = above average).
  - **Dependencies:** FR-2.1.

### 3. Segment distinctiveness

- **FR-3.1** The analyst can access a per-segment distinctiveness table showing which variables most distinguish each segment from the rest of the population.
  - **Acceptance criterion:** `report.distinctiveness` returns a structure that, for each segment, ranks the supplied columns by effect size (Cohen's d for continuous, odds ratio or log-odds for binary/categorical). Top distinguishing variables are surfaced first.
  - **Dependencies:** All supplied column groups.

- **FR-3.2** Standardized mean differences (SMD / Cohen's d) are computed for continuous variables; categorical variables show over-index ratios (segment rate / population rate).
  - **Acceptance criterion:** For a known DataFrame with planted differences, the SMD values match a hand-calculated reference within floating-point tolerance. Categorical over-index ratios are > 1 when the segment over-represents a category.
  - **Dependencies:** FR-3.1.

- **FR-3.3** The analyst can access a pairwise segment similarity matrix to identify clusters that are statistically indistinct from each other.
  - **Acceptance criterion:** `report.similarity_matrix` returns a square DataFrame of pairwise overlap or distance scores. Pairs with high similarity (threshold configurable, default: SMD < 0.2 across all variables) are flagged as "candidate merge."
  - **Dependencies:** FR-3.1, FR-3.2.

### 4. Actionability checks

- **FR-4.1** SegmentForge flags segments that are too small to operationalize, using a configurable minimum-size threshold (default: 100 customers or 1% of population, whichever is larger).
  - **Acceptance criterion:** Segments below the threshold appear in `report.warnings` with the message "Segment [X] is too small to operationalize (n=[size], threshold=[threshold])." The threshold is overridable at construction.
  - **Dependencies:** FR-2.1.

- **FR-4.2** SegmentForge flags when the total segment count exceeds a configurable threshold (default: 7), indicating the segmentation may be too granular to action.
  - **Acceptance criterion:** When segment count exceeds the threshold, a warning "Segmentation has [N] segments; consider consolidating to ≤ [threshold] for operational feasibility" appears in `report.warnings`.
  - **Dependencies:** FR-2.1.

- **FR-4.3** SegmentForge flags segments where outcome differences are not meaningfully large, using a configurable minimum effect size (default: |SMD| ≥ 0.2 on at least one `outcome_col`).
  - **Acceptance criterion:** Segments that do not meet the effect-size threshold on any outcome variable appear in `report.warnings` with the message "Segment [X] shows no meaningful outcome separation."
  - **Dependencies:** FR-3.2.

- **FR-4.4** SegmentForge produces a consolidated actionability verdict per segment: `actionable`, `marginal`, or `not actionable`, based on the combination of size, outcome separation, and similarity flags.
  - **Acceptance criterion:** `report.actionability` returns a Series indexed by segment label with one of the three verdict values. The verdict logic is documented and deterministic (same inputs always produce the same verdict).
  - **Dependencies:** FR-4.1, FR-4.2, FR-4.3.

### 5. Stability analysis (optional — requires `time_col`)

- **FR-5.1** When `time_col` is supplied, the analyst can assess segment profile drift across time periods.
  - **Acceptance criterion:** `report.stability.profile_drift()` returns a per-segment, per-period scorecard showing how key metrics change over time. Segments where a key metric shifts by more than a configurable threshold between adjacent periods are flagged as "drifting."
  - **Dependencies:** FR-2.1, `time_col` at construction.

- **FR-5.2** When `time_col` is supplied and `customer_id` is supplied, the analyst can assess segment migration — what fraction of customers change segments period-over-period.
  - **Acceptance criterion:** `report.stability.migration_matrix()` returns a period-over-period transition matrix showing the fraction of customers moving between segments. Segments with > configurable threshold (default: 20%) of members changing per period are flagged as "unstable."
  - **Dependencies:** FR-5.1, `customer_id` at construction.

- **FR-5.3** When `time_col` is supplied, the analyst can run a bootstrap stability check that resamples the data and measures how consistently segment profiles are recovered.
  - **Acceptance criterion:** `report.stability.bootstrap(n_iterations=100)` returns per-segment stability scores (0–1). Segments below a configurable threshold (default: 0.7) are flagged as "unstable."
  - **Dependencies:** FR-5.1.

### 6. Executive output

- **FR-6.1** The analyst can call `report.summary()` to print a plain-English verdict to stdout.
  - **Acceptance criterion:** `report.summary()` outputs a human-readable paragraph that names: (a) how many segments reduce to actionable groups, (b) which segments are flagged and why, (c) any segments identified as high-value or retention-sensitive based on outcome and value metrics. No statistical jargon in the output.
  - **Dependencies:** FR-2.1, FR-4.4.

- **FR-6.2** The analyst can call `report.to_html(path)` to produce a self-contained HTML report.
  - **Acceptance criterion:** The HTML file renders correctly in Chrome and Firefox without external dependencies. It includes: executive summary, scorecard table, distinctiveness highlights, actionability verdicts, warnings list, and (if stability was run) stability results. File size is under 5 MB for DataFrames up to 100K rows and 20 columns.
  - **Dependencies:** All report sections.

- **FR-6.3** The analyst can call `report.to_excel(path)` to produce an Excel workbook.
  - **Acceptance criterion:** The workbook contains at minimum: a Summary sheet with the plain-English verdict and warnings, a Scorecard sheet, a Distinctiveness sheet, and an Actionability sheet. Sheets use readable column headers, not internal variable names.
  - **Dependencies:** FR-2.1, FR-3.1, FR-4.4.

- **FR-6.4** Warnings are collected throughout `.fit()` and accessible programmatically.
  - **Acceptance criterion:** `report.warnings` returns a list of warning objects, each with a `segment`, `type`, and `message` field. The same warnings appear in the HTML report and Excel Summary sheet.
  - **Dependencies:** FR-4.1, FR-4.2, FR-4.3, FR-5.2 (if stability is run).

---

## Non-functional requirements

### Performance
- `.fit()` completes in under 60 seconds for a DataFrame of 500K rows, 10 columns, and 10 segments on a standard analyst laptop (4-core, 16 GB RAM). This is a soft target — flag in the Tech Spec if any computation (bootstrap, pairwise similarity) requires explicit async or parallel execution to meet it.
- Bootstrap stability (`n_iterations=100`) completes in under 5 minutes on the same hardware. Slower runs should surface a progress indicator, not hang silently.

### Reliability
- SegmentForge must degrade gracefully when optional column groups are missing: compute what is possible with the supplied columns and warn about what was skipped. No unhandled exceptions on valid DataFrames with partial column sets.
- If `.fit()` encounters an unrecoverable error (malformed input, type mismatch), it raises a descriptive, user-facing exception class (not a raw pandas or numpy trace).

### Security
- None required. SegmentForge is a pure-computation local library with no network calls, authentication, or data persistence.

### Accessibility
- The HTML report must use semantic HTML (proper heading hierarchy, table headers, `<th scope>`). No hard-coded color-only encoding of warnings — text labels required alongside any color indicator.
- No WCAG conformance level specified for v1; basic semantic correctness is the bar.

### Compliance
- None required. SegmentForge does not process PII at the library level; data handling obligations belong to the caller.

---

## Out-of-scope

- **Clustering / segment creation.** SegmentForge evaluates existing labeled segments; it does not run K-means, DBSCAN, or any other algorithm to produce them.
- **CRM or activation system integration.** No API calls to Salesforce, HubSpot, Braze, or any external system in v1. Actionability checks are statistical only.
- **Real-time or streaming evaluation.** SegmentForge is a batch, in-memory tool. No streaming data sources, no scheduled re-runs, no event triggers.
- **Automated segment merging or splitting.** SegmentForge flags candidates for merge or split; it does not perform the operation.
- **RevOps / Marketing Ops persona.** The downstream consumer of segment verdicts is not a modeled persona in v1.
- **Predictive or prescriptive outputs.** SegmentForge describes and evaluates; it does not predict what a segment will do or prescribe marketing actions.
- **Multi-language support.** Plain-English output only in v1.
- **Cloud or distributed execution.** No Spark, Dask, or cloud-native compute. Pandas in-memory only.

---

## Open product questions

- **OPQ-1 (Tech Spec input):** What is the right default similarity threshold for "candidate merge" (FR-3.3)? The 0.2 SMD default is a starting point — should it be configurable at construction or only as a method argument? Settle in Tech Spec.
- **OPQ-2 (resolved):** User indicated minor corrections to business context recap but did not specify them. Treated as largely confirmed; no material changes identified.
- **OPQ-3 (Tech Spec input):** Bootstrap stability (FR-5.3) at 100 iterations may be slow for large DataFrames. Tech Spec should evaluate whether this requires parallel execution or whether a lower default iteration count is more appropriate.
- **OPQ-4 (Tech Spec input):** The `report` object's internal structure — whether it stores intermediate DataFrames eagerly or lazily — should be settled in Tech Spec.
- **OPQ-5 (v2 candidate):** CRM field mapping for actionability checks. Deferred to v2.
- **OPQ-6 (Tech Spec input):** API design shape (`SegmentProfiler` constructor and method signatures) is illustrative only; Tech Spec owns the final contract.

---

## Acceptance criteria summary

| Capability | Top-level acceptance criterion |
|---|---|
| Data ingestion | `SegmentProfiler` with only `data`, `segment_col`, and `value_cols` calls `.fit()` without error; missing optional groups warn rather than fail. |
| Segment scorecard | `report.scorecard` returns a complete per-segment metric table for all supplied column groups. |
| Segment distinctiveness | `report.distinctiveness` ranks variables by effect size per segment; `report.similarity_matrix` flags candidate merges. |
| Actionability checks | `report.actionability` returns a three-value verdict per segment; all flags appear in `report.warnings`. |
| Stability analysis | When `time_col` supplied, all three stability methods are available and flag drift/instability above configurable thresholds. |
| Executive output | `report.summary()`, `report.to_html()`, and `report.to_excel()` all produce complete, stakeholder-readable outputs without additional post-processing. |
