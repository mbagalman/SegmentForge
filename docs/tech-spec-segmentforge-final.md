# Tech Spec: SegmentForge
**Stage:** Tech Spec (Final)
**Project:** SegmentForge
**Date:** 2026-05-22
**Upstream artifacts:** prd-segmentforge.md, tech-spec-segmentforge-draft.md, adr-001-html-report-generation.md, adr-002-extension-architecture.md, adr-003-bootstrap-parallelism.md

---

## Assumptions and inferred inputs

| Input | Source | Notes |
|---|---|---|
| Product behavior | supplied (PRD §Functional requirements) | — |
| Non-functional targets (performance, reliability) | supplied (PRD §Non-functional requirements) | — |
| Python 3.10+ | user-confirmed | Stated in Phase 1. Modern syntax and type hints in scope. |
| PyPI open-source distribution | user-confirmed | Standard `pyproject.toml` setup, semantic versioning, public repo. |
| scikit-learn-style API (fit/transform pattern) | inferred | User had no preference; sklearn style chosen for familiarity with data science audience and composability. |
| Greenfield build | user-confirmed | No existing codebase. |
| CRM actionability mapping deferred to v2 | supplied (PRD §Out-of-scope) | — |
| HTML report: Jinja2 + matplotlib base64 PNG | supplied (ADR-001, Status: accepted) | — |
| Extension architecture: closed design, no extension points | supplied (ADR-002, Status: accepted) | — |
| Bootstrap parallelism: joblib Parallel / delayed | supplied (ADR-003, Status: accepted) | — |

---

## Problem statement

SegmentForge is a new open-source Python package that accepts a labeled pandas DataFrame and returns a structured segment-readiness verdict — scorecard, distinctiveness measures, actionability flags, optional stability estimates, and an executive-ready HTML/Excel output. The engineering work is a greenfield library build: define the public API, design the internal computation pipeline, implement the statistical engine and report renderers, and ship a pip-installable package to PyPI. There is no existing system to retrofit.

---

## System context diagram

```
Caller (Analyst in a Jupyter notebook / Python script)
    │
    │  df, segment_col, value_cols, outcome_cols,
    │  behavior_cols, customer_id, time_col
    ▼
┌──────────────────────────────────────────────────────┐
│                    SegmentForge                       │
│                                                      │
│  SegmentProfiler.fit()                               │
│       │                                              │
│       ├── Statistics Engine                          │
│       │       (scorecard, effect sizes, similarity)  │
│       │                                              │
│       ├── Actionability Checker                      │
│       │       (size, separation, count flags)        │
│       │                                              │
│       └── Stability Engine  [optional]               │
│               (drift, migration, bootstrap)          │
│               [bootstrap parallelized via joblib]    │
│                                                      │
│  → SegmentReport                                     │
│       ├── .scorecard          (DataFrame)            │
│       ├── .distinctiveness    (DataFrame)            │
│       ├── .similarity_matrix  (DataFrame)            │
│       ├── .actionability      (Series)               │
│       ├── .warnings           (list[Warning])        │
│       ├── .summary()          (stdout)               │
│       ├── .to_html(path)      (file)                 │
│       ├── .to_excel(path)     (file)                 │
│       └── .stability          (StabilityReport)      │
└──────────────────────────────────────────────────────┘
    │                              │
    ▼                              ▼
HTML report file             Excel workbook file
(Jinja2 + matplotlib         (.xlsx via openpyxl)
 base64 PNG, no CDN)
```

**Runtime dependencies:** pandas, numpy, scipy, openpyxl, Jinja2, matplotlib, joblib. No network calls. No database. No authentication surface.

---

## Component breakdown

### 1. `SegmentProfiler` — Configuration and orchestration

**Responsibility:** Accept and validate all caller-supplied configuration at construction time. On `.fit()`, orchestrate the computation pipeline in the correct order and return a fully-populated `SegmentReport`. This is the only public entry point for analysis; callers never instantiate the internal engines directly.

**Owned data:** The validated configuration object (`_config: ProfilerConfig`) and the input DataFrame (held by reference; not copied unless `copy=True` is passed at construction).

**Dependencies out:** `StatisticsEngine`, `ActionabilityChecker`, `StabilityEngine` (conditional on `time_col`).

**Non-functional posture:** Validates column existence and basic type compatibility at construction time (fast, no computation). Heavy computation deferred to `.fit()`. `.fit()` is synchronous and blocking.

**Rationale:** Separating configuration from computation means column-name typos and type mismatches surface immediately, not after a 30-second `.fit()` run. The object is introspectable before fit.

---

### 2. `StatisticsEngine` — Metric computation

**Responsibility:** Compute all per-segment metrics: scorecard values (size, value/outcome/behavior aggregates, outcome deltas vs. population), effect sizes (Cohen's d for continuous, over-index ratios for categorical/binary), pairwise similarity matrix. Returns typed result objects consumed by `SegmentReport`.

**Owned data:** None persistent. Accepts the DataFrame and config; returns immutable result dataclasses.

**Dependencies out:** `numpy`, `scipy.stats`.

**Non-functional posture:** The performance target (`.fit()` < 60 seconds for 500K rows, 10 columns, 10 segments) lives primarily here. The pairwise similarity matrix is O(S² × C); for expected S ≤ 20 and C ≤ 50 this is not a performance risk. Log a warning if bounds are exceeded.

**Rationale:** Isolating statistics from orchestration makes the computation logic independently testable against known reference outputs. Statistical correctness is the hardest thing to verify; keeping it in one place makes auditing tractable.

---

### 3. `ActionabilityChecker` — Rule-based verdict engine

**Responsibility:** Apply the configured actionability rules to `StatisticsEngine` output and produce per-segment verdicts (`actionable` / `marginal` / `not actionable`) and a `list[Warning]`. Rules cover: minimum segment size, maximum segment count, minimum outcome effect size, and pairwise similarity threshold.

**Owned data:** None persistent. Stateless; takes `StatisticsEngine` results and config thresholds, returns verdicts and warnings.

**Dependencies out:** None beyond stdlib and internal result types.

**Non-functional posture:** Deterministic and fast. Same inputs always produce the same outputs.

**Rationale:** Separating rule logic from statistics means thresholds can be changed and tested independently. The verdict logic is a documented priority-ordered rule chain.

**Verdict rule chain:**
1. If size < `min_size_threshold` → `not actionable`.
2. Else if no `outcome_col` has |SMD| ≥ `min_effect_size` → `marginal`.
3. Else if segment is flagged as a "candidate merge" peer by similarity → `marginal`.
4. Else → `actionable`.

A segment failing rule 1 skips rules 2–4. All warnings are collected regardless of verdict.

---

### 4. `StabilityEngine` — Optional temporal analysis

**Responsibility:** When `time_col` (and optionally `customer_id`) is supplied, compute profile drift across periods, a customer migration matrix, and bootstrap stability scores. Exposed via `SegmentReport.stability`.

**Owned data:** None persistent. Returns `StabilityReport` containing per-method result DataFrames.

**Dependencies out:** `StatisticsEngine` (reused for per-period scorecard computation), `numpy`, `joblib`.

**Non-functional posture:** Bootstrap at 100 iterations is parallelized via `joblib.Parallel(n_jobs=-1)`. On a 4-core laptop this reduces the 50–200 second single-threaded range to approximately 15–65 seconds, within the 5-minute PRD soft target. If `joblib` fails to spawn workers (restricted environment), fall back to sequential execution with a logged warning. All objects passed to worker processes must be picklable (numpy arrays and DataFrames only; no lambdas or open file handles).

**Rationale:** Stability is optional and adds significant complexity; isolating it means the core path (scorecard + distinctiveness + actionability) can be developed, tested, and shipped independently. Parallelism preserves the 100-iteration default for rigorous stability estimates without exceeding the time budget.

---

### 5. `SegmentReport` — Results container and output facade

**Responsibility:** Hold all computed results from `.fit()` as typed, immutable properties. Expose `.summary()`, `.to_html()`, `.to_excel()`, and `.stability` (if configured). Act as the stable public API surface; internal engine result types are not exposed directly.

**Owned data:** All computed artifacts (scorecard DataFrame, distinctiveness DataFrame, similarity matrix, actionability Series, warnings list, optional StabilityReport). Held as instance attributes set at construction; no lazy re-computation after `.fit()`.

**Dependencies out:** `ReportRenderer` (for HTML and Excel output). No extension points (per ADR-002 — closed design; the public API surface is `SegmentProfiler` + `SegmentReport` only).

**Rationale for eager storage:** Users accessing `report.scorecard` multiple times should not re-trigger computation. Eager storage keeps the report object simple and predictable.

---

### 6. `ReportRenderer` — Output formatting

**Responsibility:** Translate `SegmentReport` internals into a self-contained HTML file and an `.xlsx` workbook. Per ADR-001: HTML is generated via Jinja2 templates with matplotlib charts (bar charts for scorecard comparisons, heatmap for similarity matrix) embedded as base64-encoded PNG `<img>` tags. No runtime CDN calls. Excel is generated via `openpyxl` directly.

**Owned data:** None persistent. Accepts the `SegmentReport` and a path; writes to disk atomically (write to temp file, rename on success).

**Dependencies out:** `openpyxl`, `Jinja2`, `matplotlib`.

**Template architecture:** Jinja2 templates use named blocks (`{% block executive_summary %}`, `{% block scorecard %}`, `{% block distinctiveness %}`, `{% block similarity %}`, `{% block actionability %}`, `{% block stability %}`, `{% block warnings %}`). This is a low-cost internal design choice that keeps the door open for v2 extension points (per ADR-002 Neutral consequences) without constituting a public commitment.

**Rationale:** Separating rendering from results means the report object's shape is stable regardless of output format. The Jinja2 + matplotlib choice (ADR-001) provides chart-quality output for the Analytics Lead persona at a minimal dependency and file-size cost.

---

## Data model

SegmentForge is a stateless computation library — there is no persistence layer. The data model is the set of typed Python objects passed between components.

### `ProfilerConfig`
Immutable dataclass. Holds all constructor arguments after validation: `segment_col`, `customer_id` (optional), `value_cols`, `outcome_cols`, `behavior_cols`, `time_col` (optional), plus all threshold parameters (`min_size_threshold`, `max_segment_count`, `min_effect_size`, `similarity_threshold`). Created by `SegmentProfiler.__init__()`.

### `ScorecardResult`
DataFrame indexed by segment label. Columns: `n` (count), `pct_of_total`, one column per `value_col` for mean and median, one column per `outcome_col` for rate and delta-vs-mean, one column per `behavior_col` for mean. Produced by `StatisticsEngine`.

### `DistinctivenessResult`
DataFrame with MultiIndex (segment, variable). Columns: `effect_size` (float), `effect_type` (enum: `cohens_d` | `over_index_ratio`), `rank_within_segment` (int, 1 = most distinguishing). Produced by `StatisticsEngine`.

### `SimilarityMatrix`
Square DataFrame indexed and columned by segment label. Values are average |SMD| across all variables between each pair. Diagonal is 0.0. `is_candidate_merge` boolean matrix derived at the `similarity_threshold`. Produced by `StatisticsEngine`.

### `Warning`
Dataclass: `segment` (str | None — None for population-level warnings), `warning_type` (enum: `too_small` | `no_outcome_separation` | `candidate_merge` | `too_many_segments` | `missing_customer_id` | `missing_column_group`), `message` (str).

### `ActionabilityVerdict`
pandas Series indexed by segment label. Values: `"actionable"` | `"marginal"` | `"not actionable"`. Produced by `ActionabilityChecker`.

### `StabilityReport`
Container object with three lazy methods (computed on first call, cached thereafter): `.profile_drift()` → DataFrame, `.migration_matrix()` → DataFrame (requires `customer_id`), `.bootstrap(n_iterations, n_jobs)` → DataFrame. Produced by `StabilityEngine`.

---

## Interfaces

### Public Python API

The public interface is the contract against which all tests are written and all documentation is generated. Internal engine types are not part of the public interface. No extension points exist in v1 (per ADR-002).

**`SegmentProfiler.__init__`**

```python
SegmentProfiler(
    data: pd.DataFrame,
    segment_col: str,
    customer_id: str | None = None,
    value_cols: list[str] | None = None,
    outcome_cols: list[str] | None = None,
    behavior_cols: list[str] | None = None,
    time_col: str | None = None,
    # Actionability thresholds — all overridable
    min_size_threshold: int | float = 100,   # int = absolute; float = fraction of N
    max_segment_count: int = 7,
    min_effect_size: float = 0.2,
    similarity_threshold: float = 0.2,
    copy: bool = False,
)
```

**Failure semantics at construction:** Raises `SegmentForgeConfigError` (a `ValueError` subclass) if: `segment_col` not in `data`; any named column in any column group not in `data`; `segment_col` has fewer than 2 distinct values; all optional column groups are `None`. Does not raise on missing `customer_id` — warns at fit time.

**`SegmentProfiler.fit() → SegmentReport`**

Synchronous. Runs the full pipeline. Raises `SegmentForgeError` (a `RuntimeError` subclass) on unrecoverable internal errors. Returns a fully-populated `SegmentReport`.

**`SegmentReport` property and method contract**

| Surface | Type | Notes |
|---|---|---|
| `.scorecard` | `pd.DataFrame` | Indexed by segment label. Always populated. |
| `.distinctiveness` | `pd.DataFrame` | MultiIndex (segment, variable). Always populated. |
| `.similarity_matrix` | `pd.DataFrame` | Square, indexed by segment label. Always populated. |
| `.actionability` | `pd.Series` | Indexed by segment label. Always populated. |
| `.warnings` | `list[Warning]` | May be empty. Always populated. |
| `.summary()` | `None` | Prints plain-English verdict to stdout. |
| `.to_html(path: str \| Path)` | `None` | Writes self-contained HTML file. Raises `IOError` on path problems. |
| `.to_excel(path: str \| Path)` | `None` | Writes `.xlsx` workbook. Raises `IOError` on path problems. |
| `.stability` | `StabilityReport` | Raises `SegmentForgeConfigError` if `time_col` was not supplied. |

**`StabilityReport.bootstrap` signature**

```python
def bootstrap(
    self,
    n_iterations: int = 100,
    n_jobs: int = -1,        # -1 = all cores; passed through to joblib.Parallel
) -> pd.DataFrame:
    ...
```

`n_jobs` is exposed as an optional argument so callers in parallelized outer loops can limit core usage. Default of `-1` (all cores) is appropriate for the primary use case.

**Idempotency:** All `.to_html()` and `.to_excel()` calls are idempotent — same inputs always produce the same output file.

**Versioning:** Semantic versioning. Public API is stable from 1.0.0. Internal engine types are excluded from `__all__` and may change across minor versions.

---

## Failure modes and reliability targets

### FM-1: Invalid input at construction
**Mode:** Misspelled column name, wrong DataFrame, or no column groups supplied.
**Target:** Fail fast with a descriptive error before any computation (< 100ms).
**Handling:** `SegmentForgeConfigError` at `__init__`.

### FM-2: Missing optional column group at fit time
**Mode:** Caller supplies `value_cols` but not `outcome_cols`; outcome-dependent checks cannot run.
**Target:** Compute everything possible; warn about what was skipped. No exception.
**Handling:** Each dependent computation emits a `Warning` with `warning_type=missing_column_group`. The report is still returned.

### FM-3: Segment with all-NaN values in a column
**Mode:** A segment has no non-null values for a given metric column.
**Target:** That cell in the scorecard shows `NaN`; effect size for that pair shows `NaN`. No exception; warning emitted if NaN affects actionability verdict.
**Handling:** All aggregations use `skipna=True`. Effect size returns `NaN` when std=0 or n=0.

### FM-4: Single-segment or zero-segment input
**Mode:** `segment_col` has fewer than 2 distinct values.
**Target:** Raise `SegmentForgeConfigError` at construction.
**Handling:** Validated at `__init__`.

### FM-5: Performance degradation on large inputs
**Mode:** DataFrame or bootstrap run exceeds the PRD soft targets.
**Target:** `.fit()` < 60 seconds for 500K rows / 10 columns / 10 segments. Bootstrap < 5 minutes for same (met via joblib parallelism per ADR-003).
**Handling:** No hard timeout. LOG at INFO during bootstrap (every 10 iterations). Emit `logging.WARNING` if input size × segment count × column count exceeds a calibrated threshold.

### FM-6: joblib worker spawn failure
**Mode:** Restricted execution environment prevents `joblib` from spawning subprocesses.
**Target:** Fall back to sequential execution; no unhandled exception.
**Handling:** Catch the joblib error, log a `WARNING` ("Bootstrap falling back to sequential execution: [reason]"), re-run iterations in a single thread.

### FM-7: File write failure in `.to_html()` / `.to_excel()`
**Mode:** Read-only path or non-existent directory.
**Target:** Raise `IOError` with a message naming the path and OS error. No partial file left on disk.
**Handling:** Check path writeability before rendering. Write to a temp file; rename atomically on success.

---

## Security considerations

SegmentForge is a local computation library with no network calls, no authentication, and no persistence.

**Authentication / Authorization:** None required. Access control is the caller's responsibility.

**Data handling in transit:** Not applicable — no network I/O.

**Data handling at rest:** Only the HTML and Excel files explicitly requested by the caller are written. The atomic-write temp file is deleted on success or failure; no other files are created.

**Data handling in logs:** Log messages must not include row-level data values or customer IDs — only column names, segment labels, and aggregate statistics. Callers configure their own log handlers.

**HTML output:** All segment labels and column names written into HTML must be escaped with standard HTML escaping to prevent XSS. `Jinja2` auto-escaping is enabled for all templates.

**Excel output:** No formula strings are constructed from user data; `openpyxl` writes values only. No formula injection risk.

**Secrets management:** None. No credentials of any kind.

**Compliance:** None required at the library level. Callers handling PII are responsible for their own obligations.

---

## Observability

**Logging (logger name `segmentforge`, `NullHandler` by default per PEP 282):**

| Level | What is logged |
|---|---|
| `DEBUG` | Per-component timing; bootstrap iteration count on completion. |
| `INFO` | Bootstrap progress every 10 iterations. Column groups skipped. joblib sequential fallback notice. |
| `WARNING` | Input size × complexity exceeds soft performance threshold. NaN rate above 20% in a segment/column. Missing `customer_id` when `time_col` is supplied. |
| `ERROR` | Unrecoverable internal errors before raising `SegmentForgeError`. |

**Metrics / Traces:** Not applicable — library context.

---

## Cross-cutting concerns

- **Packaging:** `pyproject.toml`. Runtime dependencies: `pandas`, `numpy`, `scipy`, `openpyxl`, `Jinja2`, `matplotlib`, `joblib`. Optional extras: `[stability]` (no additional deps in v1 — `joblib` is in core; this group reserved for future heavier stability deps); `[dev]` for `pytest`, `pytest-cov`, `ruff`, `mypy`, `tqdm`.
- **Python version:** 3.10+ (`python_requires = ">=3.10"`). `str | None` syntax throughout; no `Optional[str]`.
- **Configuration:** All thresholds are constructor arguments with documented defaults. No config files, env vars, or global state.
- **Testing:** `pytest` + `pytest-cov`. Coverage target: 90%. Statistical correctness tests use hand-calculated reference values. Test fixtures use synthetic DataFrames with planted differences for deterministic expected outputs.
- **Type annotations:** All public interfaces fully annotated. `mypy` strict mode. `py.typed` marker included.
- **Versioning:** Semantic versioning. Public API `__all__`-gated. Breaking changes → major bump; additions → minor; fixes → patch.
- **CI:** GitHub Actions: `ruff` lint, `mypy` type-check, `pytest`, `python -m build`, PyPI publish via Trusted Publisher on tag.
- **HTML templates:** Jinja2 auto-escaping enabled. Named template blocks used throughout (per `ReportRenderer` component spec) for internal maintainability.
- **tqdm integration:** Optional. If `tqdm` is installed, bootstrap progress uses a tqdm bar; otherwise falls back to INFO logging. No hard dependency; listed in `[dev]` extras only.
- **Feature flagging / migration:** Not applicable in v1.

---

## Open architectural questions

- **Q-001 — HTML report generation strategy.** Resolved (see ADR-001-html-report-generation).

- **Q-002 — Extension architecture for custom metrics and rules.** Resolved (see ADR-002-extension-architecture).

- **Q-003 — Parallel computation strategy for bootstrap stability.** Resolved (see ADR-003-bootstrap-parallelism).
