# Databricks Lakehouse

A end-to-end **Medallion Architecture** (Bronze → Silver → Gold) data pipeline built on **Databricks** using **PySpark**, **Delta Lake**, and **Unity Catalog**. Raw CRM and ERP extracts are ingested, cleaned, and modeled into a business-ready star schema, with orchestration notebooks that chain each layer into a single runnable entry point.

## Architecture

```
raw CSV files (Volume)
        │
        ▼
 ┌───────────────┐      ┌───────────────┐      ┌───────────────┐
 │    BRONZE     │ ───▶ │    SILVER     │ ───▶ │     GOLD      │
 │  raw ingest   │      │  cleaned &    │      │  star schema  │
 │  (as-is)      │      │  standardized │      │  (analytics)  │
 └───────────────┘      └───────────────┘      └───────────────┘
 workspace.bronze.*      workspace.silver.*      workspace.gold.*
```

Each layer is a Unity Catalog schema (`bronze`, `silver`, `gold`) inside the `workspace` catalog, backed by Delta tables.

- **Bronze** — raw CRM/ERP CSVs are loaded as-is into Delta tables, no transformations.
- **Silver** — per-source cleaning: whitespace trimming, code-to-label normalization (gender, marital status, country, product line), invalid date/value handling, deduplication of business keys, and column renaming to a consistent naming convention.
- **Gold** — Silver tables are joined and reshaped into a dimensional model (`dim_customers`, `dim_products`, `fact_sales`) with surrogate keys, ready for BI/analytics consumption.

## Data sources

Source data lives under [`datasets/`](datasets):

| Path | Description |
|---|---|
| `datasets/engineering/source_crm/` | CRM extracts: `cust_info.csv`, `prd_info.csv`, `sales_details.csv` |
| `datasets/engineering/source_erp/` | ERP extracts: `CUST_AZ12.csv`, `LOC_A101.csv`, `PX_CAT_G1V2.csv` |
| `datasets/analysts/sales_dataset/` | Pre-built star schema (`dim_customers`, `dim_products`, `fact_sales`) matching the target Gold model |
| `datasets/analysts/hr_dataset/` | Standalone HR dataset for ad-hoc analytics, unrelated to the CRM/ERP pipeline |

The CRM/ERP files feed the Bronze → Silver → Gold pipeline; the `analysts/` datasets are reference/exploration data.

## Project structure

```
script/
├── init_lakehouse.ipynb        # creates catalog schemas + raw file volume
├── bronze/
│   ├── bronze_layer(basic).ipynb        # straightforward per-file ingestion
│   └── bronze_layer_(improved).ipynb    # config-driven ingestion loop
├── silver/
│   ├── crm/
│   │   ├── silver_crm_cust_info.ipynb
│   │   ├── silver_crm_prd_info.ipynb
│   │   └── silver_crm_sales_details.ipynb
│   ├── erp/
│   │   ├── silver_erp_cust_az12.ipynb
│   │   ├── silver_erp_loc_a101.ipynb
│   │   └── silver_erp_px_cat_g1v2.ipynb
│   └── silver_orchestration.ipynb       # runs all Silver notebooks in sequence
└── gold/
    ├── gold_dim_customers.ipynb
    ├── gold_dim_products.ipynb
    ├── gold_fact_sales.ipynb
    └── gold_orchestration.ipynb         # runs all Gold notebooks in sequence
```

## Data model (Gold layer)

```
        dim_customers                      dim_products
      ┌─────────────────┐               ┌──────────────────┐
      │ customer_key PK  │               │ product_key   PK │
      │ customer_id      │               │ product_id       │
      │ customer_number  │               │ product_number   │
      │ first_name       │               │ product_name     │
      │ last_name        │               │ category_id      │
      │ country          │               │ category         │
      │ marital_status   │               │ subcategory      │
      │ gender           │               │ maintenance_flag │
      │ birthdate        │               │ product_line     │
      │ create_date       │               │ start_date       │
      └────────┬─────────┘               └─────────┬────────┘
               │                                    │
               │            fact_sales              │
               │        ┌──────────────────┐        │
               └───────▶│ order_number     │◀───────┘
                        │ product_key   FK │
                        │ customer_key  FK │
                        │ order_date       │
                        │ ship_date        │
                        │ due_date         │
                        │ sales_amount     │
                        │ quantity         │
                        │ price            │
                        └──────────────────┘
```

## How it runs

1. **Setup** — `init_lakehouse.ipynb` selects the `workspace` catalog, creates the `bronze`/`silver`/`gold` schemas, and provisions a Volume for raw source files.
2. **Bronze** — the raw CRM/ERP CSVs (uploaded to the Volume) are read with an inferred schema and written as Delta tables. The *improved* version drives ingestion from a config list instead of one cell per file.
3. **Silver** — `silver_orchestration.ipynb` runs each per-source cleaning notebook: trims strings, normalizes coded values into readable labels, fixes/casts dates, derives missing prices, drops rows with missing keys, and renames columns to the target naming convention.
4. **Gold** — `gold_orchestration.ipynb` runs each dimensional-model notebook: `dim_customers` and `dim_products` join Silver CRM/ERP tables and assign surrogate keys via `ROW_NUMBER()`; `fact_sales` joins Silver sales against the two Gold dimensions.

Each orchestration notebook (`silver_orchestration.ipynb`, `gold_orchestration.ipynb`) is designed to be the single entry point for its layer, so it can be scheduled directly as a Databricks Job task.

## Tech stack

- [Databricks](https://www.databricks.com/) (Free Edition / serverless compute)
- PySpark / Spark SQL
- Delta Lake
- Unity Catalog (catalogs, schemas, Volumes)
