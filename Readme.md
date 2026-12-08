# Telecom Customer ETL Pipeline

## Overview
An ETL pipeline project built using Python and Pandas, PostgreSQL, AWS, DOCKER, Apache AIRFLOW.
The pipeline extracts CSV file from local env, cleans, transforms and loads processed data into PostgreSQL and AWS S3. It also orchestrates execution in Apache Airflow in Docker.

## Business problem
- Telecom companies need reliable customer data to analyse customer behaviour, data usage, churn patterns, etc.
- Raw customer data may have missing values, duplicated records, records mismatch, inconsistent/incomplete records that can impact analytical reports and metrics accuracy.
- Since manual data cleaning with multiple transformations are time-consuming and unreliable, we need to have a structured and automated ETL pipeline that can clean, transform, enrich data quality and load customer data into a centralised database.
- At the end, the pipeline enables downstream analytics, clean data flow and data-drives business decisions.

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

<img width="1536" height="1024" alt="ChatGPT Image May 31, 2026, 10_54_44 PM" src="https://github.com/user-attachments/assets/60398ee8-9bff-4642-8da4-c9e507fae878" />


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


## Screenshots

### Program folders:

<img width="738" height="446" alt="vs1" src="https://github.com/user-attachments/assets/bca8d1d3-39f0-4aab-944a-75336ba1195c" />


### PostgreSQL database:

<img width="661" height="282" alt="pg 1" src="https://github.com/user-attachments/assets/18f2058c-0f37-4961-ae75-1c0d38fe009e" />


### PostgreSQL table:

<img width="783" height="479" alt="pg 2" src="https://github.com/user-attachments/assets/2f34af0c-bd9b-48ee-8da0-5e1a20beef61" />


### AWS IAM:

<img width="959" height="394" alt="aws_iam" src="https://github.com/user-attachments/assets/d594f5c4-89ab-4184-b3e9-c101e1be3fc1" />


### AWS Bucket:

<img width="959" height="209" alt="aws1" src="https://github.com/user-attachments/assets/e655b199-eaf0-4cb8-b4fd-f89599ba5b95" />


### AWS file upload:

<img width="955" height="294" alt="aws2" src="https://github.com/user-attachments/assets/f5442a10-9d4f-4b9d-a23a-e495e1c60ffe" />


### Docker initialisation:

<img width="941" height="319" alt="docker1" src="https://github.com/user-attachments/assets/99e0a74e-5b8f-489f-a418-2da3d98631a5" />


### ETL orchestration in Airflow:

<img width="1907" height="963" alt="airflow" src="https://github.com/user-attachments/assets/50b317ed-94b6-4a46-a823-10b61aa65b1c" />
(Note: The latest run was failed due to system log off)

## Future Improvements
- Refined data quality validation
- Incremental loading
- Spark migration
- Data Skew handling
- AWS Glue integration
- AWS Lambda integration



