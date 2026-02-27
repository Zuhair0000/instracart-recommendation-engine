# 🛒 Instacart Next-Purchase Recommendation Engine

A high-performance Big Data pipeline and recommendation engine built on the Instacart Market Basket Analysis dataset. This project processes over **32 million relational records** to mathematically predict exactly which groceries a user will add to their next cart.

By utilizing modern columnar storage and Rust-backed data processing, this pipeline bypasses traditional Pandas memory bottlenecks, allowing massive multi-table SQL-style joins and feature engineering to execute in milliseconds locally on standard consumer silicon (e.g., Apple M-series).

## 🚀 Key Engineering Achievements

* **Relational Big Data Processing:** Ingested and mapped a normalized database spanning multiple tables (`orders`, `products`, `order_products__prior`) containing over 32 million rows.
* **Parquet Serialization:** Converted raw, unoptimized CSVs into compressed `.parquet` columnar formats, drastically reducing disk footprint and enabling zero-copy memory reads.
* **Microsecond Joins:** Engineered massive multi-table left joins using **Polars** and Lazy Evaluation, connecting user profiles to product catalogs in under 0.5 seconds.
* **Probabilistic Feature Engineering:** Built a User-Product Interaction Matrix from scratch, squashing millions of historical logs into actionable features: `user_total_orders`, `times_bought`, and `purchase_probability`.
* **The "Oracle" Test:** Validated the mathematical engine against a temporally split "future" dataset (`order_products__train`), successfully predicting 3 out of the top 5 items for test users before applying any deep learning.

## 🛠️ Tech Stack

* **Data Engineering & Processing:** Polars, PyArrow (Parquet format)
* **Language:** Python 3.x
* **Environment:** Jupyter Notebooks, Virtual Environments

## 🧠 The Architecture Pipeline

1. **Ingestion & Compression:** Raw relational CSV files are streamed and converted directly to Parquet to prevent out-of-memory (OOM) crashes.
2. **Lazy Relational Mapping:** Polars builds an optimized query plan to join the bridge table (`order_products`) with dimensional tables (`products`, `orders`) without eagerly loading the 32M rows into RAM.
3. **Matrix Generation:** The pipeline groups the history by `user_id` and `product_id` to calculate the exact historical purchase frequency for every unique user-item combination.
4. **Validation:** The engine's top-probability predictions are cross-referenced with the user's actual chronological next order to verify business logic and recommendation accuracy.
