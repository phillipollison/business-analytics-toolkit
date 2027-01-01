# Clean0ps — data workflow and sample input

[Architecture](ARCHITECTURE.md) · [Verification](TESTING.md)

## Workflow and quality checks

1. Upload CSV or XLSX through the app; reject empty or unreadable files.
2. Normalize column labels and resolve duplicate labels before further transformations.
3. Apply selected safe cleaning operations, trim whitespace, remove exact duplicate rows and blank rows as appropriate.
4. Audit missing values, duplicate records, required-field issues and formatting; distinguish review items from outputs intended for use.
5. Export cleaned data and transparent issue reports for review.
6. For API automation, use a user-approved GET source and inspect normalized records and errors. The local runner creates CSV/XLSX outputs; this is separate from the interactive file upload workflow.
7. Review DuckDB and SQL modeling artifacts for warehouse/reporting use.

## Logical data dictionary

Illustrative business fields (not a prescribed production schema):

| Field | Meaning | Validation consideration |
|---|---|---|
| customer_id | Stable customer identifier | Required when used as a join or segmentation key |
| order_id | Business transaction ID | Check uniqueness at the appropriate grain |
| order_date | Transaction date | Parse and review invalid formats |
| amount | Numeric transaction amount | Confirm currency and numeric type |
| source_name | Source attribution | Retain per ingested record when supplied by automation |
| fetched_at | Extraction time | Preserve provenance for operational review |

## Reproducible example

Open [synthetic_orders.csv](../examples/synthetic_orders.csv) in the Template Cleaning or Data Quality workflow. It includes an exact duplicate, a missing customer identifier, and an invalid date. Use the review workflow to distinguish valid fixes from unresolved records.

The example contains fictional transactions only. It does not represent company sales, customers, or measured real-world data-quality outcomes.
