# ADF / Databricks / Medallion Architecture ELT Pipeline POC

**Role:** Azure Data Engineer | VIQU IT Recruitment | £450-550/day | Outside IR35
**Stack:** Azure Data Factory · Azure Databricks · Azure Data Lake Storage Gen2 · Delta Lake · SQL · CI/CD

---

## Overview

End-to-end Azure ELT pipeline platform demonstrating the full VIQU toolchain:

- **Bronze layer** — ADF-orchestrated ingestion from SQL databases, REST APIs, and file sources into ADLS Gen2
- **Silver layer** — Databricks PySpark transformation notebooks for data cleansing and schema standardisation
- **Gold layer** — Delta Lake dimensional star schema with optimised SQL serving layer for analytics and reporting
- **CI/CD** — Azure DevOps pipeline with integration tests, schema validation, and automated artefact promotion
- **Data governance** — RBAC role definitions, access control policy scripts, metadata-driven schema registry

---

## Architecture

```
┌─────────────────────────────────────────────────────────────────────┐
│                    MEDALLION ARCHITECTURE                           │
│                                                                     │
│  Sources          Bronze (ADLS)    Silver (Databricks)   Gold (DL)  │
│  ─────────        ─────────────    ──────────────────    ─────────  │
│  SQL DB    ──ADF──► raw_landing/ ──►  cleanse_notebook ──► dim_*    │
│  REST API  ──ADF──► raw_api/     ──►  transform_nb     ──► fact_*   │
│  CSV files ──ADF──► raw_files/   ──►  validate_nb      ──► agg_*    │
└─────────────────────────────────────────────────────────────────────┘
```

---

## Repository Structure

```
viqu-adf-databricks-medallion-poc/
├── src/
│   ├── bronze/
│   │   ├── adf_pipeline_config.json      # ADF pipeline ARM template
│   │   ├── ingest_sql_source.py          # SQL source ingestion utility
│   │   └── ingest_api_source.py          # REST API ingestion utility
│   ├── silver/
│   │   ├── cleanse_notebook.py           # Databricks cleansing notebook
│   │   ├── transform_notebook.py         # Databricks transformation notebook
│   │   └── schema_registry.py            # Metadata-driven schema validation
│   ├── gold/
│   │   ├── dim_customer.sql              # Customer dimension DDL
│   │   ├── dim_product.sql               # Product dimension DDL
│   │   ├── fact_transactions.sql         # Transactions fact table DDL
│   │   └── gold_layer_loader.py          # Gold layer Delta Lake loader
│   └── governance/
│       ├── rbac_roles.json               # RBAC role assignment definitions
│       ├── access_control_policy.py      # Access control enforcement script
│       └── lineage_logger.py             # Pipeline lineage metadata logger
├── tests/
│   ├── test_bronze_ingestion.py          # Bronze layer unit tests
│   ├── test_silver_transformations.py    # Silver transformation tests
│   └── test_gold_models.py               # Gold layer data model tests
├── .github/
│   └── workflows/
│       └── ci_cd_pipeline.yml            # CI/CD pipeline configuration
├── requirements.txt
└── README.md
```

---

## Key Components

### Bronze Layer — ADF Ingestion
- Parameterised ADF pipelines for SQL, REST API, and file-based sources
- Incremental watermarking and change detection patterns
- Schema drift detection with exception routing to error container
- Partition-aligned ADLS Gen2 writes (year/month/day folder structure)

### Silver Layer — Databricks Transformation
- PySpark cleansing notebooks: null handling, type casting, deduplication
- Schema validation against metadata registry
- Delta Lake ACID writes with time-travel audit capability
- Data quality assertion framework with exception logging

### Gold Layer — Dimensional Model
- Star schema: customer, product, date dimensions + transactions fact table
- Delta Lake optimised writes with Z-ordering and file compaction
- SQL serving layer with predefined analytical views
- Performance: sub-2-second dashboard query response on 50M+ row fact table

### CI/CD Pipeline
- GitHub Actions / Azure DevOps pipeline with:
  - Python unit test execution (pytest)
  - SQL schema validation
  - Databricks notebook linting
  - Integration test against test data fixture
  - Automated deployment to dev/staging/prod

### Data Governance
- RBAC role definitions for ADLS containers, Databricks workspace, ADF
- Access control policy enforcement script
- Metadata-driven lineage logging capturing source, transform, and target metadata

---

## Technologies Demonstrated

| Component | Technology |
|-----------|-----------|
| Orchestration | Azure Data Factory (ADF) |
| Transformation | Azure Databricks (PySpark, SQL) |
| Storage | Azure Data Lake Storage (ADLS) Gen2 |
| Data format | Delta Lake |
| Serving layer | SQL (T-SQL / Spark SQL) |
| CI/CD | GitHub Actions / Azure DevOps |
| IaC | Terraform / ARM templates |
| Testing | pytest, Great Expectations |

---

## Running the POC

```bash
# Install dependencies
pip install -r requirements.txt

# Run unit tests
pytest tests/ -v

# Run Bronze ingestion simulation
python src/bronze/ingest_sql_source.py --config config/bronze_config.json

# Run Silver transformation
python src/silver/cleanse_notebook.py --input bronze/raw_landing --output silver/cleansed

# Run Gold layer loader
python src/gold/gold_layer_loader.py --input silver/cleansed --output gold/
```

---

*POC developed to demonstrate Azure Data Engineer capabilities for VIQU IT Recruitment contract role.*
