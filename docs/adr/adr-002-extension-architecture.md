# ADR-002: Extension Architecture for Custom Metrics and Rules
**Stage:** ADR-002
**Project:** SegmentForge
**Date:** 2026-05-22
**Upstream artifacts:** tech-spec-segmentforge-draft.md
**Originating question-id:** Q-002

---

## Assumptions and inferred inputs

| Input | Source | Notes |
|---|---|---|
| Decision rationale | user-confirmed | User stated closed design is correct because deep customizers are not the target audience; target is mid-tier teams validating segmentation outputs, not enterprise data science orgs building bespoke pipelines. |
| Reversibility classification | user-confirmed | User confirmed Type 2 after cost-of-reversal walk-through; soft cost of retrofitting acknowledged. |

---

## Status

accepted

---

## Context

SegmentForge targets analysts and data scientists who have enough expertise to run a clustering algorithm or define business segments, but lack a systematic framework for validating whether those segments are operationally useful. The gap it fills is between technical validation (silhouette scores, k-fold stability) and practical validation (are these segments large enough to act on, meaningfully distinct, stable over time, and worth the operational overhead?).

The question was whether v1 should expose extension points — protocol-based plugins or callable hooks — allowing callers to inject custom metrics into the scorecard or custom rules into the actionability checker.

The key architectural force is product positioning, not technical complexity. Extension points are the right investment when users will routinely need capabilities the library doesn't provide out of the box. For SegmentForge's target user — a team with applied data science skills but limited segmentation validation experience — the built-in metrics (value, outcome, behavior, stability) cover the full validation surface they need. Teams with deeper requirements and the ability to write custom metric code are also teams that would build their own validation tooling rather than extend a library. The extension surface would be solving for a user who isn't the target.

Designing extension points also has a non-trivial implementation cost: formal plugin interfaces require abstract base classes, registration mechanisms, input/output contract validation, and documentation of the extension API as a stable surface. That investment is only justified if the extension use case is real and recurring.

---

## Decision

SegmentForge v1 will use a closed design with no extension points. All metrics, scoring logic, and actionability rules are internal implementation details. The public API surface is `SegmentProfiler` (constructor + `.fit()`) and `SegmentReport` (properties and output methods) only.

---

## Consequences

**Reversibility:** Type 2 (reversible). Adding extension points in v2 would be purely additive — new optional constructor parameters (`extra_metrics`, `extra_rules`) with defaults of `None` or empty lists. No v1 caller's code would break. The soft cost of reversal is that extension points designed after the internals are built tend to be less ergonomic than those designed upfront; retrofitting a clean plugin interface onto `StatisticsEngine` and `ActionabilityChecker` will require some internal refactoring even if the public API change is non-breaking.

### Positive

- Implementation scope stays focused. No abstract base classes, registration mechanisms, or plugin contract validation to build or maintain in v1.
- The public API surface is minimal and stable. `SegmentProfiler` and `SegmentReport` are the entire contract; nothing else needs to be documented or versioned.
- The internal component design (`StatisticsEngine`, `ActionabilityChecker`) can be optimized for the built-in use cases without accommodating arbitrary caller-injected behavior.
- Onboarding friction for the target user is lower — there is no plugin system to learn, only a constructor and a report object.

### Negative

- Power users who want a custom metric (e.g., an NPS-based loyalty score, a domain-specific churn proxy) cannot add it without forking the library or post-processing the `SegmentReport` output themselves.
- If the target user definition turns out to be wrong — if there is real demand for custom metrics from teams who would otherwise use SegmentForge — retrofitting extension points will require internal refactoring in addition to the additive API change.

### Neutral

- Teams who need custom metrics can post-process `report.scorecard` (a plain DataFrame) to add columns. This is a reasonable workaround for the closed design's limitation and worth documenting explicitly in the library's user guide.
- The closed design does not prevent contributors from adding new built-in metrics via pull requests. The extension path for open-source contributors is the codebase, not a plugin interface.
- The `ReportRenderer`'s Jinja2 template structure (per ADR-001) should still be designed with named template blocks, so that if extension points are added in v2, the renderer can accommodate injected sections without a full template rewrite. This is a low-cost internal design choice, not a public commitment.

---

## Options considered

### Option A — Closed design, no extension points ✓ (chosen)

- **Description:** All metrics and rules are internal. The public API is `SegmentProfiler` + `SegmentReport` only. No mechanism for callers to inject custom metrics or rules.
- **Why accepted:** Correctly scoped for the target user. Extension points solve for a user profile (deep customizers with bespoke requirements) that is explicitly not the target audience. The implementation savings are real; the limitation is workable via post-processing of the report's DataFrame outputs.

### Option B — Protocol/ABC-based metric plugin interface

- **Description:** Callers implement a `CustomMetric` protocol (or ABC subclass) and pass instances to the `SegmentProfiler` constructor. The engine calls `metric.compute(df, segment_col)` during `.fit()` and incorporates results into the scorecard.
- **Why rejected:** Solves for a user who isn't the target. The protocol/ABC machinery (abstract class definition, input/output contract, validation, documentation) adds implementation and maintenance overhead that is not justified by the target use case. If this need proves real, it can be added in v2.

### Option C — Callable/hook registration

- **Description:** Callers pass plain functions to `extra_metrics` and `extra_rules` constructor parameters. Lower friction than Option B — no subclassing required.
- **Why rejected:** Same user-fit problem as Option B, with the additional downside that callable interfaces are harder to document and validate than protocol-based ones. The lack of a formal contract makes it harder to catch caller errors and harder to evolve the interface later.

---

## Related ADRs

- **Influences:** ADR-001 (HTML report generation) — the `ReportRenderer`'s Jinja2 template should use named blocks so that if extension points are added in v2, injected report sections can be accommodated without a full template rewrite. This is a low-cost internal design note, not a public contract.
