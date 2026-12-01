<p align="center">
  <img src="assets/banner.png" alt="BigStar ELT Pipeline" width="100%">
</p>

# BigStar ELT Data Pipeline

**A dbt project that turns raw PostgreSQL tables, loaded into BigQuery by Airbyte, into tested staging views and analytics-ready fact and dimension tables.**

![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat&logo=postgresql&logoColor=white)
![Airbyte](https://img.shields.io/badge/Airbyte-615EFF?style=flat&logo=airbyte&logoColor=white)
![BigQuery](https://img.shields.io/badge/BigQuery-669DF6?style=flat&logo=googlebigquery&logoColor=white)
![dbt](https://img.shields.io/badge/dbt-FF694B?style=flat&logo=dbt&logoColor=white)
![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)

## Why it exists

Operational databases are built for the app, not for analysis. This project shows the ELT pattern: copy the raw
tables into the warehouse unchanged, then do every transformation in SQL inside BigQuery with dbt. The raw layer stays
intact, so models can be rebuilt at any time without re-ingesting, and every step from raw to mart is versioned and
tested.

**What lives in this repo:** the dbt transformation layer (sources, models, tests, docs). The PostgreSQL database and
the Airbyte connection are set up outside the repo; the project only expects Airbyte to have landed the tables in a
BigQuery dataset named `raw`.

## Features

- **Sources with freshness checks** on the Airbyte `_airbyte_extracted_at` column (warn after 24h, error after 48h)
- **Staging views** (`stg_customers`, `stg_orders`): rename to snake_case, cast types, lower-case email and status
- **`dim_customers`** table: one row per customer with lifetime orders, lifetime value, first and most recent order
  (cancelled and returned orders excluded)
- **`fct_orders`** incremental model: `merge` on `order_id`, only processes rows with a newer `loaded_at` than the
  table already holds
- **12 data tests**: `unique`, `not_null`, `relationships` and `accepted_values` on keys and order status
- **Column docs** in `schema.yml`, surfaced by `dbt docs`

## Pipeline

```mermaid
flowchart LR
    A[(PostgreSQL<br/>source DB)] -->|Airbyte| B[(BigQuery<br/>raw dataset)]
    B --> C[dbt staging<br/>views]
    C --> D[dbt marts<br/>dim_customers, fct_orders]
    D --> E[BI tools]
```

```
raw.customers ──> stg_customers ──┐
                                  ├──> dim_customers
raw.orders ─────> stg_orders ─────┤
                                  └──> fct_orders (incremental)
```

## Tech stack

| Layer | Tool | Role here |
|-------|------|-----------|
| Source | PostgreSQL | Operational customers and orders tables |
| Ingestion | Airbyte | Loads source tables into BigQuery `raw` (configured outside this repo) |
| Warehouse | BigQuery | Storage and compute for all transformations |
| Transformation | dbt (dbt-bigquery) | Models, tests, docs |

## Expected raw tables

The staging models read these columns from the `raw` dataset in your BigQuery project:

| Table | Columns used |
|-------|--------------|
| `raw.customers` | `id`, `email`, `first_name`, `last_name`, `created_at`, `_airbyte_extracted_at` |
| `raw.orders` | `id`, `customer_id`, `status`, `amount`, `created_at`, `_airbyte_extracted_at` |

`status` must be one of `placed`, `shipped`, `completed`, `cancelled`, `returned` (any case) or the
`accepted_values` test fails.

## Setup and run

Requires Python 3.10 or newer. Verified with dbt-core 1.12 and dbt-bigquery 1.12 on Python 3.12.

```bash
git clone https://github.com/nitesht2/bigstar-data-pipeline.git
cd bigstar-data-pipeline

python3 -m venv .venv && source .venv/bin/activate
pip install dbt-bigquery

# BigQuery connection profile (reads everything from env vars)
mkdir -p ~/.dbt && cp profiles.yml.example ~/.dbt/profiles.yml
export DBT_GCP_PROJECT=your-gcp-project
export DBT_BQ_DATASET=analytics
export DBT_GCP_KEYFILE=/path/to/service-account.json

dbt deps     # installs dbt_utils (no credentials needed)
dbt parse    # validates the project offline
```

`dbt parse` does not connect to BigQuery or open the key file, but `DBT_GCP_PROJECT` and `DBT_GCP_KEYFILE` must be
set (any value works) because the profile and `sources.yml` read them.

These need a real BigQuery project, a service account key and the Airbyte-loaded `raw` tables:

```bash
dbt debug                   # check the connection
dbt source freshness        # check Airbyte loads are recent
dbt build                   # run models and tests in dependency order
dbt docs generate && dbt docs serve
```

Models are written to `<DBT_BQ_DATASET>_staging` and `<DBT_BQ_DATASET>_marts` (dbt's default custom schema naming),
for example `analytics_staging` and `analytics_marts`.

## Configuration

| Env var | Required | Used in | Purpose |
|---------|----------|---------|---------|
| `DBT_GCP_PROJECT` | yes | `profiles.yml`, `sources.yml` | GCP project that holds the `raw` dataset and the output datasets |
| `DBT_BQ_DATASET` | no (default `analytics`) | `profiles.yml` | Base dataset name for dbt output |
| `DBT_GCP_KEYFILE` | yes | `profiles.yml` | Path to a service account JSON key |

Keep the key file and your real `profiles.yml` out of the repo; both are covered by `.gitignore`.

## Project structure

```
models/
├── staging/
│   ├── sources.yml          # raw Airbyte tables + freshness checks
│   ├── stg_customers.sql    # 1:1 clean of raw.customers
│   ├── stg_orders.sql       # 1:1 clean of raw.orders
│   └── schema.yml           # tests + column docs
└── marts/
    ├── dims/
    │   └── dim_customers.sql    # customer + lifetime order metrics
    ├── facts/
    │   └── fct_orders.sql       # order-grain fact, incremental (merge)
    └── schema.yml
dbt_project.yml              # project config (staging = views, marts = tables)
packages.yml                 # dbt_utils dependency (not used by the current models)
package-lock.yml             # pinned package versions
profiles.yml.example         # BigQuery connection template
assets/banner.png
```

## Notes

- `stg_customers.sql` has a commented-out filter for Airbyte CDC soft deletes (`_ab_cdc_deleted_at is null`).
  It is off by default because that column only exists when the connection uses CDC.
- On the very first `fct_orders` run the model builds the full table; later runs only merge newer rows.

## License

MIT. See [LICENSE](LICENSE).
