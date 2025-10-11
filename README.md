# Data Engineering Pipeline: MongoDB → Snowflake → dbt → Power BI

## Overview
This project demonstrates a modern data engineering pipeline that extracts data from a **NoSQL database (MongoDB)**, moves it into a **cloud data warehouse (Snowflake)** using **Airbyte**, transforms it with **dbt**, and finally visualizes insights in **Power BI**.

The architecture ensures data is efficiently ingested, transformed, and made available for analytics and reporting.

---

## Architecture
Below is the architecture diagram of the pipeline:

![Architecture Diagram](./architecture.png)

---

## Components
1. **MongoDB (Source)**
   - Acts as the primary data source.
   - Stores raw, unstructured, and semi-structured data in JSON-like documents.

2. **Airbyte (Connector)**
   - Open-source data integration tool.
   - Handles extraction from MongoDB and loading into Snowflake.
   - Provides incremental syncs and schema management.

3. **Snowflake (Data Warehouse)**
   - Central storage for raw and transformed data.
   - Provides scalability and compute separation for analytics.
   - Stores both raw ingested data and dbt-transformed models.

4. **dbt (Data Transformation)**
   - Transforms raw Snowflake tables into clean, analytics-ready datasets.
   - Implements modular SQL models, testing, and documentation.
   - Ensures data quality and reproducibility.

5. **Power BI (Visualization)**
   - Consumes transformed data from Snowflake.
   - Provides dashboards and reports for business users.
   - Enables interactive exploration and decision-making.

---

## Workflow
1. **Extract & Load**
   - Airbyte extracts data from MongoDB.
   - Data is loaded into Snowflake in raw form (staging tables).

2. **Transform**
   - dbt models clean, join, and aggregate the raw data.
   - Business logic is applied to create analytics-friendly tables.

3. **Visualize**
   - Power BI connects directly to Snowflake.
   - Dashboards and reports are built on top of dbt models.

---

## Benefits
- **Scalable:** Snowflake’s cloud architecture scales compute and storage independently.
- **Reproducible:** dbt enforces version control and modular SQL transformations.
- **Flexible:** Airbyte supports incremental syncs and schema evolution.
- **Actionable:** Power BI enables end users to interact with data easily.

---

## Setup Instructions
1. **MongoDB**
   - Ensure collections are available and accessible.
   - Create a user with read access.

2. **Airbyte**
   - Configure MongoDB as the source connector.
   - Configure Snowflake as the destination.
   - Set up sync schedules.

3. **Snowflake**
   - Create warehouse, database, and schema for raw and transformed data.
   - Grant access permissions for Airbyte and dbt.

4. **dbt**
   - Configure `profiles.yml` for Snowflake connection.
   - Create and organize dbt models (`staging`, `intermediate`, `marts`).
   - Run `dbt run` and `dbt test` to build and validate models.

5. **Power BI**
   - Connect Power BI to Snowflake using ODBC/DirectQuery.
   - Import dbt models for reporting.
   - Build dashboards.

---

## Folder Structure (Suggested)
```
.
├── airbyte/         # Configs for connectors
├── dbt/             # dbt project (models, tests, docs)
│   ├── models/
│   ├── tests/
│   ├── macros/
│   └── profiles.yml
├── powerbi/         # Power BI report files (.pbix)
└── README.md        # Documentation
```

---

## Future Improvements
- Add CI/CD for dbt transformations.
- Implement monitoring and alerting for Airbyte syncs.
- Use dbt docs for auto-generated data documentation.
- Introduce role-based access control in Power BI.
