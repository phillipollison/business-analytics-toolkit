# Clean0ps — Architecture and design decisions

[Project README](../README.md) · [Testing and reproducibility](TESTING.md) · [Data workflow](DATA_PIPELINE.md)

Clean0ps addresses the problem of inconsistent files arriving from multiple business systems. It separates cleaning, validation, reporting, local API automation and warehouse modeling into reviewable stages.

```mermaid
flowchart TD
    A[CSV / Excel or extracted records] --> B[Streamlit workflow]
    B --> C[Pandas shared cleaning and validation]
    C --> D[Quality issues and manual review]
    C --> E[Cleaned data and report exports]
    F[Configured GET API] --> G[Automation workflow]
    G --> H[Normalize / deduplicate / validate]
    H --> I[Local CSV and Excel outputs]
    E --> J[DuckDB / SQL analytics modeling]
    I --> J
    J --> K[Business reporting]
```

| Component | Repository evidence | Purpose |
|---|---|---|
| Shared cleaning | [clean0ps_core.py](../clean0ps_core.py) | File parsing, normalized columns, duplicate handling, quality checks, export helpers |
| Shared presentation | [clean0ps_ui.py](../clean0ps_ui.py) | Consistent guidance and interactive UI |
| Interactive app | [dashboard](../dashboard) | Multi-page Streamlit workflows |
| Automation | [automation/workflow.py](../automation/workflow.py), [automation/run_daily.py](../automation/run_daily.py) | Config-driven GET extraction, normalization, validation and outputs |
| Analytics modeling | [etl](../etl), [models](../models), [sql](../sql), [warehouse](../warehouse) | Separate artifacts for data loading and SQL/warehouse work |
| Quality checks | [tests](../tests), [health check](../scripts/health_check.py) | Unit assertions and compile validation |

### Tradeoffs

- Shared pandas transformations reduce repetitive logic, but file size and memory use matter; the core provides file-size warnings rather than an unlimited-scale guarantee.
- Safe normalization is distinct from judgment: retain issue reports for records needing manual review rather than inventing missing data.
- Local file outputs simplify the automation V1; enterprise orchestration, role-based access and Google Sheets synchronization are not represented as deployed capabilities.
- The lock-file guard in the current local runner discourages overlapping runs. It is not a distributed, atomic locking service.
- The separate [Next.js portfolio](https://github.com/phillipollison/clean0ps-portfolio) explains the pipeline; it does not replace the Python processing application.

No customer files, credentials, or real business records are supplied here.
