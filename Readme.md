# Telecom Customer ETL Pipeline

A beginner ETL pipeline project built using Python and Pandas.

## Features
- Extracts telecom customer data from CSV
- Cleans missing and duplicate records
- Standardizes column names
- Creates business transformations
- Categorizes customer usage patterns
- Handles ETL pipeline exceptions
- Saves transformed output data

## Tech Stack
- Python
- Pandas
- Git
- GitHub

## Project Structure

```text
telecom-customer-etl-pipeline/
│
├── data/
│   └── telecom_churn.csv
│
├── output/
│   └── telecom_churn_cleaned.csv
│
├── logs/
│   └── etl_pipeline.log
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

## Future Improvements
- AWS S3 integration
- PostgreSQL loading
- Airflow scheduling
- PySpark transformations
