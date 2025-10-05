## Incremental Data Loading (notebook_1.ipynb)

This repository contains a Jupyter Notebook (`notebook_1.ipynb`) that demonstrates an incremental data loading workflow and a simple data warehouse (DWH) design using SQL. The notebook walks through creating sample source databases and tables, staging data, transformations, building dimension and fact tables, and an example of SCD Type 1 (overwrite) using MERGE.

### Contents

- Sample source databases and tables: `sales`, `sales_new`, and `sales_scd` with an `Orders` table populated with example rows.
- Staging layer: `salesDWH.stg_sales` and `orderDWH.stg_sales` created from source tables.
- Transformation layer: simple views (`trans_sales`) that filter and clean staged rows.
- Core layer: `salesDWH.core_sales` populated from transformed data.
- Star schema design (orderDWH): dimension tables `DimCustomers`, `DimProducts`, `DimRegion`, `DimDate` and `FactSales` with SQL to populate them.
- Slowly Changing Dimension (SCD) Type 1 demonstration: using `MERGE` to update/insert into `DimProducts`.

### Purpose

The notebook is intended as an educational/demo artifact for:

- Showing how to stage new records for incremental loading.
- Demonstrating basic transformation and data quality filtering.
- Building dimensional tables and a fact table for analytics.
- Illustrating a basic SCD Type 1 merge pattern.

### Prerequisites

- A SQL engine that supports the features used in the notebook: `CREATE DATABASE`, `CREATE OR REPLACE TABLE`, window functions (`row_number()`), and `MERGE`. Common choices:
  - Snowflake (recommended as-is)
  - Databricks / Apache Spark SQL (some syntax tweaks may be required)
  - Other RDBMS (Postgres, SQL Server, etc.) may require minor syntax adjustments (e.g., `CREATE OR REPLACE TABLE` and `STRING` type differences).
- Python and Jupyter if you want to open and run the notebook locally.

### How to run

1. Open the notebook in Jupyter Lab or Jupyter Notebook:

```powershell
# (Windows PowerShell)
python -m pip install --user notebook jupyterlab
jupyter lab c:\Users\HP\Downloads\notebook_1.ipynb
```

2. Inspect and run cells in order. The notebook runs SQL statements; to execute them you need a kernel or environment that can run SQL cells (for example, a Python kernel with a DB connection and `%sql` magic or a dedicated SQL kernel). Another option is to copy the SQL into your SQL console (Snowflake UI, Databricks notebook, or your RDBMS client) and run them there.

3. If you run on a different engine, review and adapt the following items:

- Data types: `STRING` vs `VARCHAR`, `DECIMAL` precision, and `DATE` literals.
- `CREATE OR REPLACE TABLE` vs `CREATE TABLE IF NOT EXISTS` semantics.
- `MERGE` syntax differences across databases—some require explicit column lists in `INSERT`/`UPDATE` clauses.

### Notable Notebook Sections (quick map)

- Setup: create databases `sales`, `sales_new`, `salesDWH`, `orderDWH`, `sales_scd`.
- Source tables: `sales.Orders`, `sales_new.Orders`, and `sales_scd.Orders` with sample insert statements.
- Staging: `salesDWH.stg_sales` and `orderDWH.stg_sales` (examples include a date filter for incremental load).
- Transformation: views `trans_sales` filtering null quantities.
- Core: `salesDWH.core_sales` populated from `trans_sales`.
- Dimensions: `DimCustomers`, `DimProducts`, `DimRegion`, `DimDate` created from distinct values and using `row_number()` for surrogate keys.
- Fact table: `orderDWH.FactSales` assembled by joining the transaction data to dimensions.
- SCD Type 1: `sales_scd.DimProducts` and a `MERGE` example demonstrating update/insert behavior.

### Caveats & Notes

- The notebook is a demo: it inserts sample rows directly and uses simplified logic for clarity.
- The `MERGE` statement shown is generic SQL and may need adjustments to match the target engine's exact syntax (column lists, aliases, or `WHEN MATCHED THEN UPDATE SET` clause specifics).
- The surrogate key generation using `row_number()` is fine for demo data but in production you should introduce stable keys or controlled key assignment to avoid key churn.
- Consider adding transactional safety and error handling when migrating this to production ETL jobs.
