# RetailPulse 
### End-to-End Retail Data Engineering & Analytics Platform

RetailPulse is an end-to-end data engineering platform built using **Databricks, PySpark, Delta Lake and Lakeflow Jobs**. It processes retail customer activity data through a scalable Medallion Architecture and transforms raw data into analytics-ready datasets.

The platform integrates batch ingestion, streaming data processing, data quality validation, customer sessionization, dimensional modelling and business intelligence.

---

## Architecture

The project follows the **Medallion Architecture**:

```text
              SOURCE DATA
                   |
          Retailrocket Dataset
                   |
          Incremental Event Data
                   |
                   ▼
          ┌─────────────────┐
          │  BRONZE LAYER   │
          │ Raw Data        │
          │ Batch + Stream  │
          └────────┬────────┘
                   |
                   ▼
          ┌─────────────────┐
          │  SILVER LAYER   │
          │ Data Cleaning   │
          │ Deduplication   │
          │ Sessionization  │
          └────────┬────────┘
                   |
                   ▼
          ┌─────────────────┐
          │   GOLD LAYER    │
          │ Dimensional     │
          │ Modelling       │
          │ Business Metrics│
          └────────┬────────┘
                   |
                   ▼
          Business Analytics
          & Retail Insights
```

---

## ⚙️ Technology Stack

| Technology | Purpose |
|---|---|
| Databricks | Data engineering platform |
| Apache Spark | Distributed data processing |
| PySpark | Data transformations |
| Delta Lake | Reliable data storage |
| Auto Loader | Incremental file ingestion |
| Structured Streaming | Stream processing |
| Lakeflow Jobs | Workflow orchestration |
| Medallion Architecture | Data organization |
| SQL | Analytical queries |

---

## Project Structure

```text
notebooks/
    01_batch_ingestion
    02_streaming_ingestion
    03_data_cleaning
    04_customer_sessionization
    05_logistics_data
    06_gold_dimensional_modeling
    07_dynamic_pricing
    08_conversion_insights
    09_data_quality
    10_pipeline_observability

architecture/
screenshots/
docs/
README.md
```

---

## Pipeline Components

### 1. Data Ingestion
- Ingests retail event data.
- Implements batch ingestion.
- Uses Auto Loader for incremental file ingestion.
- Supports streaming data processing.

### 2. Bronze Layer
- Stores raw ingested data.
- Maintains source-level data.
- Supports batch and streaming ingestion patterns.

### 3. Silver Layer
- Performs data cleaning and standardization.
- Handles duplicate records.
- Implements customer sessionization.
- Processes synthetic logistics data.

### 4. Gold Layer
- Implements dimensional data modelling.
- Creates analytics-ready fact and dimension tables.
- Supports retail business analysis.

Key analytical tables include:
- `gold_fact_sessions`
- `gold_dim_customer`
- `gold_dim_product`
- `gold_conversion`

### 5. Business Intelligence
The platform supports analytical use cases such as:

- Customer behaviour analysis.
- Product performance analysis.
- Dynamic pricing insights.
- Conversion drop-off analysis.
- Retail logistics insights.

### 6. Data Quality & Observability
- Implements data quality assertions.
- Validates processed datasets.
- Provides pipeline execution observability.

---

## Business Use Cases

| Use Case | Business Value |
|---|---|
| Customer Behaviour | Understand customer activity |
| Session Analytics | Analyse customer journeys |
| Dynamic Pricing | Support pricing decisions |
| Conversion Analysis | Identify conversion drop-offs |
| Logistics Analytics | Understand delivery operations |
| Data Quality | Improve data reliability |

---

## Workflow Orchestration

The entire pipeline is orchestrated using **Databricks Lakeflow Jobs**.

The workflow consists of 10 interconnected notebooks organized into a Directed Acyclic Graph (DAG).

Each task executes according to its dependencies, ensuring that data moves through the processing stages in the correct order.

---

## Execution

1. Import the notebooks into a Databricks Workspace.
2. Configure the required data sources.
3. Configure the storage locations and catalogs.
4. Execute the notebooks in dependency order.
5. Configure Lakeflow Jobs using the notebook dependencies.
6. Run the complete DAG.
7. Validate the Bronze, Silver and Gold outputs.

---

## Project Outcomes

- Implemented a complete multi-stage data engineering pipeline.
- Integrated batch and streaming ingestion patterns.
- Applied Medallion Architecture.
- Developed reusable PySpark transformations.
- Implemented dimensional data modelling.
- Integrated data quality and observability.
- Successfully executed the complete Lakeflow Jobs DAG.

---

## Author

**Aryan Singh**

Data Engineering | Databricks | PySpark | AWS | SQL

GitHub: [Your GitHub Profile](https://github.com/Rysin09)

---

## 📄 License

This project is available under the MIT License.
