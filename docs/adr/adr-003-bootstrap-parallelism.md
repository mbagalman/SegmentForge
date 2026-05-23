# ADR-003: Parallel Computation Strategy for Bootstrap Stability
**Stage:** ADR-003
**Project:** SegmentForge
**Date:** 2026-05-22
**Upstream artifacts:** tech-spec-segmentforge-draft.md
**Originating question-id:** Q-003

---

## Assumptions and inferred inputs

| Input | Source | Notes |
|---|---|---|
| Decision rationale | user-confirmed | User stated a preference for rigor over computation speed; parallelism is justified to preserve iteration count rather than reducing it to meet the time budget. |
| Reversibility classification | inferred | Parallelism strategy is internal to `StabilityEngine`; public API is unaffected by any swap. Confirmed as Type 2 per consistent pattern across ADR-001 and ADR-002. |

---

## Status

accepted

---

## Context

SegmentForge's optional stability analysis includes a bootstrap check (`report.stability.bootstrap(n_iterations=100)`) that resamples the input DataFrame and measures how consistently segment profiles are recovered across samples. This produces a per-segment stability score (0–1) and flags segments below a configurable threshold as unstable.

Bootstrap resampling is CPU-bound. Single-threaded scipy resampling on a 500K-row DataFrame runs at roughly 0.5–2 seconds per iteration depending on column count, putting 100 iterations at 50–200 seconds — the upper end of which approaches or exceeds the PRD's soft target of < 5 minutes. The options to stay within the budget were: reduce the default iteration count (sacrificing rigor) or parallelize (preserving rigor at the cost of a dependency or implementation complexity).

The product decision is that rigor takes priority over computation speed. Bootstrap stability scores derived from fewer iterations are less reliable, and an unreliable stability score is worse than a slow one — it gives analysts false confidence in a segment's stability. Parallelism is therefore the right path.

Three parallelism approaches were on the table. The forces in tension are: dependency footprint vs. ergonomics, and implementation simplicity vs. familiar patterns for the target audience.

---

## Decision

We will use `joblib` with `Parallel(n_jobs=-1)` and `delayed()` to parallelize bootstrap iterations across all available CPU cores. The default iteration count remains 100. Progress is reported via INFO-level logging every 10 iterations, with optional `tqdm` integration if `tqdm` is installed.

---

## Consequences

**Reversibility:** Type 2 (reversible). The parallelism strategy is entirely internal to `StabilityEngine`. The public API (`report.stability.bootstrap(n_iterations=100)`) is unaffected by any future swap to `concurrent.futures` or another approach. Reversing requires rewriting `StabilityEngine` internals only.

### Positive

- 100 iterations remains the default, preserving the quality of stability score estimates. Analysts get reliable scores without needing to manually tune iteration count upward.
- On a 4-core laptop, `n_jobs=-1` reduces wall-clock bootstrap time by roughly 3–4×, bringing the 50–200 second single-threaded range down to approximately 15–65 seconds — comfortably within the 5-minute soft target even at the high end.
- `joblib` is already present in the vast majority of data science environments via sklearn. Adding it as an explicit dependency imposes no practical installation burden on the target user.
- The `Parallel` / `delayed` pattern is familiar to the target audience (sklearn users); contributors reading the `StabilityEngine` internals will recognize it immediately.
- `joblib` handles cross-platform process spawning, serialization edge cases, and fallback to sequential execution when parallelism is unavailable — removing a class of platform-specific bugs from SegmentForge's scope.

### Negative

- `joblib` becomes an explicit runtime dependency. It is small and stable, but it is a new entry in `pyproject.toml` that did not exist before.
- `joblib`'s `Parallel` with `n_jobs=-1` can cause unexpected resource contention if the caller is already running SegmentForge inside a parallelized outer loop (e.g., a hyperparameter search). This is an edge case for the target user but worth documenting.
- Multiprocessing introduces serialization requirements: functions and data passed to worker processes must be picklable. The `StabilityEngine` must pass only serializable objects (numpy arrays, DataFrames) to worker processes — no lambda functions, no open file handles.

### Neutral

- `n_jobs=-1` uses all available cores by default. Callers can override this by passing `n_jobs` as an optional argument to `.bootstrap()` — worth exposing in v1 since notebook environments sometimes benefit from leaving a core free.
- The `tqdm` progress integration is conditional on `tqdm` being installed. If absent, fall back to INFO-level logging. No hard `tqdm` dependency; it goes in `[dev]` optional extras only.
- Single-threaded fallback: if `joblib` fails to spawn worker processes (e.g., in restricted environments), `StabilityEngine` should catch the error and re-run sequentially with a logged warning rather than raising an unhandled exception.

---

## Options considered

### Option A — Single-threaded only

- **Description:** No parallelism. Bootstrap iterations run sequentially in a single Python thread. Simplest implementation; no new dependencies.
- **Why rejected:** Meeting the < 5-minute soft target single-threaded requires reducing the default iteration count to roughly 30–50, which meaningfully degrades the reliability of stability score estimates. The product decision is that rigor takes priority; trading iteration count for implementation simplicity is the wrong trade.

### Option B — `joblib` with `Parallel` / `delayed` ✓ (chosen)

- **Description:** Bootstrap iterations are dispatched as parallel jobs using `joblib.Parallel(n_jobs=-1)` and `joblib.delayed()`. Uses all available CPU cores by default.
- **Why accepted:** Preserves the 100-iteration default, brings wall-clock time within the soft target on standard analyst hardware, and uses a pattern immediately familiar to the target audience. The dependency cost is minimal given `joblib`'s ubiquity in data science environments.

### Option C — `concurrent.futures.ProcessPoolExecutor`

- **Description:** Bootstrap iterations dispatched via Python's stdlib `ProcessPoolExecutor`. No new dependency.
- **Why rejected:** Functionally equivalent to Option B for this use case, but more verbose to implement, less ergonomic for progress reporting, and less familiar to the target audience than `joblib`. The dependency savings are real but marginal — `joblib` is already present in virtually every environment the target user works in. The ergonomics and familiarity advantage of `joblib` outweighs the marginal dep savings.

---

## Related ADRs

- **Depends on:** No prior ADRs. `StabilityEngine` is an isolated component; its parallelism strategy has no coupling to ADR-001 (HTML renderer) or ADR-002 (extension architecture).
