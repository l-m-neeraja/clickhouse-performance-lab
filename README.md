# ClickHouse vs DuckDB Performance Optimization Project

## 1. Project Objective

The goal of this project is to design, benchmark, and optimize a large-scale analytical data warehouse using ClickHouse and DuckDB. The project focuses on identifying performance bottlenecks in analytical workloads and applying data modeling techniques such as partitioning, sorting keys, and materialized views to reduce query latency.

This project emphasizes performance engineering over simple query writing, demonstrating how architectural decisions impact query execution time, resource usage, and data freshness.

## 2. Dataset Description

The dataset used is the NYC Yellow Taxi Trips dataset, consisting of approximately 9.3 million records covering January to March 2023. The data is stored in Parquet format and includes trip timestamps, passenger counts, trip distances, fare amounts, and payment types.

Some records contain out-of-range timestamps, which were intentionally handled at the query level to simulate real-world, imperfect data.

## 3. Project Architecture & Setup

- ClickHouse was deployed locally using Docker.
- DuckDB was used as an embedded analytical database.
- Python scripts were used for ingestion, benchmarking, and validation.
- Data was ingested from Parquet files into both systems using idempotent workflows.

The project structure separates SQL logic, ingestion scripts, benchmarking scripts, and configuration files for clarity and reproducibility.

## 4. Baseline Performance Analysis

A set of four analytical queries was designed to represent typical BI workloads, including aggregations, group-bys, and window functions.

Baseline benchmarks were executed against unoptimized tables in both ClickHouse and DuckDB. These results served as a control group to evaluate the impact of subsequent optimizations.

## 5. ClickHouse Optimization Strategy

Based on observed query patterns, the ClickHouse schema was redesigned with the following optimizations:

- Partitioning by month (`toYYYYMM(tpep_pickup_datetime)`) to enable partition pruning for time-based filters.
- Sorting by pickup timestamp and payment type to improve data locality for filtering and aggregation.
- A materialized view was created to pre-aggregate monthly revenue, targeting the most expensive aggregation query.

Historical data was explicitly backfilled into the materialized view, as ClickHouse materialized views only capture data inserted after creation.

## 6. Benchmark Results & Analysis

Benchmarking showed that optimizations significantly reduced latency for targeted workloads.

The monthly revenue query benefited the most from the materialized view, achieving approximately a 44% reduction in execution time. Other aggregation queries showed smaller improvements, while window function performance remained largely unchanged.

This outcome highlights that not all queries benefit equally from partitioning and sorting, and that window functions often require different optimization strategies.

## 7. Materialized View Validation

To ensure correctness, results from the materialized view were compared against the equivalent aggregation query on the optimized base table.

Due to floating-point aggregation behavior and the use of SummingMergeTree, validation was performed using tolerance-based comparison rather than strict equality. All results matched within an acceptable numeric tolerance, confirming data correctness.

## 8. Key Learnings & Trade-offs

- Partitioning and sorting keys significantly improve performance for time-filtered analytical queries.
- Materialized views are highly effective for reducing latency in dashboard-style aggregations.
- Floating-point aggregations require tolerance-based validation.
- Not all workloads benefit equally from traditional optimizations; window functions remain expensive and may require query redesign or pre-aggregation.

## 9. How to Run This Project

1. Start ClickHouse using Docker Compose.
2. Install Python dependencies from `requirements.txt`.
3. Run ingestion scripts for ClickHouse and DuckDB.
4. Execute baseline benchmarking.
5. Apply ClickHouse optimizations.
6. Run optimized benchmarks.
7. Validate materialized view correctness.

All steps are automated via scripts and can be re-run safely.
