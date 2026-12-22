# synthea-healthcare-analytics-platform
Data engineering and analytics platform focused on the healthcare domain, leveraging Synthea synthetic patient data, Python, Snowflake, and dbt to analyze synthetic cancer diagnosis, treatment, and clinical outcomes.

## Directory Structure

```text
synthea-healthcare-analytics-platform/
├── .github/
│   └── workflows/
├── tools/
│   └── synthea/
│       └── synthea-with-dependencies.jar
├── config/
│   └── synthea.properties
├── data/
│   ├── raw/
│   │   └── synthea/
│   │       └── csv/
│   └── simulated/
├── terraform/
│   ├── environment/
│   │   └── prod/
│   │       └── us-east-2/
│   │           └── terraform.auto.tfvars
│   ├── global/
│   │   └── global.tfvars.example
│   ├── infra/
│   │   ├── main.tf
│   │   ├── outputs.tf
│   │   ├── variables.tf
│   │   ├── providers.tf
│   │   └── backend.tf
│   └── modules/
│       ├── s3/
│       ├── iam/
│       ├── snowflake/
│       └── snowflake-integration/
├── sql/
│   ├── migrations/
│   └── ingestion/
├── dbt/
│   ├── dbt_project.yml
│   ├── models/
│   │   ├── staging/
│   │   ├── intermediate/
│   │   └── marts/
│   │       └── oncology/
│   ├── macros/
│   └── tests/
├── src/
│   ├── synthea_healthcare_analytics_platform/
│   ├── simulation/
│   │   └── encounter_replay.py
│   ├── ingestion/
│   └── analytics/
├── notebooks/
├── tests/
├── .gitignore
├── .python-version
├── pyproject.toml
├── uv.lock
└── README.md
```