# Data Quality Monitoring Framework

A lightweight, notebook-based data quality monitoring framework built for Microsoft Fabric and Azure Data Lake. It profiles CSV datasets stored in the curated (gold) layer, tracks column-level statistics as a baseline, and runs daily checks to surface issues before they reach business users.

---

## How It Works

The framework operates in three stages, each corresponding to a notebook:

```
┌─────────────────────────────────────────────────────────────────┐
│                      Azure Data Lake (ADLS)                     │
│                    curated/ container (CSV files)               │
└──────────────────────────┬──────────────────────────────────────┘
                           │ read
                           ▼
┌──────────────────────────────────────────────────────────────────┐
│  Step 1 — Data Quality Curated.ipynb                            │
│  Scans all CSV files in the curated container.                  │
│  Generates a metadata hash per dataset and profiles each column │
│  (row count, null count, unique values, data type).             │
│  Writes to: TableLevelMetadata, ColumnLevelMetadata             │
└──────────────────────────┬───────────────────────────────────────┘
                           │
                           ▼
┌──────────────────────────────────────────────────────────────────┐
│  Step 2 — Data Quality ProfileAll.ipynb                         │
│  Re-reads labelled datasets and enriches column statistics      │
│  (mean, median, min, max, IQR, skewness for numerics;           │
│  category sets for categoricals; earliest/latest for datetimes).│
│  Flags daily-frequency datetime columns (IdentityFlag = "D").   │
│  Writes to: ColumnLevelMetadata (delete + re-insert)            │
└──────────────────────────┬───────────────────────────────────────┘
                           │
                           ▼
┌──────────────────────────────────────────────────────────────────┐
│  Step 3 — Data Quality Checkall.ipynb                           │
│  Runs checks against the stored baseline for each dataset.      │
│  Detects: column count/name mismatches, outliers, new           │
│  categories, stale daily datasets, estate master changes.       │
│  Writes to: StatusLog                                            │
└──────────────────────────────────────────────────────────────────┘
```

Steps 1 and 2 are run once per dataset (or whenever the schema changes). Step 3 is scheduled to run daily.

---

## Checks Performed

| Check | Type | Severity |
|---|---|---|
| Column count mismatch | Table-level | Critical |
| Column name mismatch | Table-level | Critical |
| Outliers (IQR method) | Numeric column | Warning |
| New categories detected | Categorical column | Warning |
| Missing expected categories | Categorical column | Warning |
| Invalid / unparseable datetime values | Datetime column | Warning |
| Daily dataset not refreshed (>3 days stale) | Datetime column | Critical |
| SAP BI snapshot row changes | Table-level | Warning |
| Estate master structural changes | Table-level | Warning/Critical |

---

## Database Schema

Results are written to a SQL Server database with three tables. See [`Database Schema/schema.md`](Database%20Schema/schema.md) for full column definitions, sample data, and design notes.

| Table | Purpose |
|---|---|
| `DataQuality.TableLevelMetadata` | One row per dataset snapshot |
| `DataQuality.ColumnLevelMetadata` | One row per column per snapshot |
| `DataQuality.StatusLog` | One row per detected issue |

All three tables are linked via `MetadataHash`, a SHA-256 hash computed from the dataset path and profiling timestamp.

---

## Prerequisites

### Environment
- **Microsoft Fabric** (notebooks run as Fabric Spark notebooks)
- **Azure Data Lake Storage Gen2** — curated container with CSV datasets
- **Azure Key Vault** — stores the ADLS access key and SQL Server credentials
- **Azure SQL Server** — hosts the `DataQuality` schema (see setup below)

### Python Packages

Install these in your Fabric notebook environment. Package source is public GitHub releases — no private feed token required.

```bash
%pip install https://github.com/yxuan1996/read_datalake_utils_fabric/releases/download/Production/read_datalake_utils-0.2.0-py3-none-any.whl -q
%pip install https://github.com/yxuan1996/sql_server_database_utils/releases/download/Production/sql_database_utils-0.2.0-py3-none-any.whl -q
%pip install https://github.com/yxuan1996/data_quality_utils/releases/download/Production/data_quality_utils-0.3.5-py3-none-any.whl -q
```

---

## Setup

### 1. Create the database tables

Run the SQL below against your Azure SQL Server database to create the three tables.

```sql
CREATE TABLE DataQuality.TableLevelMetadata (
    MetadataHash        VARCHAR(128)    NOT NULL,
    AccountOrServer     NVARCHAR(256),
    OriginalSource      NVARCHAR(50),
    StorageType         NVARCHAR(50),
    ContainerOrDatabaseName NVARCHAR(256),
    DatasetPathOrTable  NVARCHAR(512),
    N_Columns           INT,
    TablePropertyJSON   NVARCHAR(MAX),
    CreatedAt           DATETIME2
);

CREATE TABLE DataQuality.ColumnLevelMetadata (
    MetadataHash        VARCHAR(128),
    ColumnName          NVARCHAR(256),
    ColumnType          NVARCHAR(100),
    AnalyzedType        NVARCHAR(100),
    IdentityFlag        NVARCHAR(10),
    N_Rows              INT,
    N_Unique            INT,
    N_Nulls             INT,
    ColumnSample        NVARCHAR(512),
    ColumnPropertyJSON  NVARCHAR(MAX),
    CreatedAt           DATETIME2
);

CREATE TABLE DataQuality.StatusLog (
    AccountServer           NVARCHAR(256),
    OriginalSource          NVARCHAR(50),
    StorageType             NVARCHAR(50),
    ContainerOrDatabaseName NVARCHAR(256),
    DatasetPathOrTable      NVARCHAR(512),
    MetadataHash            VARCHAR(128),
    SeverityLevel           NVARCHAR(50),
    ColumnName              NVARCHAR(256),
    IssueDescription        NVARCHAR(512),
    IssueDetails            NVARCHAR(MAX),
    IssuePropertyJSON       NVARCHAR(MAX),
    CreatedAt               DATETIME2
);
```

### 2. Store secrets in Azure Key Vault

The notebooks retrieve all credentials at runtime via `mssparkutils.credentials.getSecret(...)`. Add the following secrets to your Key Vault:

| Secret Name | Value |
|---|---|
| `<storage-account-name>-key1` | ADLS Gen2 account access key |
| `az-sdpdb-azuresqldatabaseprd-dataquality-user` | SQL Server username |
| `az-sdpdb-azuresqldatabaseprd-dataquality-password` | SQL Server password |

### 3. Configure the notebooks

Each notebook has a configuration cell near the top. Update these values to match your environment:

```python
# Storage
source_storage_account_name = "<your-adls-account-name>"
curated_container_name = "curated"

# Key Vault
access_key_secret = mssparkutils.credentials.getSecret(
    '<your-key-vault-url>', '<your-adls-account-name>-key1'
)

# SQL Server connection
conn_str = (
    "DRIVER={ODBC Driver 18 for SQL Server};"
    "SERVER=<your-sql-server>.database.windows.net;"
    "DATABASE=<your-database-name>;"
    f"UID={db_username};"
    f"PWD={db_password}"
)
```

---

## Running the Notebooks

Run the notebooks in order. Steps 1 and 2 are one-time setup (re-run only if you add new datasets or the schema changes). Step 3 runs daily.

### Step 1 — `Data Quality Curated.ipynb`

**What it does:** Scans every top-level CSV file in the curated container, computes a metadata hash, and profiles each column. Skips datasets that have already been ingested (hash already exists in `TableLevelMetadata`).

**When to run:** Once on initial setup, and again whenever new datasets are added to the curated layer.

**Expected output:** New rows in `TableLevelMetadata` and `ColumnLevelMetadata` for each new dataset.

> **Note:** Very large files can be added to the `skip_list` in the notebook to avoid timeouts.

---

### Step 2 — `Data Quality ProfileAll.ipynb`

**What it does:** Re-reads all labelled datasets and enriches the column metadata with full statistical profiles (IQR, skewness, category sets, datetime ranges). Also identifies daily-frequency datetime columns and sets `IdentityFlag = "D"` — these columns are checked for staleness in Step 3.

**When to run:** Once after Step 1. Re-run if you want to refresh the statistical baseline (e.g. after a significant data change).

**Expected output:** Updated rows in `ColumnLevelMetadata`.

> **Note:** This notebook has a long runtime as it reads every profiled dataset in full.

---

### Step 3 — `Data Quality Checkall.ipynb`

**What it does:** The daily monitoring job. Reads each dataset against its stored baseline and runs all checks. Writes any detected issues to `StatusLog`. Also computes SAP BI statistics (row counts, zero/null rates grouped by financial year and month) and detects estate master changes.

**When to run:** Daily, on a scheduled trigger in Microsoft Fabric.

**Expected output:** New rows in `StatusLog` for any issues found. SAP BI stats written to the structured layer as CSV.

---

## Scheduling

In Microsoft Fabric, open `Data Quality Checkall.ipynb` and use the **Schedule** option to configure a daily run. Step 3 is the only notebook that needs to run on a recurring schedule — Steps 1 and 2 are run manually as needed.

---

## Output

Issues are written to `DataQuality.StatusLog` with a severity of `Warning` or `Critical`. Connect a reporting tool (e.g. Power BI) to this table to build a monitoring dashboard.

Example issues logged:

| Dataset | Column | Issue | Severity |
|---|---|---|---|
| `compiled_global_hse_cai_omega.csv` | `Year Month` | Daily Dataset Not Refreshed | Critical |
| `monthly_ffb_purchase_third_party.csv` | `Plant Code` | New categories detected: `M112`, `M276` | Warning |
| `compiled_production_cages_unprocessed_carryfw.csv` | `FFB_Cages_Carry_Forward` | 27,142 outliers found | Warning |

---

## Project Structure

```
.
├── Scripts/
│   ├── Data Quality Curated.ipynb      # Step 1: initial dataset scan & profiling
│   ├── Data Quality ProfileAll.ipynb   # Step 2: enrich column statistics
│   └── Data Quality Checkall.ipynb     # Step 3: daily quality checks
├── Database Schema/
│   ├── schema.md                       # Full schema documentation
│   ├── DataQualitySchema.csv           # Schema definition (CSV)
│   ├── TableLevelMetadata.json         # Sample data
│   ├── ColumnLevelMetadata.json        # Sample data
│   └── StatusLog.json                  # Sample data
└── README.md
```
