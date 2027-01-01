---
title: 48-Hour PySpark Interview Crash Course
description: A focused checklist of the highest-signal PySpark interview questions across Fundamentals, Intermediate, Advanced, and Senior Dev tiers.
---

# 48-Hour PySpark Interview Crash Course

> Short on time? This focused checklist selects **30 highest-signal Q&A guides** from the full [229-guide repository](./README.md) so you can revise architecture, joins, tuning, skew, OOM debugging, Structured Streaming, and Delta Lake in one weekend.

> **Tip:** **Fork this repository** to keep your own personal checklist copy and check off topics as you go — or **star it** so it's easy to find right before your next interview.

---

## Block 1 — Architecture & Core Mechanics (Hours 0–8)

Master the execution model before touching optimizations.

- [ ] [1.1.1 What is the role of the Spark Driver?](./1.%20Fundamentals/1.1%20Spark%20Architecture%20Basics/1.1.1%20What%20is%20the%20role%20of%20the%20Spark%20Driver.md)
- [ ] [1.1.4 What is a DAG (Directed Acyclic Graph) in Spark?](./1.%20Fundamentals/1.1%20Spark%20Architecture%20Basics/1.1.4%20What%20is%20a%20DAG%20%28Directed%20Acyclic%20Graph%29%20in%20Spark.md)
- [ ] [1.1.5 Explain the difference between a Job, a Stage, and a Task.](./1.%20Fundamentals/1.1%20Spark%20Architecture%20Basics/1.1.5%20Explain%20the%20difference%20between%20a%20Job%2C%20a%20Stage%2C%20and%20a%20Task..md)
- [ ] [1.1.7 What is the difference between client mode and cluster mode?](./1.%20Fundamentals/1.1%20Spark%20Architecture%20Basics/1.1.7%20What%20is%20the%20difference%20between%20client%20mode%20and%20cluster%20mode.md)
- [ ] [1.2.1 What is an RDD and what are its key features?](./1.%20Fundamentals/1.2%20RDD%20Vs%20DataFrame%20Vs%20Dataset/1.2.1%20What%20is%20an%20RDD%20and%20what%20are%20its%20key%20features.md)
- [ ] [1.3.1 What is Lazy Evaluation in PySpark?](./1.%20Fundamentals/1.3%20Lazy%20Evaluation%20And%20Lineage/1.3.1%20What%20is%20Lazy%20Evaluation%20in%20PySpark.md)
- [ ] [1.3.2 Why does Spark use Lazy Evaluation? How does it optimize performance?](./1.%20Fundamentals/1.3%20Lazy%20Evaluation%20And%20Lineage/1.3.2%20Why%20does%20Spark%20use%20Lazy%20Evaluation%20How%20does%20it%20optimize%20performance.md)

## Block 2 — Transformations, Joins & Windows (Hours 8–20)

Cover the coding and SQL-style questions asked in nearly every PySpark screen.

- [ ] [1.6.1 How do you drop rows that contain any null values?](./1.%20Fundamentals/1.6%20Handling%20Nulls%20And%20Missing%20Data/1.6.1%20How%20do%20you%20drop%20rows%20that%20contain%20any%20null%20values.md)
- [ ] [2.1.1 List the different types of joins available in PySpark.](./2.%20Intermediate/2.1%20Joins%20And%20Join%20Types/2.1.1%20List%20the%20different%20types%20of%20joins%20available%20in%20PySpark..md)
- [ ] [2.1.2 What is a Left Semi Join and when would you use it?](./2.%20Intermediate/2.1%20Joins%20And%20Join%20Types/2.1.2%20What%20is%20a%20Left%20Semi%20Join%20and%20when%20would%20you%20use%20it.md)
- [ ] [2.2.1 What is a Window Function in PySpark?](./2.%20Intermediate/2.2%20Window%20Functions/2.2.1%20What%20is%20a%20Window%20Function%20in%20PySpark.md)
- [ ] [2.2.2 Explain the difference between row_number(), rank(), and dense_rank().](./2.%20Intermediate/2.2%20Window%20Functions/2.2.2%20Explain%20the%20difference%20between%20row_number%28%29%2C%20rank%28%29%2C%20and%20dense_rank%28%29..md)
- [ ] [2.3.1 What are ArrayType, MapType, and StructType?](./2.%20Intermediate/2.3%20Complex%20Data%20Types/2.3.1%20What%20are%20ArrayType%2C%20MapType%2C%20and%20StructType.md)
- [ ] [2.7.1 What is a UDF (User Defined Function)?](./2.%20Intermediate/2.7%20User%20Defined%20Functions%20UDFs/2.7.1%20What%20is%20a%20UDF%20%28User%20Defined%20Function%29.md)
- [ ] [2.9.1 What is the difference between row-based and columnar formats?](./2.%20Intermediate/2.9%20File%20Formats%20And%20Compression/2.9.1%20What%20is%20the%20difference%20between%20row-based%20and%20columnar%20formats.md)

## Block 3 — Performance Tuning & Internals (Hours 20–34)

The make-or-break round for mid-level and senior data engineers.

- [ ] [3.1.1 What is the difference between repartition() and coalesce()?](./3.%20Advanced/3.1%20Partitioning%20And%20Bucketing/3.1.1%20What%20is%20the%20difference%20between%20repartition%28%29%20and%20coalesce%28%29.md)
- [ ] [3.2.1 What is a Shuffle in Spark and why is it an expensive operation?](./3.%20Advanced/3.2%20Shuffling%20And%20Data%20Exchange/3.2.1%20What%20is%20a%20Shuffle%20in%20Spark%20and%20why%20is%20it%20an%20expensive%20operation.md)
- [ ] [3.3.1 What is a Broadcast Hash Join and when should you use it?](./3.%20Advanced/3.3%20Join%20Strategies/3.3.1%20What%20is%20a%20Broadcast%20Hash%20Join%20and%20when%20should%20you%20use%20it.md)
- [ ] [3.4.1 What is the difference between cache() and persist()?](./3.%20Advanced/3.4%20Caching%20And%20Persistence/3.4.1%20What%20is%20the%20difference%20between%20cache%28%29%20and%20persist%28%29.md)
- [ ] [3.5.1 What Is Data Skewness And How Does It Impact Spark Job Performance](./3.%20Advanced/3.5%20Handling%20Data%20Skewness/3.5.1%20What%20is%20Data%20Skewness%20and%20how%20does%20it%20impact%20Spark%20job%20performance.md)
- [ ] [3.6.1 What is the Catalyst Optimizer and what are its main phases?](./3.%20Advanced/3.6%20Spark%20SQL%20Engine/3.6.1%20What%20is%20the%20Catalyst%20Optimizer%20and%20what%20are%20its%20main%20phases.md)
- [ ] [3.7.1 What is Adaptive Query Execution (AQE) introduced in Spark 3.0?](./3.%20Advanced/3.7%20Adaptive%20Query%20Execution%20AQE/3.7.1%20What%20is%20Adaptive%20Query%20Execution%20%28AQE%29%20introduced%20in%20Spark%203.0.md)
- [ ] [3.9.1 What is Apache Arrow and how does it relate to PySpark?](./3.%20Advanced/3.9%20Vectorized%20UDFs%20And%20Pandas%20UDFs/3.9.1%20What%20is%20Apache%20Arrow%20and%20how%20does%20it%20relate%20to%20PySpark.md)

## Block 4 — Production, Streaming & Senior Design (Hours 34–48)

Debug real outages, reason about memory, and design reliable lakehouse pipelines.

- [ ] [4.1.1 Describe the Spark Executor Memory architecture.](./4.%20Senior%20Dev/4.1%20Memory%20Management%20And%20OOM%20Errors/4.1.1%20Describe%20the%20Spark%20Executor%20Memory%20architecture..md)
- [ ] [4.1.2 What is the Unified Memory Manager in Spark?](./4.%20Senior%20Dev/4.1%20Memory%20Management%20And%20OOM%20Errors/4.1.2%20What%20is%20the%20Unified%20Memory%20Manager%20in%20Spark.md)
- [ ] [4.2.1 What are the most important tabs in the Spark UI for performance debugging?](./4.%20Senior%20Dev/4.2%20Spark%20UI%20And%20Log%20Analysis/4.2.1%20What%20are%20the%20most%20important%20tabs%20in%20the%20Spark%20UI%20for%20performance%20debugging.md)
- [ ] [4.3.1 What is the difference between Spark Streaming and Structured Streaming?](./4.%20Senior%20Dev/4.3%20Structured%20Streaming/4.3.1%20What%20is%20the%20difference%20between%20Spark%20Streaming%20and%20Structured%20Streaming.md)
- [ ] [4.4.1 What is Delta Lake and how does it bring ACID transactions to Spark?](./4.%20Senior%20Dev/4.4%20Delta%20Lake%20And%20Lakehouse%20Architecture/4.4.1%20What%20is%20Delta%20Lake%20and%20how%20does%20it%20bring%20ACID%20transactions%20to%20Spark.md)
- [ ] [4.6.1 How do you write unit tests for PySpark data transformations using pytest?](./4.%20Senior%20Dev/4.6%20Unit%20Testing%20In%20PySpark/4.6.1%20How%20do%20you%20write%20unit%20tests%20for%20PySpark%20data%20transformations%20using%20pytest.md)
- [ ] [4.7.1 How do you identify zombie or idle Spark clusters in the cloud?](./4.%20Senior%20Dev/4.7%20Cost%20Optimization%20And%20FinOps/4.7.1%20How%20do%20you%20identify%20zombie%20or%20idle%20Spark%20clusters%20in%20the%20cloud.md)

---

## Going Deeper

- Browse all **229 Q&A guides** in the [Complete Guide Index](./README.md#complete-guide-index).
- Use the interactive search and dark mode on the [Live VitePress Wiki](https://balasubramanian-pg.github.io/PySpark-Interview-Prep/).
- Found a gap or want to add a Spark 4.x / Iceberg / Databricks nuance? Check [`CONTRIBUTING.md`](./CONTRIBUTING.md) and our [`good first issue`](https://github.com/Balasubramanian-pg/PySpark-Interview-Prep/labels/good%20first%20issue) list.
