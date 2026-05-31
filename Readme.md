# Telecom Customer ETL Pipeline

## Overview
An ETL pipeline project built using Python and Pandas, PostgreSQL, AWS, DOCKER, Apache AIRFLOW.
The pipeline extracts CSV file from local env, cleans, transforms and loads processed data into PostgreSQL and AWS S3. It also orchestrates execution in Apache Airflow in Docker.


## Features
- Extracts telecom customer data from CSV
- Cleans missing and duplicate records
- Standardizes column names
- Creates business transformations - remove null values, drops duplicates
- Categorizes customer usage patterns
- Handles ETL pipeline exceptions
- Saves transformed output data
- Integrates with PostgreSQL for analytics.
- Integrates with AWS S3 for cloud storage using AWS CLI.
- Orchestrates execution by scheduling daily run using Apache Airflow deployed in Docker.

## Tech Stack
- Python
- Pandas
- PostgreSQL
- SQLAlchemy
- boto3
- AWS S3, CLI, IAM
- Docker
- Apache Airflow
- Git
- GitHub

## Architecture
(to be updated)

## Project Structure

```text
telecom-customer-etl-pipeline/
│
├── data/
│   └── telecom_churn.csv
│
├── output/
│   └── processed_telecom_churn.csv
│
├── logs/
│   └── pipeline.log
│
├── scripts/
│   ├── etl_pipeline.py
│   ├── config.py
│   └── aws_config.py
│
├── airflow/
│   ├── dags/
│   │   └── telecom_etl_dag.py
│   ├── logs/
│   └── docker-compose.yaml
│
├── .env
├── .gitignore
├── requirements.txt
└── README.md
```
## Key Features
- Modular ETL design
- Dynamic configuration management
- Exception handling
- Runtime tracking
- Logging
- PostgreSQL integration
- AWS S3 integration
- DAG operation
- Airflow orchestration
- Docker deployment
- Git version controls

## Future Improvements
- Refined data quality validation
- Incremental loading
- Spark migration
- Data Skew handling
- AWS Glue integration
- AWS Lambda integration

## Screenshots
