# Implementation Plan: SegmentForge
**Stage:** Implementation Plan
**Project:** SegmentForge
**Date:** 2026-05-22
**Upstream artifacts:** tech-spec-segmentforge-final.md, adr-001-html-report-generation.md, adr-002-extension-architecture.md, adr-003-bootstrap-parallelism.md

---

## Assumptions and inferred inputs

| Input | Source | Notes |
|---|---|---|
| Tech Spec | supplied (`tech-spec-segmentforge-final.md`) | — |
| Resolved ADRs | supplied (ADR-001, ADR-002, ADR-003) | — |
| Team capacity | user-confirmed | Solo developer, no hard deadline. |
| Definition of done | user-confirmed | Working package installable from source or TestPyPI; all PRD features implemented; full PyPI publication out of scope for v1. |
| Rollout shape | inferred | Library publication to TestPyPI. No canaries or feature flags applicable (library, not service). |

---

## Plan overview

- **Scope:** Greenfield implementation of the SegmentForge Python package — all six components from the Tech Spec Final (SegmentProfiler, StatisticsEngine, ActionabilityChecker, StabilityEngine, SegmentReport, ReportRenderer), the full public API, the HTML and Excel output, and the joblib-parallelized bootstrap stability analysis.
- **Target completion shape:** Five sequential phases (with one optional parallel window in Phase 5). Ends with a package installable from source and published to TestPyPI. Full PyPI publication is a follow-on step outside this plan's scope.
- **Exclusions:** PyPI production publication. CRM field mapping (deferred to v2 per PRD). Extension points (closed design, ADR-002). Any features beyond the PRD v1 scope.

---

## Work breakdown

### Phase 1 — Scaffold and data contracts

- **Goal:** Stand up the package skeleton and define all internal typed dataclasses so every downstream phase builds against stable shapes.
- **Deliverable:** Installable (editable) package with `pyproject.toml`, `src/segmentforge/` layout, GitHub Actions CI skeleton (lint + type-check + test), `py.typed` marker, and all internal dataclasses defined: `ProfilerConfig`, `ScorecardResult`, `DistinctivenessResult`, `SimilarityMatrix`, `Warning`, `ActionabilityVerdict`, `StabilityReport` (shell). No computation logic.
- **Approval-gate criteria:**
  - `pip install -e .` succeeds in a fresh virtual environment with no errors.
  - `mypy --strict src/segmentforge/` reports zero errors.
  - `ruff check src/ tests/` reports zero warnings.
  - All dataclass instantiation smoke tests pass (`pytest tests/test_models.py`).
  - GitHub Actions CI runs and passes on the phase branch.
- **Estimated effort:** 2–4 engineering-days, P50 = 3. Risk that doubles it: `pyproject.toml`, `src/` layout, and CI wiring take longer than expected on first attempt. Risk that halves it: using a prior project or cookiecutter as scaffold.
- **Dependencies:** None. Entry point for the chain.

---

### Phase 2 — Statistics Engine

- **Goal:** Implement and fully test the core statistical computation so all downstream components have a verified foundation to build on.
- **Deliverable:** `StatisticsEngine` module implementing per-segment scorecard aggregations (size, `value_cols`, `outcome_cols`, `behavior_cols` means/medians, outcome delta-vs-mean), Cohen's d effect sizes for continuous variables, over-index ratios for categorical/binary variables, and the pairwise segment similarity matrix. All outputs are typed result dataclasses defined in Phase 1.
- **Approval-gate criteria:**
  - All `StatisticsEngine` unit tests pass against hand-calculated reference values: Cohen's d values match within floating-point tolerance; over-index ratios are > 1 when a segment over-represents a category; similarity matrix diagonal is 0.0; `is_candidate_merge` flags fire correctly at the default threshold.
  - Edge cases covered and passing: NaN-only segment in a column returns `NaN` (not an exception); zero-variance column returns `NaN` effect size; binary outcome column and multi-category column both produce valid over-index ratios.
  - `mypy --strict` and `ruff` report zero warnings on the Statistics Engine module.
  - Coverage ≥ 90% on `statistics_engine.py`.
- **Estimated effort:** 5–10 engineering-days, P50 = 7. Risk that doubles it: categorical effect-size edge cases (sparse segments, multi-category columns with low counts) require more iteration than expected. Risk that halves it: only continuous columns in initial test fixtures; categorical paths deferred to later in the phase.
- **Dependencies:** Phase 1 complete (data contracts must exist).

---

### Phase 3 — Profiler core and Actionability

- **Goal:** Wire the orchestration layer and verdict engine so a full end-to-end `.fit()` call works and returns a correctly populated report object.
- **Deliverable:** `SegmentProfiler` (constructor validation + `.fit()` orchestration), `ActionabilityChecker` (four-rule verdict chain + warning collection), and `SegmentReport` as the results container (all five properties populated; `.to_html()`, `.to_excel()`, `.summary()` stubbed to raise `NotImplementedError`). `SegmentForgeConfigError` and `SegmentForgeError` exception classes defined.
- **Approval-gate criteria:**
  - End-to-end `SegmentProfiler(...).fit()` on a synthetic 10K-row / 3-segment DataFrame completes without error and returns a `SegmentReport` with non-null `.scorecard`, `.distinctiveness`, `.similarity_matrix`, `.actionability`, and `.warnings`.
  - All four verdict rule-chain paths (not actionable / marginal-size / marginal-no-separation / actionable) produce correct verdicts on known synthetic inputs.
  - `SegmentForgeConfigError` is raised (not a generic `ValueError` or `KeyError`) for each invalid constructor input: missing `segment_col`, unknown column name in a column group, fewer than 2 distinct segment values, all column groups `None`.
  - Missing optional column group emits a `Warning` with `warning_type=missing_column_group` and does not raise.
  - `mypy --strict` and `ruff` clean across all Phase 3 modules.
  - Coverage ≥ 90% on Phase 3 modules.
- **Estimated effort:** 4–8 engineering-days, P50 = 5. Risk that doubles it: orchestration edge cases with partial column groups and NaN-heavy segments surface unexpected interactions with the Statistics Engine. Risk that halves it: Phase 2's clean data contracts make wiring straightforward.
- **Dependencies:** Phase 2 complete.

---

### Phase 4 — Report Renderer

- **Goal:** Implement all three output surfaces so the library produces complete, stakeholder-readable artifacts.
- **Deliverable:** `ReportRenderer` implementing `.to_html()` (Jinja2 templates with named blocks, matplotlib bar charts and similarity heatmap embedded as base64 PNG, Jinja2 auto-escaping enabled), `.to_excel()` (openpyxl workbook with Summary, Scorecard, Distinctiveness, and Actionability sheets), and `.summary()` (plain-English stdout verdict). Atomic file write pattern (temp file + rename) implemented for both output methods.
- **Approval-gate criteria:**
  - `report.to_html("test_output.html")` on the Phase 3 synthetic fixture: file renders in Chrome and Firefox with all required sections present (executive summary, scorecard, distinctiveness highlights, similarity heatmap, actionability verdicts, warnings list); file size < 5 MB.
  - `report.to_excel("test_output.xlsx")` on the same fixture: workbook opens with Summary, Scorecard, Distinctiveness, and Actionability sheets; all column headers are human-readable (not internal variable names).
  - `report.summary()` prints a non-empty plain-English paragraph to stdout containing no statistical jargon (verified by asserting the absence of terms like "SMD", "Cohen's d", "p-value").
  - All segment labels and column names written into HTML are HTML-escaped: test asserts no unescaped `<`, `>`, or `&` characters in user-data positions in the rendered output.
  - A `.to_html()` or `.to_excel()` call to a non-existent directory raises `IOError` with a descriptive message; no partial file is left on disk.
  - `mypy --strict` and `ruff` clean on the renderer module.
  - Coverage ≥ 90% on `report_renderer.py`.
- **Estimated effort:** 6–12 engineering-days, P50 = 9. This is the highest-variance phase. matplotlib styling and Jinja2 template polish to reach "executive-ready" output consistently runs long. Risk that doubles it: iteration on chart aesthetics and template layout. Risk that halves it: treating v1 output as functional-but-plain and deferring polish to v1.1.
- **Dependencies:** Phase 3 complete.

---

### Phase 5 — Stability Engine and package prep

- **Goal:** Complete the optional stability analysis path and bring the package to a publishable, well-tested state.
- **Deliverable:** `StabilityEngine` implementing `profile_drift()`, `migration_matrix()`, and `bootstrap()` with `joblib.Parallel(n_jobs=-1)` parallelism and sequential fallback. Full integration test suite. Docstrings on all public interfaces. `README.md` with a minimal working example. Clean `python -m build` output. Successful TestPyPI upload (or dry-run if credentials not yet configured).

  *Optional parallel window:* `StabilityEngine` computation logic can be developed alongside Phase 4 after Phase 1 data contracts are in place. Integration into `SegmentReport` happens at the end of Phase 5.

- **Approval-gate criteria:**
  - `report.stability.profile_drift()` returns a correctly shaped per-segment / per-period DataFrame on a synthetic 3-period fixture; the "drifting" flag fires correctly at the default threshold.
  - `report.stability.migration_matrix()` returns a correctly shaped transition matrix on a synthetic fixture with `customer_id` supplied; raises `SegmentForgeConfigError` (not `AttributeError` or `KeyError`) when `customer_id` is absent.
  - `report.stability.bootstrap(n_iterations=20)` completes on the synthetic fixture and returns a DataFrame with per-segment stability scores in [0, 1].
  - Sequential fallback activates and emits a `logging.WARNING` when joblib cannot spawn workers (tested via mock that raises a joblib error).
  - `report.stability` raises `SegmentForgeConfigError` with a descriptive message when `time_col` was not supplied at construction.
  - Full test suite (`pytest`) passes with overall coverage ≥ 90%.
  - `pip install .` from source in a fresh virtual environment succeeds; `import segmentforge; segmentforge.__version__` returns the expected version string.
  - `python -m build` completes cleanly with no warnings.
  - TestPyPI upload succeeds (or `twine check dist/*` passes if upload is deferred).
  - `mypy --strict` and `ruff` report zero warnings across the entire codebase.
- **Estimated effort:** 7–14 engineering-days, P50 = 10. Risk that doubles it: joblib cross-platform issues (macOS spawn vs. fork pickling surprises) or stability metric edge cases surface during integration. Risk that halves it: stability engine logic is straightforward if test fixtures are kept simple and the parallel path is tackled last.
- **Dependencies:** Phase 1 complete (for data contracts); Phase 3 complete (for `SegmentReport` integration). Phase 4 can run concurrently if desired.

---

**Cumulative estimate:** 24–48 engineering-days, P50 = 34. At full-time pace: approximately 7 weeks. At part-time pace: scales proportionally.

---

## Agent execution boundaries

This table defines what an autonomous coding agent is and is not allowed to do on this project. `agents-md-generator.md` consumes it verbatim to set permission boundaries in the generated `AGENTS.md` / `CLAUDE.md` file. Entries name specific verbs against specific surfaces.

| Action class | Specifics for this project | Rationale |
|---|---|---|
| `allowed without approval` | Run the test suite: `pytest tests/` against local fixtures | Tests run against synthetic local data only; no external calls, no state mutations outside the test sandbox. |
| `allowed without approval` | Run the linter and formatter: `ruff check src/ tests/` and `ruff format src/ tests/` | Read-only analysis plus formatting; no semantic changes. |
| `allowed without approval` | Run the type checker: `mypy --strict src/` | Read-only analysis; no file mutations. |
| `allowed without approval` | Edit implementation files under `src/segmentforge/` | Core development surface; all changes are visible in diff and gated by CI. |
| `allowed without approval` | Edit test files and fixtures under `tests/` | Test changes are reviewed via diff; coverage gate catches regressions. |
| `allowed without approval` | Edit `README.md` and inline docstrings within existing modules | Documentation only; no behavioral change. |
| `allowed without approval` | Create new `.py` files under `src/segmentforge/` and `tests/` | Additive changes; no existing behavior modified. |
| `allowed without approval` | Update `pyproject.toml` for patch or minor dependency version pins (not major bumps) | Low-risk maintenance; major-version upgrades are a separate approval gate. |
| `requires approval` | Upgrade any dependency to a new major version (pandas, matplotlib, joblib, scipy, openpyxl, Jinja2, or any other) | Major version upgrades carry breaking-change risk and require explicit human review before adoption. |
| `requires approval` | Add a new runtime dependency to `[project.dependencies]` in `pyproject.toml` | New deps change the install footprint and must be justified against the library's lean-dependency posture. |
| `requires approval` | Modify `.github/workflows/` CI configuration files | CI changes affect the gating mechanism itself; incorrect CI can mask failures. |
| `requires approval` | Modify `pyproject.toml` `[project]` metadata: name, version, classifiers, license, `python_requires` | Package identity and distribution metadata; mistakes here affect PyPI publication and downstream consumers. |
| `requires approval` | Add, remove, or rename any name in `__all__` in `src/segmentforge/__init__.py` | Changes the public API surface; constitutes a potential breaking change for callers. |
| `requires approval` | Publish to TestPyPI | External publication is irreversible within a version number; requires human confirmation. |
| `prohibited` | Force-push to `main` or any protected branch | Destroys history; cannot be undone cleanly in a shared or published repo. |
| `prohibited` | Publish to PyPI (production) | Production publication is outside v1 scope and must be a deliberate human action. |
| `prohibited` | Modify `AGENTS.md` or `CLAUDE.md` itself | The agent must not rewrite its own permission boundaries. |
| `prohibited` | Delete test files or lower the coverage threshold below 90% in `pyproject.toml` or CI config | Reduces quality gates; must be a deliberate human decision with documented justification. |
| `prohibited` | Log, print, or write any DataFrame row-level values to any output (logs, HTML, Excel, stdout) | The library must never emit caller data — only column names, segment labels, and aggregate statistics. Data privacy responsibility belongs to the caller. |
| `prohibited` | Commit secrets, credentials, API tokens, or environment variable values to any file | Standard security hygiene; applies to all projects. |

---

## Risk register

| Risk | Phase(s) affected | Likelihood | Impact | Mitigation | Owner |
|---|---|---|---|---|---|
| Statistical correctness bugs (Cohen's d or over-index ratio edge cases) go undetected without a second reviewer | Phase 2, Phase 3 | Medium | High | Hand-calculated reference values in unit tests are mandatory gate criteria for Phase 2; tests must cover NaN, zero-variance, and sparse-category edge cases explicitly. No Phase 2 gate passes without reference-value tests. | Solo developer |
| matplotlib styling and template polish in Phase 4 significantly exceeds estimate | Phase 4 | High | Medium | Phase 4 estimate band is deliberately wide (6–12 days). Treat v1 output as functional-but-plain if schedule pressure materializes; aesthetic polish is a v1.1 candidate. | Solo developer |
| joblib cross-platform pickling failure on macOS (spawn vs. fork context) | Phase 5 | Medium | Medium | Phase 5 gate requires a sequential fallback path that is explicitly tested via mock. The fallback means the library degrades gracefully rather than failing. | Solo developer |
| Bootstrap 5-minute soft target not met on analyst hardware with high column counts | Phase 5 | Low | Low | Soft target only; Phase 5 gate does not enforce it. Emit a `logging.WARNING` at runtime when input complexity exceeds the calibrated threshold. Document the limitation. | Solo developer |
| Scope creep: v2 features (CRM mapping, extension points) pulled into v1 during implementation | All phases | Medium | Medium | ADR-002 (closed design) and PRD out-of-scope list are the authoritative blockers. Any v2 feature request goes into the PRD's OPQ-5 backlog, not into the v1 branch. | Solo developer |
| NaN propagation in downstream components (actionability verdict, report rendering) when segments have sparse data | Phase 3, Phase 4 | Medium | Low | Phase 3 gate explicitly tests that missing-column-group and NaN-heavy-segment inputs produce warnings rather than exceptions. Renderer tests include NaN-containing fixtures. | Solo developer |

---

## Test strategy

- **Unit tests:** `pytest`, located in `tests/`. Each component (`StatisticsEngine`, `ActionabilityChecker`, `StabilityEngine`, `ReportRenderer`) has its own test file. Statistical correctness tests use hand-calculated reference values in `tests/fixtures/reference_values.py`. Coverage target: ≥ 90% overall, enforced in CI via `pytest --cov=segmentforge --cov-fail-under=90`.
- **Integration tests:** `pytest`, tagged `@pytest.mark.integration`. Run end-to-end `SegmentProfiler(...).fit()` with full column sets on synthetic DataFrames of varying sizes (100 rows, 10K rows, 100K rows). Live in `tests/test_integration.py`. Run in CI on every push.
- **End-to-end output tests:** Validate that `to_html()` and `to_excel()` produce files meeting the PRD's acceptance criteria (file size < 5 MB, required sections present, HTML-escaped output). Run as part of the integration suite.
- **Performance tests:** Informal only in v1. Phase 5 includes a manual timing run of `bootstrap(n_iterations=100)` on a 100K-row fixture to verify the soft target. No automated performance gate in CI for v1.
- **Security tests:** `ruff` with security rules enabled (`S` rule set) runs in CI. `pip-audit` or `safety check` runs on dependency install in CI to flag known CVEs in the dependency graph.
- **Tooling and CI:** GitHub Actions. On every push: `ruff check`, `mypy --strict`, `pytest --cov`. On pull request to `main`: full suite including integration tests. Failures in any check block phase advancement.

---

## Rollout plan

SegmentForge is a library, not a service. "Rollout" means package publication, not deployment.

- **Feature flags / canaries:** Not applicable. No runtime toggles. The package version number is the release boundary.
- **Observability checkpoints:** The test suite is the regression check. Before each phase gate sign-off, run `pytest` in a fresh virtual environment to confirm no environmental dependency on local state.
- **Cutover / gradual ramp:** TestPyPI publication at the end of Phase 5. Full PyPI publication is a deliberate follow-on step outside this plan's scope.
- **Rollback procedure:** If a TestPyPI release is found to be broken after upload, yank the release via `twine` (`twine upload --repository testpypi --skip-existing` followed by a yank request on the TestPyPI interface). The previous installable-from-source state is always available via git tag. Success criterion for rollback: the prior tagged commit installs cleanly in a fresh virtual environment within 5 minutes of the rollback decision.
- **Communication:** Solo project; no stakeholder communication protocol required for v1. If the project becomes public (PyPI publication), add a `CHANGELOG.md` entry and tag the release before publication.

---

## Definition of done

Each criterion is a yes/no check.

- All five phase approval-gate criteria have been evaluated and passed.
- `pytest` reports ≥ 90% coverage across `src/segmentforge/` on the final commit.
- `mypy --strict src/segmentforge/` reports zero errors on the final commit.
- `ruff check src/ tests/` reports zero warnings on the final commit.
- Every functional requirement in `prd-segmentforge.md` (FR-1.1 through FR-6.4) has a corresponding passing test that would fail if the requirement were removed.
- `pip install .` from the project root succeeds in a fresh Python 3.10+ virtual environment with no errors or warnings.
- `python -m build` completes cleanly and produces a `.whl` and `.tar.gz` in `dist/`.
- `README.md` contains a minimal working example that runs without error on the installed package.
- All public API surfaces in `__all__` have docstrings covering parameters, return types, and raised exceptions.
- No open execution questions remain unresolved (or each open question is explicitly acknowledged as a v2 backlog item in the PRD).

---

## Open execution questions

- **OEQ-1:** TestPyPI credentials and Trusted Publisher configuration for the GitHub Actions publish workflow need to be set up before Phase 5's publication gate can be evaluated. This is an account/infrastructure step, not a code step — complete it before Phase 5 begins to avoid blocking the gate.
- **OEQ-2:** The `logging.WARNING` threshold for "input complexity exceeds soft performance target" (FM-5) requires empirical calibration during Phase 5. The threshold formula (input size × segment count × column count) needs a reference run on representative hardware to set a meaningful value. Record the calibrated threshold in a comment in the `SegmentProfiler` source.
- **OEQ-3:** The `summary()` plain-English output format (FR-6.1) is specified behaviorally but not visually. Before Phase 4 begins, sketch a representative output paragraph (2–4 lines) so the "no statistical jargon" gate criterion has a concrete reference to test against. This can be done as a documentation fixture in `tests/fixtures/`.
