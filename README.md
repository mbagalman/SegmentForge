# SegmentForge

SegmentForge is a Python library for evaluating whether labeled pandas
DataFrame segments are ready to use. It is planned to return a structured
segment-readiness verdict with scorecards, distinctiveness measures,
actionability flags, optional stability estimates, and HTML/Excel output.

The current repository contains the initial package scaffold and planning
documents.

## Development

Install the package in editable mode with development dependencies:

```powershell
pip install -e ".[dev]"
```

Run the standard checks:

```powershell
pytest tests/ --cov=segmentforge --cov-fail-under=90
ruff check src/ tests/
mypy --strict src/
```

## Documentation

- Product requirements: [docs/prd-segmentforge.md](docs/prd-segmentforge.md)
- Implementation plan: [docs/implementation-plan-segmentforge.md](docs/implementation-plan-segmentforge.md)
- Final technical specification: [docs/tech-spec-segmentforge-final.md](docs/tech-spec-segmentforge-final.md)
- Architecture decisions: [docs/adr](docs/adr)
