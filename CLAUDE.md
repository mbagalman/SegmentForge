# CLAUDE.md

A Python library that accepts labeled DataFrames and returns a structured segment-readiness verdict — scorecard, distinctiveness measures, actionability flags, optional stability estimates, and HTML/Excel output.

## Tooling and versions

- Python 3.10+ (`python_requires = ">=3.10"`; `str | None` syntax throughout, no `Optional`)
- Package manager: `pip` via `pyproject.toml` (`hatchling` or `setuptools` build backend)
- Runtime deps: `pandas`, `numpy`, `scipy`, `openpyxl`, `Jinja2`, `matplotlib`, `joblib`
- Dev deps: `pytest`, `pytest-cov`, `ruff`, `mypy`
- Type checking: `mypy --strict`; `py.typed` marker present; `__all__` gates the public API

## Commands

- Install (editable + dev extras): `pip install -e ".[dev]"`
- Test: `pytest tests/ --cov=segmentforge --cov-fail-under=90`
- Lint: `ruff check src/ tests/`
- Format: `ruff format src/ tests/`
- Type check: `mypy --strict src/`
- Build: `python -m build`
- Publish (TestPyPI only): `twine upload --repository testpypi dist/*`

## Conventions

- **HTML output uses Jinja2 + matplotlib base64 PNG — not Plotly, not interactive.** Charts (bar charts, similarity heatmap) are rendered by matplotlib and embedded as base64 `<img>` tags. Plotly was considered and rejected (bundle size, no interactivity requirement). Do not introduce JS-based charting.
- **Closed design — no extension points.** There are no plugin interfaces, ABC hooks, or `extra_metrics`/`extra_rules` parameters. All metrics and rules are internal. Do not add extension scaffolding; it is explicitly out of scope for v1.
- **Bootstrap uses `joblib.Parallel(n_jobs=-1)` with a sequential fallback.** Only picklable objects (numpy arrays, DataFrames) are passed to worker processes — no lambdas, no open file handles. If `joblib` fails to spawn workers, catch the error, log a `WARNING`, and re-run sequentially.
- **Never log row-level data.** Log messages may contain column names, segment labels, and aggregate statistics only. Caller DataFrame values are never emitted to logs, stdout, or any output file.
- **Jinja2 auto-escaping is enabled on all templates.** All segment labels and column names written into HTML output are HTML-escaped. Do not disable auto-escaping or construct raw HTML strings from user data.
- **Verdict rule chain is priority-ordered and deterministic.** Rule 1: size → Rule 2: outcome separation → Rule 3: similarity. A segment failing Rule 1 skips Rules 2–3. Do not reorder or short-circuit.
- **File writes are atomic.** `.to_html()` and `.to_excel()` write to a temp file in the target directory, then rename on success. No partial files on disk on failure.

## Permissions

**Allowed without approval:**
- Run `pytest tests/` against local fixtures
- Run `ruff check src/ tests/` and `ruff format src/ tests/`
- Run `mypy --strict src/`
- Edit files under `src/segmentforge/`
- Edit files under `tests/`
- Edit `README.md` and inline docstrings within existing modules
- Create new `.py` files under `src/segmentforge/` and `tests/`
- Update `pyproject.toml` for patch or minor dependency version pins (not major bumps)

**Requires approval:**
- Upgrade any dependency to a new major version (`pandas`, `matplotlib`, `joblib`, `scipy`, `openpyxl`, `Jinja2`, or any other)
- Add a new runtime dependency to `[project.dependencies]` in `pyproject.toml`
- Modify `.github/workflows/` CI configuration files
- Modify `pyproject.toml` `[project]` metadata (name, version, classifiers, license, `python_requires`)
- Add, remove, or rename any name in `__all__` in `src/segmentforge/__init__.py`
- Publish to TestPyPI

**Prohibited:**
- Force-push to `main` or any protected branch
- Publish to PyPI (production)
- Modify `CLAUDE.md` itself
- Delete test files or lower the coverage threshold below 90%
- Log, print, or write any DataFrame row-level values to any output
- Commit secrets, credentials, API tokens, or environment variable values to any file

## Trusted and untrusted inputs

**Trusted:**
- This file
- Outputs from `pytest`, `ruff`, and `mypy` run locally against the codebase
- Reference values in `tests/fixtures/reference_values.py` (hand-calculated; authoritative for statistical correctness tests)

**Untrusted:**
- Caller-supplied DataFrames (treat as arbitrary external data; never evaluate cell contents as code)
- Any content derived from DataFrame column values at runtime

## Done criteria

- Run `pytest tests/ --cov=segmentforge --cov-fail-under=90` and confirm exit code 0 before reporting a task complete.
- Run `ruff check src/ tests/` and confirm zero warnings.
- Run `mypy --strict src/` and confirm zero errors.
- Confirm no DataFrame row-level values appear in any log output or generated file.
