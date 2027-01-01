# Testing and reproducibility

[README](../README.md) · [Data workflow](DATA_PIPELINE.md)

## Run locally

Create a virtual environment and install requirements, then run:

```bash
python -m pytest -q
python scripts/health_check.py
```

The health-check script first compiles designated Python files and runs pytest. Refer to the versioned test files rather than the README alone to determine coverage.

## Verified, limited audit — 2026-12-31

For this documentation update, the following checks were executed against code retrieved from the public main branch in a clean temporary directory:

- **10/10 direct core test function checks passed.** The existing functions in [tests/test_clean0ps_core.py](../tests/test_clean0ps_core.py) were invoked directly using Python, pandas 2.2.3, openpyxl 3.1.5 and XlsxWriter 3.3.5. This covered column normalization, duplicate labels, missing values, blank/duplicate rows, quality summaries and scores, Excel and ZIP output, and logging.
- **8/8 designated Python files compiled.** The exact paths in [tests/test_health_compile.py](../tests/test_health_compile.py) were retrieved and compiled independently with `py_compile`.

This does not claim full pytest, live Streamlit, API integration, cron, or DuckDB end-to-end success. Pytest and DuckDB were not installed in that audit environment. The full suite and live deployment should be run separately before publishing a current CI status.

## Recommended additional evidence

- Add deterministic warehouse and API fixture checks.
- Validate each example report against a defined grain and expected totals.
- Record data volume, environment and runtime when benchmarking performance.
- Test scheduled execution from a fresh checkout; review local path and lock behavior.
- Keep generated exports and sensitive inputs out of published examples.
