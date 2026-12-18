--This is Databricks project

# Databricks Medallion Lakehouse Project (Traffic & Roads)

An end-to-end PySpark / Delta Lake project on Databricks following the **Medallion Architecture** (Landing → Bronze → Silver → Gold), using modular notebooks for setup, shared helper functions, domain-specific transformations, and experimentation.

## Repository Structure

| File | Purpose |
| --- | --- |
| `01.Project_setup.ipynb` | Catalog, schema, volume/path, and environment initialization |
| `02.load to bronze.ipynb` | Incremental ingestion from landing zone into raw Bronze Delta tables |
| `03.Silver_from_bronze_tranformation.ipynb` | Base Silver cleansing, typing, and standardization |
| `04.common_functions_transformation.ipynb` | Reusable PySpark/SQL helper functions across layers |
| `05.Silver - Roads Transformation.ipynb` | Roads-specific Silver enrichment, filtering, and business rules |
| `06.Gold-Final Tranformations and loading.ipynb` | Aggregated Gold tables / analytics-ready outputs |
| `07.Playground.ipynb` | Ad-hoc exploration and query testing |

## Architecture & Data Flow

1. **Landing → Bronze (`02.load to bronze.ipynb`)**: Captures incoming raw data with minimal mutation and auditability.
2. **Bronze → Silver (`03.Silver_from_bronze_tranformation.ipynb`, `04.common_functions_transformation.ipynb`, `05.Silver - Roads Transformation.ipynb`)**: Applies reusable transformation helpers, casts schemas, handles nulls/duplicates, and models roads entities.
3. **Silver → Gold (`06.Gold-Final Tranformations and loading.ipynb`)**: Produces curated, aggregated tables for BI, reporting, or downstream AI/ML use cases.

## How to Run (Databricks Workflows)

1. Run `01.Project_setup.ipynb` to verify catalogs, schemas, and storage paths.
2. Chain tasks in order: **Bronze → Base Silver → Roads Silver → Gold** (referencing `04.common_functions_transformation.ipynb` via `%run` or modular imports).
3. Configure a schedule or file-arrival trigger and validate row counts, null keys, and freshness after each run.

## Next Improvements

- Add Delta maintenance (`OPTIMIZE` / `Z-ORDER` / `VACUUM` policy notes) and sample input/output schemas.
- Remove temporary scratch notebooks or move them to a `playground/` folder.
- Document exact source format (CSV/JSON/Parquet), partitioning, and incremental strategy (Auto Loader / `MERGE`).
