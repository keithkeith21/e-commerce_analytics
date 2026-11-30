# Brazilian E-commerce Platform: Advanced Data Engineering & Star Schema Warehousing

**By:** Jasfher Pantoja
**Role:** Data Engineer / Database Architect
**Tools:** MySQL (Advanced ETL, Data Modeling, Schema Design)

---

## 1. Project Overview

This project delivers a backend data warehousing solution for a large Brazilian e-commerce dataset (100k+ multi-table retail transactions). I developed a **Data Warehouse** from messy, unstructured "flat" staging files and structured them into a **Star Schema** architecture using SQL ETL pipelines to ensure data integrity and ready-to-query tables.

**Dataset:** [Brazilian E-Commerce Public Dataset by Olist](https://www.kaggle.com/datasets/olistbr/brazilian-ecommerce) (Kaggle)

## Repository Structure

```
e-commerce_analytics/
├── README.md
├── scripting-cleaning-modeling.sql   # SQL script
└── Screenshot 2026-06-24 102352.png  # database diagram (MySQL Workbench)
```

---

## 2. The Problem Statement & "Dirty" Kaggle Data Challenge

The raw Olist dataset from Kaggle presented several data quality and design issues that make reporting inaccurate and query speeds sluggish:

- **Inconsistent Text Formatting & Casing:** IDs contained trailing spaces and random text casing, breaking data integrity during table joins.
- **Geographical Data Anomalies:** Critical cities like São Paulo were formatted inconsistently (e.g., `sao paulo` vs `são paulo`), leading to fragmented regional analysis.
- **Duplicate Review Identifiers:** The `raw_reviews` table contained duplicated `review_id` keys with conflicting entries.
- **Unmanaged Missing Data:** Critical fields contained strings like `'not_defined'` or blank values instead of true database flags.
- **Outlier / Data Quality Issue:** The 3 `not_defined` records also had `payment_value = 0.00`. They represent less than 0.01% of the dataset, and were retained and flagged as data quality issues to preserve the original data.
- **Missing Product Metrics:** 610 product records contained missing values for product name length, description length, and photo quantity. These were transformed to `NULL` during ETL to preserve the original records while keeping numeric data types in the dimensional model.

---

## 3. ETL & Star Schema Warehouse Architecture (MySQL)

I designed and executed an ETL (Extract, Transform, Load) pipeline using MySQL to normalize the data into **1 fact table (`fact_sales`)** and **8 dimension tables**.

### Data Cleaning Implementations

- **String Standardization:** Applied `TRIM(UPPER())` to all primary and foreign keys so that entities match consistently across tables.
- **Deduplication Strategy:** Handled duplicate review entries by aggregating the `raw_reviews` table with `GROUP BY review_id` and `MAX()`, keeping one row per `review_id`.
- **Text Standardization:** Standardized Portuguese geographical names using `CASE WHEN` conditions to unify regional sales boundaries (e.g., merging `'sao paulo'` into `'são paulo'`).
- **Null & Faulty Value Handling:** Used `COALESCE()` and `NULLIF()` to translate empty metrics or strings like `'not_defined'` into readable categories like `'Unknown'`.

### Data Warehouse Structure

| Table | Type |
|---|---|
| `fact_sales` | Fact: sales performance, metrics, and grain identifiers |
| `dim_orders` | Dimension |
| `dim_products` | Dimension |
| `dim_sellers` | Dimension |
| `dim_customers` | Dimension |
| `dim_payments` | Dimension |
| `dim_geolocations` | Dimension |
| `dim_reviews` | Dimension |
| `dim_items` | Dimension |

---

## 4. Analytical Insights (Sample Queries)

Once the schema was built and the data warehouse was populated, I ran analytical queries to extract business metrics directly from the backend.

### Query 1: Top 5 Product Categories by Revenue

*This query aggregates sales volume to find out which categories generate the highest total revenue.*

```sql
SELECT
    p.product_category_name,
    SUM(f.price) AS total_revenue
FROM fact_sales f
JOIN dim_products p ON f.product_id = p.product_id
GROUP BY p.product_category_name
ORDER BY total_revenue DESC
LIMIT 5;
```

### Query 2: Most Preferred Payment Methods

*Analyzing consumer behavior based on how orders are settled.*

```sql
SELECT
    payment_type,
    COUNT(*) AS usage_count,
    SUM(payment_value) AS total_payment_value
FROM dim_payments
GROUP BY payment_type
ORDER BY usage_count DESC;
```

### Query 3: Regional Sales Performance (Top 5 States)

*Identifying which Brazilian states drive the most sales volume.*

```sql
SELECT
    c.customer_state,
    COUNT(f.order_id) AS total_orders,
    SUM(f.price) AS total_sales
FROM fact_sales f
JOIN dim_customers c ON f.customer_id = c.customer_id
GROUP BY c.customer_state
ORDER BY total_sales DESC
LIMIT 5;
```

---

## 5. Database Visual Model

[![E-commerce star schema ERD](Screenshot%202026-06-24%20102352.png)](Screenshot%202026-06-24%20102352.png)

*Click the image to view it in full size.*

---

## 6. Conclusion

By decoupling the messy staging datasets and crafting a strict Star Schema, this project demonstrates how backend data engineering optimizes query performance and ensures data accuracy across sales values, payment distributions, and seller performance metrics. The architecture is ready for integration into business intelligence tools like Power BI or Tableau.
