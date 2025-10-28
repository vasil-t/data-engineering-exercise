# Lufthansa Data Engineering Exercise - Version 1 Documentation

## Environment Setup

**Requirements**
- Operating System: Windows  
- Python: 3.10.11  
- Java: 17 (Temurin / OpenJDK)

**Install Dependencies**
```bash
python -m venv .venv
.venv\Scripts\activate
pip install --upgrade pip
pip install pyspark==3.5.1 delta-spark==3.2.0 jupyter pandas
```

**Launch Jupyter**
```bash
jupyter notebook
```

> All relative paths in the notebooks assume they are run from the `notebooks/` folder.

---

## Solution Design Overview

**Data Flow**
```
RAW CSVs → BRONZE (Delta) → SILVER (Delta) → GOLD (Delta)
```

**Purpose of Each Layer**

| Layer | Purpose | Output |
|--------|----------|---------|
| Bronze | Ingest raw data with minimal changes | Clean Delta tables with raw structure |
| Silver | Transform, clean, and join data | Analytical table (`fact_orders`) |
| Gold | Aggregate and compute KPIs | Final analytics tables and insights |

---

## Bronze Layer (`01_bronze_ingestion.ipynb`)

**Objective**  
The Bronze layer is responsible for reading all raw CSV files and converting them into Delta tables for schema consistency and efficient downstream use.

**Process**
1. Initialize a Spark session with Delta support (`configure_spark_with_delta_pip`).
2. Load all Olist CSVs using `spark.read.csv()` with header and schema inference.
3. Parse timestamps such as `order_purchase_timestamp`.
4. Add partition columns (`year`, `month`, `day`) for the `orders` table.
5. Write data into `delta/bronze/` directories:
   - Orders table partitioned by Y/M/D.
   - Other tables written as-is without partitions.

**Outcome**
- Bronze tables preserve the original schema.  
- Data becomes queryable and ready for transformations.  
- Acts as a stable landing zone before cleaning and enrichment.

---

## Silver Layer (`02_silver_transformation.ipynb`)

**Objective**  
The Silver layer enriches and standardizes data from Bronze into an analytical model that’s easier to aggregate and analyze.

**Transformations Applied**
1. Parse timestamps for consistency.  
2. Create calculated columns:
   - `total_price = price + freight_value`
   - `profit_margin = price - freight_value`
   - `delivery_time_days = datediff(order_delivered_customer_date, order_purchase_timestamp)`
   - `payment_count = SUM(payment_installments)` per order
3. Join relevant tables:
   - Orders, Items, Payments, Customers, Sellers, Products
4. Remove duplicates and handle nulls.
5. Derive new partition columns (`year`, `month`, `day`) from timestamps.
6. Save result as `delta/silver/fact_orders`.

**Outcome**
- A unified fact table `fact_orders` linking orders, customers, products, sellers, and payments.  
- Provides a consistent dataset ready for analytics and KPIs.

---

## Gold Layer (`03_gold_analytics.ipynb`)

**Objective**  
The Gold layer produces final analytical datasets and demonstrates the use of PySpark SQL queries and window functions.

**Steps and Outputs**
1. Load `fact_orders` from Silver.  
2. Create analytical Delta tables:

| Table | Description | Example Usage |
|--------|--------------|----------------|
| `cust_cum_sales` | Running total of sales per customer | Measure customer lifetime value |
| `cat_rolling_delivery` | 3-period rolling average delivery time by product category | Track category-level logistics efficiency |
| `kpi_summary` | Aggregated KPIs by product, seller, and region | Analyze business performance trends |

3. Register tables in Spark SQL for querying.  
4. Execute SQL queries using `spark.sql()` and display results with `.show()` or `.toPandas()`.

**Example Queries**
- Top categories by total sales  
- Sellers ranked by average delivery time  
- Number of orders by customer state  

---

## Bonus Challenge — Reusable Pipeline Class

The file `pipeline_utils.py` implements a reusable `DeltaPipeline` class that standardizes all common ETL operations:

- `load_csv()` and `load_delta()` for data loading  
- `to_timestamp()` and `add_columns()` for cleaning and transformations  
- `running_total()` and `rolling_avg_rows()` for window calculations  
- `save_delta()` for writing partitioned Delta tables  
- `ingest()` for one-step ingestion and transformation  

This makes the pipeline modular and easily reusable across different datasets or new layers.

---

## Validation

Each notebook includes validation steps to ensure data integrity:
- Schema and row count checks (`printSchema()`, `count()`)  
- Timestamp summaries (`min`, `max`, `count`)  
- Sample previews using `.show()`  
- Verification that partition columns exist in all Delta outputs  

---

## Deliverables Summary

| Deliverable | Description |
|--------------|-------------|
| `01_bronze_ingestion.ipynb` | Ingest CSV data into Bronze Delta tables |
| `02_silver_transformation.ipynb` | Transform and enrich data into `fact_orders` |
| `03_gold_analytics.ipynb` | Analytical KPIs, SQL queries, and insights |
| `pipeline_utils.py` | Reusable pipeline class |
| `README.md` | Project documentation |
