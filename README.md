# Week 5 - Spark Data Processing Assignment

## Objective

The objective of this assignment is to understand Spark fundamentals and perform data cleaning, transformation, and aggregation operations using PySpark DataFrames.

The assignment covers concepts such as:

* Limitations of traditional MapReduce
* Spark In-Memory Computing
* DataFrame operations
* Data cleaning techniques
* Handling missing values
* Filtering and aggregation
* GroupBy operations and shuffle process
* Schema modification
* Building a complete Spark data processing pipeline

---

## Dataset Overview

The dataset contains transaction-level records with the following attributes:

* user_id
* transaction_date
* region
* product_category
* sale_amount
* status
* city
* age
* subscription
* raw_timestamp
* email
* username
* price
* store_id
* revenue

The dataset was used to demonstrate real-world data engineering operations using Spark.

---

# Data Processing Steps Performed

## 1. Duplicate Removal

Duplicate transaction records were removed based on:

* user_id
* transaction_date

This helps maintain data consistency and avoids repeated transaction entries affecting analysis.

---

## 2. Handling Missing Values

Null values were handled using Spark DataFrame functions.

Examples:

* Replacing missing price values with 0
* Filling missing status values with "Unknown"
* Removing invalid records where important fields like email were missing

This improves data quality before performing analysis.

---

## 3. Filtering Operations

Different filtering conditions were applied:

* Filtering sales data for the West region
* Finding users between age 18-30 with Premium subscriptions
* Removing records with invalid email or username values

These transformations help extract meaningful subsets from large datasets.

---

## 4. Aggregation Operations

Aggregation functions were applied using Spark:

* count()
* sum()
* avg()
* min()
* max()

Examples:

* Calculating average sales by product category
* Counting records per city
* Calculating total revenue per store

---

## 5. GroupBy Operations

The dataset was grouped using columns such as:

* city
* product_category
* store_id

GroupBy operations allow analysis of data at different levels.

---

## 6. Shuffle and Wide Transformation

Operations like groupBy() require Spark to redistribute data across partitions.

This shuffle process allows records with the same key to be processed together but requires network communication, making it a wide transformation.

---

## 7. Schema Modification

The `raw_timestamp` column was converted into Spark TimestampType and renamed to:

`event_time`

This improves consistency and allows time-based analysis.

---

# Final Processing Pipeline

The final Spark pipeline performed:

1. Remove duplicate records
2. Handle missing price values
3. Group data by store_id
4. Calculate total revenue

Pipeline flow:

```
Raw Data
   |
   ↓
Remove Duplicates
   |
   ↓
Handle Null Values
   |
   ↓
Transform Data
   |
   ↓
Aggregate Revenue
   |
   ↓
Final Insights
```

---

# Key Learnings

Through this assignment, the following concepts were implemented:

* Spark DataFrame transformations
* Immutable nature of Spark DataFrames
* Data cleaning techniques
* Handling missing and inconsistent data
* Aggregation and grouping operations
* Understanding Spark execution behavior
* Building an end-to-end data processing workflow

---

# Tools Used

* Python
* PySpark
* Apache Spark
* Jupyter Notebook

---

# Conclusion

This assignment demonstrates how Spark can efficiently process and transform large datasets using distributed computing. Data cleaning and transformation steps were applied before performing analytics to ensure accurate and reliable results.
