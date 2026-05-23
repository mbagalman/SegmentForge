# Tech Spec: SegmentForge
**Stage:** Tech Spec (Draft)
**Project:** SegmentForge
**Date:** 2026-05-22
**Upstream artifacts:** prd-segmentforge.md

---

## Assumptions and inferred inputs

| Input | Source | Notes |
|---|---|---|
| Product behavior | supplied (PRD §Functional requirements) | — |
| Non-functional targets (performance, reliability) | supplied (PRD §Non-functional requirements) | — |
| Python 3.10+ | user-confirmed | Stated in Phase 1. Modern syntax and type hints in scope. |
| PyPI open-source distribution | user-confirmed | Standard `pyproject.toml` setup, semantic versioning, public repo. |
| scikit-learn-style API (fit/transform pattern) | inferred | User had no preference; sklearn style chosen for familiarity with data science audience and composability. Correct if wrong before implementation. |
| Greenfield build | user-confirmed | No existing codebase. No current-architecture summary required. |
| CRM actionability mapping deferred to v2 | supplied (PRD §Out-of-scope, user-confirmed) | — |
| HTML report: no external JS CDN dependencies | inferred | PRD requires self-contained HTML. Interpreted as: no runtime CDN calls. All assets must be inlined or bundled. |
| No cloud connectivity, no async I/O | supplied (PRD §Out-of-scope) | Pure local computation. No network calls in v1. |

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
(self-contained, no CDN)     (.xlsx)
```

**External dependencies (runtime):** pandas, numpy, scipy (stats), openpyxl (Excel output), Jinja2 + matplotlib (HTML report — per ADR-001). No network calls. No database. No authentication surface.

---

## Component breakdown

### 1. `SegmentProfiler` — Configuration and orchestration

**Responsibility:** Accept and validate all caller-supplied configuration at construction time. On `.fit()`, orchestrate the computation pipeline in the correct order and return a fully-populated `SegmentReport`. This is the only public entry point for analysis; callers never instantiate the internal engines directly.

**Owned data:** The validated configuration object (`_config: ProfilerConfig`) and the input DataFrame (held by reference; not copied unless a copy is explicitly requested via a `copy=True` flag).

**Dependencies out:** `StatisticsEngine`, `ActionabilityChecker`, `StabilityEngine` (conditional).

**Non-functional posture:** Validates column existence and basic type compatibility at construction time (fast, no computation). Heavy computation deferred to `.fit()`. `.fit()` is synchronous and blocking; callers are responsible for running it off the main thread if needed in notebook contexts.

**Rationale:** Separating configuration from computation means column-name typos and type mismatches surface immediately, not after a 30-second `.fit()` run. It also makes the object introspectable before fit — a user can print the profiler to see what it will compute.

---

### 2. `StatisticsEngine` — Metric computation

**Responsibility:** Compute all per-segment metrics: scorecard values (size, value/outcome/behavior aggregates, outcome deltas vs. population), effect sizes (Cohen's d for continuous, over-index ratios for categorical/binary), pairwise similarity matrix. Returns typed result objects consumed by `SegmentReport`.

**Owned data:** None persistent. Accepts the DataFrame and config; returns immutable result dataclasses.

**Dependencies out:** `numpy`, `scipy.stats`.

**Non-functional posture:** The performance target (`.fit()` < 60 seconds for 500K rows, 10 columns, 10 segments) lives primarily here. The pairwise similarity matrix is O(S² × C) where S = segment count and C = column count; for the expected S ≤ 20 and C ≤ 50, this is not a performance risk. If S or C exceeds those bounds, log a warning.

**Rationale:** Isolating statistics from orchestration means the computation logic is independently testable against known outputs. Statistical correctness is the hardest thing to verify in the system; keeping it in one place with clear inputs and outputs makes auditing tractable.

---

### 3. `ActionabilityChecker` — Rule-based verdict engine

**Responsibility:** Apply the configured actionability rules to the `StatisticsEngine` output and produce per-segment verdicts (`actionable` / `marginal` / `not actionable`) and a `list[Warning]`. Rules cover: minimum segment size, maximum segment count, minimum outcome effect size, and pairwise similarity threshold.

**Owned data:** None persistent. Stateless; takes `StatisticsEngine` results and config thresholds, returns verdicts and warnings.

**Dependencies out:** None beyond stdlib and the internal result types.

**Non-functional posture:** Deterministic and fast (no heavy computation). Same inputs always produce the same outputs.

**Rationale:** Separating rule logic from statistics means thresholds can be changed, tested, and reasoned about independently from the mathematical computation. The verdict logic is documented as a priority-ordered rule chain, not an ad-hoc if-else tree.

**Verdict rule chain (design decision, not open):**
1. If size < `min_size_threshold` → `not actionable`.
2. Else if no `outcome_col` has |SMD| ≥ `min_effect_size` → `marginal`.
3. Else if segment is flagged as a "candidate merge" peer by similarity → `marginal`.
4. Else → `actionable`.

A segment that fails rule 1 skips rules 2–4. All fired warnings are collected regardless of verdict.

---

### 4. `StabilityEngine` — Optional temporal analysis

**Responsibility:** When `time_col` (and optionally `customer_id`) is supplied, compute profile drift across periods, a customer migration matrix, and bootstrap stability scores. Exposed via the `SegmentReport.stability` sub-object.

**Owned data:** None persistent. Returns `StabilityReport` containing per-method result DataFrames.

**Dependencies out:** `StatisticsEngine` (reused for per-period scorecard computation), `numpy`, and — depending on Q-003 resolution — optionally `joblib`.

**Non-functional posture:** Bootstrap at 100 iterations with a 500K-row DataFrame is the performance-sensitive path. Whether this meets the < 5-minute PRD target without parallelism is the crux of Q-003.

**Rationale:** Stability is optional and adds significant complexity; isolating it means the core path (scorecard + distinctiveness + actionability) can be developed, tested, and shipped independently.

---

### 5. `SegmentReport` — Results container and output facade

**Responsibility:** Hold all computed results from `.fit()` as typed, immutable properties. Expose `.summary()`, `.to_html()`, `.to_excel()`, and `.stability` (if configured). Act as the stable public API surface for result access; internal engine result types are not exposed directly.

**Owned data:** All computed artifacts (scorecard DataFrame, distinctiveness DataFrame, similarity matrix, actionability Series, warnings list, optional StabilityReport). Held as instance attributes set at construction; no lazy re-computation after `.fit()`.

**Dependencies out:** `ReportRenderer` (for HTML and Excel output). Extension point for custom renderers is open — see Q-002.

**Rationale for eager storage:** Users accessing `report.scorecard` multiple times should not re-trigger computation. Eagerly storing results at `.fit()` time keeps the report object simple and predictable.

---

### 6. `ReportRenderer` — Output formatting

**Responsibility:** Translate `SegmentReport` internals into a self-contained HTML file and an `.xlsx` workbook. Per ADR-001: HTML generation uses Jinja2 templates with matplotlib charts embedded as base64-encoded PNG images. Excel generation uses `openpyxl` directly.

**Owned data:** None persistent. Accepts the `SegmentReport` and a path; writes to disk.

**Dependencies out:** `openpyxl`, `Jinja2`, `matplotlib`.

**Rationale:** Separating rendering from results means the report object's shape is stable regardless of output format. Adding a new output format in the future is additive, not disruptive.

---

## Data model

SegmentForge is a stateless computation library — there is no persistence layer. The "data model" is the set of typed Python objects passed between components.

### `ProfilerConfig`
Immutable dataclass. Holds all constructor arguments after validation: `segment_col`, `customer_id` (optional), `value_cols`, `outcome_cols`, `behavior_cols`, `time_col` (optional), plus all threshold parameters (`min_size_threshold`, `max_segment_count`, `min_effect_size`, `similarity_threshold`). Created by `SegmentProfiler.__init__()`.

### `ScorecardResult`
DataFrame indexed by segment label. Columns: `n` (count), `pct_of_total`, one column per `value_col` for mean and median, one column per `outcome_col` for rate and delta-vs-mean, one column per `behavior_col` for mean. Produced by `StatisticsEngine`.

### `DistinctivenessResult`
DataFrame with MultiIndex (segment, variable). Columns: `effect_size` (float), `effect_type` (enum: `cohens_d` | `over_index_ratio`), `rank_within_segment` (int, 1 = most distinguishing). Produced by `StatisticsEngine`.

### `SimilarityMatrix`
Square DataFrame indexed and columned by segment label. Values are average |SMD| across all variables between each pair. Diagonal is 0.0. `is_candidate_merge` boolean matrix derived at the `similarity_threshold`. Produced by `StatisticsEngine`.

### `Warning`
Dataclass: `segment` (str | None — None for population-level warnings), `warning_type` (enum: `too_small` | `no_outcome_separation` | `candidate_merge` | `too_many_segments` | `missing_customer_id` | `missing_column_group`), `message` (str). Produced by `ActionabilityChecker` and `SegmentProfiler` (column-group warnings).

### `ActionabilityVerdict`
pandas Series indexed by segment label. Values: `"actionable"` | `"marginal"` | `"not actionable"`. Produced by `ActionabilityChecker`.

### `StabilityReport`
Container object with three lazy methods (computed on first call, then cached): `.profile_drift()` → DataFrame, `.migration_matrix()` → DataFrame (requires `customer_id`), `.bootstrap(n_iterations)` → DataFrame. Produced by `StabilityEngine`.

---

## Interfaces

### Public Python API

The public interface is the contract against which all tests are written and all documentation is generated. Internal engine types are not part of the public interface.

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
    min_size_threshold: int | float = 100,     # int = absolute; float = fraction of N
    max_segment_count: int = 7,
    min_effect_size: float = 0.2,
    similarity_threshold: float = 0.2,
)
```

**Failure semantics at construction:** Raises `SegmentForgeConfigError` (a `ValueError` subclass) with a descriptive message if: `segment_col` not in `data`; any named column in any column group not in `data`; `segment_col` has fewer than 2 distinct values; all optional column groups are `None`. Does not raise on missing `customer_id` — warns at fit time.

**`SegmentProfiler.fit() → SegmentReport`**

Synchronous. Runs the full pipeline. Raises `SegmentForgeError` (a `RuntimeError` subclass) on unrecoverable internal errors with a message pointing to the column and operation. Returns a fully-populated `SegmentReport`.

**`SegmentReport` property and method contract**

| Surface | Type | Notes |
|---|---|---|
| `.scorecard` | `pd.DataFrame` | Indexed by segment label. Always populated after `.fit()`. |
| `.distinctiveness` | `pd.DataFrame` | MultiIndex (segment, variable). Always populated. |
| `.similarity_matrix` | `pd.DataFrame` | Square, indexed by segment label. Always populated. |
| `.actionability` | `pd.Series` | Indexed by segment label. Always populated. |
| `.warnings` | `list[Warning]` | May be empty. Always populated. |
| `.summary()` | `None` | Prints to stdout. No return value. |
| `.to_html(path: str \| Path)` | `None` | Writes file. Raises `IOError` on path problems. |
| `.to_excel(path: str \| Path)` | `None` | Writes file. Raises `IOError` on path problems. |
| `.stability` | `StabilityReport` | Raises `SegmentForgeConfigError` if `time_col` was not supplied. |

**Idempotency:** All `.to_html()` and `.to_excel()` calls are idempotent — same inputs always produce the same output file. No side effects beyond writing the file.

**Versioning strategy:** Semantic versioning. The public API surface above is stable from 1.0.0. Internal engine types are explicitly not part of the public API and may change across minor versions. This boundary is documented in the package's `__init__.py` via `__all__`.

---

## Failure modes and reliability targets

### FM-1: Invalid input at construction
**Mode:** Caller passes a misspelled column name, wrong DataFrame, or no column groups.
**Target:** Fail fast with a descriptive error before any computation. Construction should complete in < 100ms regardless of DataFrame size.
**Handling:** `SegmentForgeConfigError` at `__init__`. Never silently proceed with bad config.

### FM-2: Missing optional column group at fit time
**Mode:** Caller supplies `value_cols` but not `outcome_cols`; actionability checks that depend on outcome separation cannot run.
**Target:** Compute everything possible; warn about what was skipped. No exception.
**Handling:** Each dependent computation checks whether its required column group was configured and emits a `Warning` with `warning_type=missing_column_group` if not. The report is still returned.

### FM-3: Segment with all-NaN values in a column
**Mode:** A segment has no non-null values for a given metric column.
**Target:** That cell in the scorecard shows `NaN`; downstream effect-size computation for that column/segment pair shows `NaN`. No exception; a warning is emitted if `NaN` affects actionability verdict computation.
**Handling:** All aggregation functions use `skipna=True` (pandas default). Effect size returns `NaN` when std=0 or n=0 for a segment.

### FM-4: Single-segment or zero-segment input
**Mode:** The `segment_col` has only one distinct value, or is empty.
**Target:** Raise `SegmentForgeConfigError` at construction with message: "segment_col must have ≥ 2 distinct values; found [n]."
**Handling:** Validated at construction.

### FM-5: `.fit()` performance degradation on large inputs
**Mode:** DataFrame exceeds 500K rows or bootstrap runs at large scale, causing `.fit()` to exceed the PRD soft target.
**Target:** `.fit()` < 60 seconds for 500K rows, 10 columns, 10 segments. Bootstrap < 5 minutes for same. Both are soft targets.
**Handling:** No hard timeout enforcement in v1. Log progress via Python's standard `logging` module at INFO level during bootstrap. Emit a `logging.WARNING` if the profiler detects that input size × segment count × column count exceeds an empirically calibrated threshold.

### FM-6: File write failure in `.to_html()` / `.to_excel()`
**Mode:** Caller passes a read-only path or a non-existent directory.
**Target:** Raise `IOError` with a message naming the path and the OS-level error. No partial file left on disk.
**Handling:** Check path writeability before beginning rendering. Write to a temp file in the same directory; rename on success (atomic write pattern).

---

## Security considerations

SegmentForge has minimal security surface — it is a local computation library with no network calls, no authentication, and no persistence.

**Authentication:** None required.

**Authorization:** None required. Access control is the caller's responsibility.

**Data handling in transit:** Not applicable — no network I/O in v1.

**Data handling at rest:** SegmentForge writes only the HTML and Excel files the caller explicitly requests. No other files, caches, or temp artifacts are left on disk (the atomic-write temp file is deleted on success or failure).

**Data handling in logs:** Log messages must not include row-level data values or customer IDs — only column names, segment labels, and aggregate statistics. Callers are responsible for their logging configuration.

**Secrets management:** None. No API keys, tokens, or credentials of any kind.

**Threat surface:** HTML output must escape all segment labels and column names with standard HTML escaping to prevent XSS if the report is opened in a browser. No formula injection risk in the Excel path (no user-supplied formula strings are written via openpyxl).

**Compliance:** None required. Callers handling PII are responsible for their own data-handling obligations.

---

## Observability

SegmentForge is a library. Observability is limited to what a library can meaningfully provide without imposing a monitoring infrastructure on callers.

**Logging (Python `logging` module, logger name `segmentforge`):**

| Level | What is logged |
|---|---|
| `DEBUG` | Per-component timing (scorecard, effect sizes, similarity matrix, bootstrap iteration count). |
| `INFO` | Bootstrap progress (every 10 iterations). Column groups skipped due to missing config. |
| `WARNING` | Input size × complexity exceeds soft performance threshold. Segment/column NaN rate above 20%. Missing `customer_id` when `time_col` is supplied. |
| `ERROR` | Unrecoverable internal errors before raising `SegmentForgeError`. |

SegmentForge adds a `NullHandler` to the `segmentforge` logger per Python library convention (PEP 282). Callers configure their own log handlers.

**Metrics / Traces:** Not applicable — library context, no service boundary.

---

## Cross-cutting concerns

- **Packaging:** `pyproject.toml` with `hatchling` or `setuptools`. `[project.optional-dependencies]` table exposes: `[stability]` for bootstrap parallelism extras (if needed per Q-003) and `[dev]` for test/lint tooling.
- **Python version:** 3.10+ enforced via `python_requires = ">=3.10"`. `str | None` syntax throughout; no `Optional[str]`.
- **Configuration management:** All thresholds are constructor arguments on `SegmentProfiler` with documented defaults. No config files, env vars, or global state.
- **Testing:** `pytest` with `pytest-cov`. Coverage target: 90% of the `segmentforge` package. Statistical correctness tests use hand-calculated reference values. Test fixtures use synthetic DataFrames with planted segment differences so expected output values are deterministic.
- **Type annotations:** All public interfaces fully annotated. `mypy` strict mode target; `py.typed` marker file included.
- **Deprecation / versioning:** Public API is `__all__`-gated. Internal result types explicitly excluded. Breaking changes require a major version bump.
- **CI:** GitHub Actions: lint (`ruff`), type-check (`mypy`), test (`pytest`), build (`python -m build`), publish to PyPI via Trusted Publisher on tag.
- **HTML report assets:** Per ADR-001: Jinja2 templates + matplotlib charts as base64 PNG. No CDN calls.
- **Feature flagging:** None in v1.
- **Migration strategy:** Not applicable — no persistence layer.

---

## Open architectural questions

**Q-001 — HTML report generation strategy.**
Resolved (see ADR-001-html-report-generation).

**Q-002 — Extension architecture for custom metrics and rules.**
Context: Should v1 expose any extension point allowing callers to add custom scorecard metrics or custom actionability rules? Options: (A) Closed in v1 — no extension points; simplest to ship but a major API version bump is required to add extension points later; (B) Protocol/ABC-based metric plugin interface — callers implement a `CustomMetric` protocol and pass instances to the constructor; (C) Callable/hook registration — callers pass functions to `extra_metrics` and `extra_rules` constructor parameters. Stakes: (A) vs. (B)/(C) determines whether v1 is a finished tool or an extensible framework. If SegmentForge is intended to stay a single-purpose library, (A) is correct. If the intent is a platform analysts can customize, (B) or (C) is needed now. Next step: run `adr.md` with this question as input.

**Q-003 — Parallel computation strategy for bootstrap stability.**
Context: Bootstrap at 100 iterations on a 500K-row DataFrame risks exceeding the PRD's < 5-minute target. Single-threaded scipy resampling runs at roughly 0.5–2 seconds per iteration, putting the range at 50–200 seconds. Options: (A) Single-threaded only — no parallelism, no extra deps; acceptable if the default iteration count is lowered to 50; (B) `joblib` with `n_jobs=-1` — familiar to sklearn users, likely already in the dependency tree; (C) `concurrent.futures.ProcessPoolExecutor` — stdlib only, less ergonomic for progress reporting. Stakes: (B) adds `joblib` as a dependency; (A) may require reducing the default iteration count which affects estimate quality. Next step: run `adr.md` with this question as input.
