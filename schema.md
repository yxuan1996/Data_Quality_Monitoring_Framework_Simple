# Data Quality Monitoring — Database Schema

This document describes the SQL database schema that backs the Data Quality Monitoring system. The database is used to persist profiling snapshots, track monitored datasets, and log detected data quality issues.

---

## Overview

The schema consists of three tables:

| Table | Purpose |
|---|---|
| `TableLevelMetadata` | One row per dataset snapshot — tracks what was scanned and when |
| `ColumnLevelMetadata` | One row per column per snapshot — stores profiling statistics |
| `StatusLog` | One row per detected issue — the alert log |

All three tables are linked via `MetadataHash`, a SHA-256 hash that uniquely identifies a dataset at a point in time.

---

## Entity Relationship

```
TableLevelMetadata
       │
       │  MetadataHash (1 : many)
       │
ColumnLevelMetadata
       │
       │  MetadataHash (1 : many)
       │
   StatusLog
```

---

## Table Definitions

### 1. `TableLevelMetadata`

Stores one record per dataset each time it is profiled. This is the top-level entry point — it captures where the dataset lives and a high-level summary.

| Column | Type | Nullable | Description |
|---|---|---|---|
| `MetadataHash` | `varchar(128)` | NO | SHA-256 hash — primary key linking to column and status records |
| `AccountOrServer` | `nvarchar(256)` | YES | Azure Data Lake storage account name (e.g. `adlsgdigdatalakeprd`) |
| `OriginalSource` | `nvarchar(50)` | YES | Upstream source system (e.g. `SAP`, `elab`, `CRS`) |
| `StorageType` | `nvarchar(50)` | YES | Storage medium (e.g. `Datalake`, `SQL`) |
| `ContainerOrDatabaseName` | `nvarchar(256)` | YES | Container or database name (e.g. `curated`) |
| `DatasetPathOrTable` | `nvarchar(512)` | YES | Full path to the CSV file or table name within the container |
| `N_Columns` | `int` | YES | Number of columns detected in the dataset at scan time |
| `TablePropertyJSON` | `nvarchar(MAX)` | YES | Reserved for additional table-level properties (currently `{}`) |
| `CreatedAt` | `datetime2` | YES | Timestamp when the profiling run completed |

**Notes:**
- `MetadataHash` is the only non-nullable column — it must always be present for the record to be linkable.
- `N_Columns` is critical for schema drift detection. A change here triggers a column count mismatch alert.
- `TablePropertyJSON` is a flexible field for future extension without schema migrations.

**Sample data:**
```json
{
  "MetadataHash": "02403595...",
  "AccountOrServer": "PRDDatalake",
  "OriginalSource": "SAP",
  "StorageType": "Datalake",
  "ContainerOrDatabaseName": "curated",
  "DatasetPathOrTable": "sap_mills_marketing_expenses/monthly_mills_marketing_expenses.csv",
  "N_Columns": 22,
  "CreatedAt": "2025-07-31 09:15:24"
}
```

---

### 2. `ColumnLevelMetadata`

Stores one record per column per profiling run. Contains descriptive statistics and a sample of column values, used as the baseline for anomaly detection on subsequent runs.

| Column | Type | Nullable | Description |
|---|---|---|---|
| `MetadataHash` | `varchar(128)` | YES | Foreign key linking back to `TableLevelMetadata` |
| `ColumnName` | `nvarchar(256)` | YES | Name of the column as it appears in the dataset |
| `ColumnType` | `nvarchar(100)` | YES | Raw dtype from pandas (e.g. `float64`, `int64`, `object`) |
| `AnalyzedType` | `nvarchar(100)` | YES | Categorised type used by the monitoring logic (`numeric`, `categorical`, `datetime`) |
| `IdentityFlag` | `nvarchar(10)` | YES | Marks whether the column is treated as an identity/key column (`Y`/`N`) |
| `N_Rows` | `int` | YES | Row count at the time of profiling |
| `N_Unique` | `int` | YES | Number of distinct values in the column |
| `N_Nulls` | `int` | YES | Number of null/missing values |
| `ColumnSample` | `nvarchar(512)` | YES | Short list of representative values (stored as a string) |
| `ColumnPropertyJSON` | `nvarchar(MAX)` | YES | Statistical summary (mean, median, min, max, Q1, Q3, IQR, skewness) for numeric columns; category set for categoricals |
| `CreatedAt` | `datetime2` | YES | Timestamp when the profiling run completed |

**Notes:**
- `AnalyzedType` drives which checks are applied. A column typed as `numeric` gets IQR-based outlier detection; a column typed as `categorical` gets new-category detection.
- `ColumnPropertyJSON` stores the baseline statistics. On subsequent runs, the system compares fresh statistics against this baseline to detect drift.
- `N_Unique` for categorical columns is used to decide whether a column is truly categorical or closer to a free-text field — columns with very high cardinality are treated differently.

**Sample data (numeric column):**
```json
{
  "MetadataHash": "ad6c20a2...",
  "ColumnName": "Fiscal_Month",
  "ColumnType": "int64",
  "AnalyzedType": "numeric",
  "IdentityFlag": "N",
  "N_Rows": 302258,
  "N_Unique": 12,
  "N_Nulls": 0,
  "ColumnSample": "[5, 2, 10]",
  "ColumnPropertyJSON": {
    "mean": 6.31,
    "median": 6.0,
    "min": 1.0,
    "max": 12.0,
    "Q1": 3.0,
    "Q3": 9.0,
    "IQR": 6.0,
    "skewness": 0.031
  },
  "CreatedAt": "2025-11-18 08:30:40"
}
```

---

### 3. `StatusLog`

The alert log. Every time a check fails, a record is written here. This is the primary output consumed by dashboards and notifications.

| Column | Type | Nullable | Description |
|---|---|---|---|
| `AccountServer` | `nvarchar(256)` | YES | Azure Data Lake storage account of the affected dataset |
| `OriginalSource` | `nvarchar(50)` | YES | Upstream source system of the affected dataset |
| `StorageType` | `nvarchar(50)` | YES | Storage type of the affected dataset |
| `ContainerOrDatabaseName` | `nvarchar(256)` | YES | Container or database of the affected dataset |
| `DatasetPathOrTable` | `nvarchar(512)` | YES | Full path or table name of the affected dataset |
| `MetadataHash` | `varchar(128)` | YES | Hash linking back to the profiling snapshot that triggered the issue |
| `SeverityLevel` | `nvarchar(50)` | YES | Issue severity — either `Warning` or `Critical` |
| `ColumnName` | `nvarchar(256)` | YES | Column where the issue was detected (nullable for table-level issues) |
| `IssueDescription` | `nvarchar(512)` | YES | Short, human-readable description of the check that failed |
| `IssueDetails` | `nvarchar(MAX)` | YES | Detailed output — counts, values, or timestamps related to the issue |
| `IssuePropertyJSON` | `nvarchar(MAX)` | YES | Structured version of `IssueDetails` for programmatic consumption |
| `CreatedAt` | `datetime2` | YES | Timestamp when the issue was logged |

**Severity levels:**

| Level | Meaning |
|---|---|
| `Warning` | Issue detected but data may still be usable — requires investigation |
| `Critical` | Serious issue that likely impacts reporting — requires immediate action |

**Known issue types (from `IssueDescription`):**

| IssueDescription | Trigger |
|---|---|
| `Outliers detected` | Column values outside IQR-based bounds |
| `New categories detected` | Categorical column contains values not seen in the baseline |
| `Daily Dataset Not Refreshed` | Latest timestamp in dataset has not advanced since the last run |

**Sample data:**
```json
{
  "AccountServer": "PRDDatalake",
  "DatasetPathOrTable": "compiled_omega_dataset/compiled_omega.csv",
  "MetadataHash": "025d1da2...",
  "SeverityLevel": "Critical",
  "ColumnName": "Year Month",
  "IssueDescription": "Daily Dataset Not Refreshed",
  "IssueDetails": "Latest datetime 2025-03-01",
  "IssuePropertyJSON": "{\"Latest datetime\": \"2025-03-01\"}",
  "CreatedAt": "2026-02-12 13:33:20"
}
```

---

## Design Notes

**Why `MetadataHash` as the linking key?**
The hash is computed from the dataset path and profiling timestamp. This means every profiling run produces a new hash, giving the system a full history of snapshots rather than overwriting previous state. You can look back at what a dataset looked like six months ago without any separate versioning table.

**Why `nvarchar(MAX)` for JSON fields?**
Categorical columns can have very large category sets. Rather than trying to normalize these into a separate table, the JSON blob approach keeps the schema simple. The trade-off is that querying inside the JSON requires parsing — acceptable for our reporting volume.

**Why are all columns nullable (except `MetadataHash`)?**
This was a deliberate choice to avoid write failures when checks run partially or when a dataset is missing optional metadata. A failed row write would be worse than a row with some nulls — we'd rather have incomplete data visible than silently lose a log entry.

