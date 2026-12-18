# Oracle to Databricks ETL Migration Simulation

## Project Overview

An end-to-end Data Engineering project that simulates
migrating Oracle order management data into Databricks
using PySpark, Spark SQL, and Delta Lake.

The pipeline implements Medallion Architecture,
incremental processing, data validation, audit logging,
and failure recovery.

## Architecture

![ETL Architecture](docs/architecture.png)

## Technology Stack

- Databricks
- PySpark
- Spark SQL
- Delta Lake
- Python
- Databricks Workflows
- GitHub

## Data Pipeline

1. Source: Ingest customer and order CSV files.
2. Bronze: Store raw data with ingestion metadata.
3. Silver: Clean, validate, and transform records.
4. Gold: Generate customer and order analytics.
5. Incremental ETL: Process inserts and updates.
6. Monitoring: Track execution status and errors.

## Key Features

- Bronze, Silver, Gold Medallion Architecture
- Dynamic watermark-based incremental loading
- Delta MERGE for inserts and updates
- Retry-safe Bronze ingestion
- Data cleansing and deduplication
- Spark SQL analytical transformations
- Source-to-target reconciliation
- ETL audit logging
- Exception handling and failure recovery
- Automated Databricks Workflows

## Workflow Automation

Implemented a five-task Databricks Workflow:

1. Source ingestion
2. Bronze ingestion
3. Silver transformation
4. Gold transformation
5. Data validation

A separate incremental pipeline handles changed records.

## Data Quality

Implemented checks for:

- Duplicate order IDs
- Null primary keys
- Invalid order amounts
- Silver-to-Gold reconciliation

## Failure Recovery

Implemented exception handling and audit logging
for successful and failed executions.

Configured Databricks task retries and tested
recovery from a simulated failure after Bronze ingestion.

## Project Results

- Successfully executed the end-to-end ETL workflow.
- Implemented incremental inserts and updates.
- Automated dynamic watermark management.
- Maintained historical order versions in Bronze.
- Implemented execution monitoring using audit tables.

## Project Limitations

This project uses synthetic CSV datasets to simulate
Oracle source tables.

It does not establish a live Oracle JDBC connection
or implement full Change Data Capture.

## Future Enhancements

- Oracle JDBC integration
- Oracle CDC
- Automated unit testing
- Durable recovery checkpoints
- CI/CD integration
