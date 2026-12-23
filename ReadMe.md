# Healthcare - Lab Data - Data Engineering Project (Azure Data Factory + Databricks)

> **Note:** This is a portfolio project built to showcase data engineering skills. All data, including patient, doctor, hospital and insurance records, is fictional.

An end-to-end, metadata-driven data pipeline for a healthcare centre. It ingests data from a backend PostgresDB and raw CSV files saved to ADLS gen2, processes it through a medallion architecture in Databricks, and produces reporting tables, a dashboard and a Databricks Genie agent for asking questions about the data.

**Databricks repository:** [Healthcare-LabData-ADB](https://github.com/shilparng04-sys/Healthcare-LabData-ADB). This repository holds the Azure Data Factory orchestration; the notebooks, source-to-target mapping and dashboard are in Healthcare-LabData-ADB.

## Architecture

![Architecture diagram](architecture.png)

| Layer | What happens |
|---|---|
| Landing | ADF copies source data into timestamped folders in ADLS |
| Bronze | Data is appended to tables, with landing and insert timestamps |
| Silver | Each batch is loaded using a full overwrite, append or merge, with audit timestamps |
| Gold | Reporting tables are rebuilt from Silver on every run |

## Orchestration (Azure Data Factory)

| Pipeline | Purpose |
|---|---|
| `PL_Master` | Runs database and CSV ingestion in parallel, then Silver to Gold |
| `PL_Source_To_Silver_Main` | Loops over the active tables for a source system |
| `PL_Source_to_Silver_Inner` | Copies one table to Landing, then runs the Bronze and Silver notebooks |
| `PL_Silver_to_Gold` | Runs the notebook for each active Gold table |

Azure SQL Database stores the pipeline metadata:

- `ctrl.table_config`: which tables to process and how to load them
- `ctrl.watermark`: the last load point for incremental loads
- `ctrl.audit_log`: run status, start and end times, and record counts

Azure Key Vault holds the database passwords and the Databricks access token.

## Gold tables

| Table | One row per | Contents |
|---|---|---|
| `patient_360` | Patient | Demographics, hospital, insurer and lab test counts |
| `hospital_daily_summary` | Hospital per day | Test volumes, abnormal and critical rates, day-over-day change |
| `lab_test_trends` | Test type per month | Test volumes, abnormal and critical rates, month-over-month change |

A separate notebook builds a calendar dimension covering 1940 to 2030.

## Dashboard

**Lab Testing Insights** has pages for Patient 360, Hospital Performance and Lab Results, with filters for hospital and state.

### Patient 360

![Patient 360 dashboard page](images/dashboard-patient-360.png)

### Hospital Performance

![Hospital Performance dashboard page](images/dashboard-hospital-performance.png)

### Lab Results

![Lab Results dashboard page](images/dashboard-lab-results.png)

## Genie agent

**Lab Data Insights** is a Databricks Genie space that lets users ask questions about the data in plain English. Its configuration file is excluded from version control, so it is not included in the Databricks repository.

## Technologies

Azure Data Factory, Azure Data Lake Storage Gen2, Azure Databricks (PySpark, SQL, Delta tables, Genie), Azure SQL Database, Azure Key Vault and PostgresDB.
