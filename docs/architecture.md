# Oracle to Databricks ETL Pipeline Architecture

## 1. Project Overview

This project demonstrates an end-to-end data engineering
pipeline using Databricks, PySpark, Spark SQL, and Delta Lake.

It simulates the migration of Oracle order management data
into a Databricks Lakehouse architecture.

## 2. Technology Stack

- Databricks
- Apache Spark
- PySpark
- Spark SQL
- Delta Lake
- Python
- Databricks Workflows
- GitHub

## 3. Data Architecture

The pipeline follows Medallion Architecture.

CSV Source Files
       |
       v
Source Delta Tables
       |
       v
Bronze Layer
       |
       v
Silver Layer
       |
       v
Gold Layer
       |
       v
Business Analytics

## 4. Source Layer

Source datasets:

- customers.csv
- orders.csv

The CSV files simulate Oracle database tables.

PySpark reads the files and stores the data
in Delta source tables.

## 5. Bronze Layer

Bronze tables:

- bronze_customers
- bronze_orders

Responsibilities:

- Preserve source records.
- Capture ingestion timestamps.
- Track source systems.
- Maintain batch identifiers.
- Preserve historical order versions.
- Prevent duplicate versions using Delta MERGE.

## 6. Silver Layer

Silver tables:

- silver_customers
- silver_orders

Transformations:

- Null validation
- Duplicate removal
- Data type conversion
- Date standardization
- Customer name standardization
- Order amount validation
- Incremental updates using Delta MERGE

## 7. Gold Layer

Gold tables:

- gold_customer_sales
- gold_order_status
- gold_city_sales

Business transformations:

- Customer-wise completed sales
- Order status analysis
- City-wise sales aggregation

Spark SQL is used to create analytical datasets.

## 8. Incremental Processing

The incremental pipeline uses a watermark control table.

Control table:

etl_watermark

Processing steps:

1. Read the previous watermark.
2. Extract records with newer UPDATED_AT values.
3. Calculate the new watermark dynamically.
4. Ingest changed records into Bronze.
5. MERGE updates into Silver.
6. Refresh Gold tables.
7. Validate the processed data.
8. Update the watermark after successful processing.

## 9. Audit Logging

Audit table:

etl_audit_log

Captured information:

- Run ID
- Pipeline name
- Start time
- End time
- Records processed
- Execution status
- Error message

## 10. Error Handling and Recovery

The pipeline includes:

- Python exception handling
- SUCCESS and FAILED audit records
- Databricks task retry configuration
- Retry-safe Bronze MERGE
- Silver UPSERT operations
- Failure recovery testing

## 11. Workflow Orchestration

The full-load workflow contains five tasks:

1. Source ingestion
2. Bronze ingestion
3. Silver transformation
4. Gold transformation
5. Data validation

A separate incremental workflow processes changed records.

## 12. Limitations

- Oracle data is simulated using CSV files.
- No live Oracle JDBC connection is implemented.
- Timestamp-based extraction does not detect physical deletions.
- Concurrent incremental executions are not supported.
- Full transactional recovery across multiple Delta tables
  is not implemented.

## 13. Future Enhancements

- Oracle JDBC connectivity
- Change Data Capture (CDC)
- Durable batch checkpoints
- Automated unit testing
- CI/CD using GitHub Actions
