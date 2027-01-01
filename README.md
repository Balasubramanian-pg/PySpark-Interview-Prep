# PySpark Interview Prep — 229 Curated Q&A Guides, Architecture Diagrams & Interactive Wiki

[![GitHub stars](https://img.shields.io/github/stars/Balasubramanian-pg/PySpark-Interview-Prep?style=flat-square)](https://github.com/Balasubramanian-pg/PySpark-Interview-Prep/stargazers) [![GitHub forks](https://img.shields.io/github/forks/Balasubramanian-pg/PySpark-Interview-Prep?style=flat-square)](https://github.com/Balasubramanian-pg/PySpark-Interview-Prep/network/members) [![Last commit](https://img.shields.io/github/last-commit/Balasubramanian-pg/PySpark-Interview-Prep?style=flat-square)](https://github.com/Balasubramanian-pg/PySpark-Interview-Prep/commits/main) [![Guides](https://img.shields.io/badge/Q%26A%20Guides-229-blue?style=flat-square)](#complete-guide-index) [![Crash Course](https://img.shields.io/badge/48h%20Crash%20Course-30%20Must--Knows-orange?style=flat-square)](./crash-course.md) [![Live Wiki](https://img.shields.io/badge/Live%20Wiki-GitHub%20Pages-success?style=flat-square)](https://balasubramanian-pg.github.io/PySpark-Interview-Prep/) [![License: MIT](https://img.shields.io/badge/License-MIT-yellow?style=flat-square)](https://github.com/Balasubramanian-pg/PySpark-Interview-Prep/blob/main/LICENSE) [![PRs Welcome](https://img.shields.io/badge/PRs-welcome-brightgreen?style=flat-square)](./CONTRIBUTING.md)

> An open-source, structured PySpark interview preparation repository and interactive VitePress wiki featuring **229 curated Q&A guides** across **36 topic modules** and **4 skill levels** (Fundamentals, Intermediate, Advanced, and Senior Dev). Designed for data engineers, analytics engineers, and Apache Spark practitioners preparing for technical interviews covering Spark internals, Catalyst/Tungsten, AQE, data skew, OOM debugging, Structured Streaming, Delta Lake, FinOps, and governance.

> **Preparing for an interview soon?** Start with the [**48-Hour PySpark Interview Crash Course**](./crash-course.md) (30 highest-signal questions). **Star** this repo to bookmark it, or **fork** it to track your own study checklist!

<p align="center">
  <img width="1024" height="1536" alt="PySpark Interview Prep roadmap cover" src="https://github.com/user-attachments/assets/3367056f-e316-4ed1-b899-10989373ecea" />
</p>

## Quick Navigation

- [Interactive Live Wiki](#interactive-live-wiki)
- [48-Hour Crash Course](./crash-course.md)
- [Repository Structure](#repository-structure)
- [Learning Path by Role](#learning-path-by-role)
- [Complete Guide Index](#complete-guide-index)
  - [1. Fundamentals (60 guides)](#1-fundamentals-60-guides)
  - [2. Intermediate (67 guides)](#2-intermediate-67-guides)
  - [3. Advanced (56 guides)](#3-advanced-56-guides)
  - [4. Senior Dev (46 guides)](#4-senior-dev-46-guides)
- [Frequently Asked Questions (FAQ)](#frequently-asked-questions-faq)
- [How to Cite This Repository](#how-to-cite-this-repository)
- [Contributing](#contributing)
- [License & Security](#license--security)

## Interactive Live Wiki

Browse all guides with unified sidebar navigation, full-text search, dark mode, and rendered Mermaid architecture diagrams at the hosted site:

- **Live Site:** [https://balasubramanian-pg.github.io/PySpark-Interview-Prep/](https://balasubramanian-pg.github.io/PySpark-Interview-Prep/)
- **48-Hour Crash Course:** [`crash-course.md`](./crash-course.md) (checklist of the 30 must-know guides)
- **LLM Index:** [`llms.txt`](./llms.txt) (also hosted at [`/llms.txt`](https://balasubramanian-pg.github.io/PySpark-Interview-Prep/llms.txt))
- **Sitemap:** [`sitemap.xml`](https://balasubramanian-pg.github.io/PySpark-Interview-Prep/sitemap.xml)

To run the VitePress wiki locally:

```bash
git clone https://github.com/Balasubramanian-pg/PySpark-Interview-Prep.git
cd PySpark-Interview-Prep
npm install
npm run docs:dev
```

## Repository Structure

The repository contains **268 total Markdown files**: **229 Q&A guides**, **36 module overview READMEs**, plus root documentation (`README.md`, `index.md`, and [`SECURITY.md`](./SECURITY.md)).

| Level / Module | Modules | Q&A Guides | Key Topics Covered |
| :--- | :---: | :---: | :--- |
| [**1. Fundamentals**](https://github.com/Balasubramanian-pg/PySpark-Interview-Prep/tree/main/1.%20Fundamentals) | 8 | 60 | Spark Driver, Executors, Cluster Manager, RDD vs DataFrame vs Dataset, lazy evaluation, lineage, reads/writes, select/filter, nulls, aggregations, and SparkSession. |
| [**2. Intermediate**](https://github.com/Balasubramanian-pg/PySpark-Interview-Prep/tree/main/2.%20Intermediate) | 10 | 67 | Joins, window functions, complex nested types, date/time, regex & strings, pivoting, UDFs, data quality validation, file formats (Parquet/ORC/Avro), and set operations. |
| [**3. Advanced**](https://github.com/Balasubramanian-pg/PySpark-Interview-Prep/tree/main/3.%20Advanced) | 10 | 56 | Partitioning & bucketing, shuffling, join strategies (BHJ/SMJ/SHJ), caching & persistence, data skew mitigation, Catalyst & Tungsten, AQE, broadcast/accumulators, and Pandas UDFs. |
| [**4. Senior Dev**](https://github.com/Balasubramanian-pg/PySpark-Interview-Prep/tree/main/4.%20Senior%20Dev) | 8 | 46 | JVM on-heap/off-heap memory & OOMs, Spark UI & log analysis, Structured Streaming, Delta Lake & Lakehouse, cluster sizing & dynamic allocation, unit testing, FinOps, and security. |
| **Total** | **36** | **229** | End-to-end PySpark & Apache Spark interview preparation |

## Learning Path by Role

| Target Role | Recommended Path | Focus Modules |
| :--- | :--- | :--- |
| **Junior Data Engineer / New Grad** | Start with **1. Fundamentals** → core **2. Intermediate** | [1.1 Spark Architecture](https://github.com/Balasubramanian-pg/PySpark-Interview-Prep/tree/main/1.%20Fundamentals/1.1%20Spark%20Architecture%20Basics), [1.2 RDD vs DataFrame](https://github.com/Balasubramanian-pg/PySpark-Interview-Prep/tree/main/1.%20Fundamentals/1.2%20RDD%20Vs%20DataFrame%20Vs%20Dataset), [1.3 Lazy Evaluation](https://github.com/Balasubramanian-pg/PySpark-Interview-Prep/tree/main/1.%20Fundamentals/1.3%20Lazy%20Evaluation%20And%20Lineage), [2.1 Joins](https://github.com/Balasubramanian-pg/PySpark-Interview-Prep/tree/main/2.%20Intermediate/2.1%20Joins%20And%20Join%20Types), [2.2 Window Functions](https://github.com/Balasubramanian-pg/PySpark-Interview-Prep/tree/main/2.%20Intermediate/2.2%20Window%20Functions) |
| **Data Engineer (2–4 Years)** | Focus on **2. Intermediate** → **3. Advanced** | [2.3 Complex Data Types](https://github.com/Balasubramanian-pg/PySpark-Interview-Prep/tree/main/2.%20Intermediate/2.3%20Complex%20Data%20Types), [2.9 File Formats](https://github.com/Balasubramanian-pg/PySpark-Interview-Prep/tree/main/2.%20Intermediate/2.9%20File%20Formats%20And%20Compression), [3.1 Partitioning & Bucketing](https://github.com/Balasubramanian-pg/PySpark-Interview-Prep/tree/main/3.%20Advanced/3.1%20Partitioning%20And%20Bucketing), [3.3 Join Strategies](https://github.com/Balasubramanian-pg/PySpark-Interview-Prep/tree/main/3.%20Advanced/3.3%20Join%20Strategies), [3.5 Data Skew](https://github.com/Balasubramanian-pg/PySpark-Interview-Prep/tree/main/3.%20Advanced/3.5%20Handling%20Data%20Skewness), [3.7 AQE](https://github.com/Balasubramanian-pg/PySpark-Interview-Prep/tree/main/3.%20Advanced/3.7%20Adaptive%20Query%20Execution%20AQE) |
| **Senior / Staff Data Engineer** | Deep-dive into **3. Advanced** → **4. Senior Dev** | [3.6 Spark SQL Engine](https://github.com/Balasubramanian-pg/PySpark-Interview-Prep/tree/main/3.%20Advanced/3.6%20Spark%20SQL%20Engine), [4.1 Memory & OOMs](https://github.com/Balasubramanian-pg/PySpark-Interview-Prep/tree/main/4.%20Senior%20Dev/4.1%20Memory%20Management%20And%20OOM%20Errors), [4.2 Spark UI & Logs](https://github.com/Balasubramanian-pg/PySpark-Interview-Prep/tree/main/4.%20Senior%20Dev/4.2%20Spark%20UI%20And%20Log%20Analysis), [4.3 Structured Streaming](https://github.com/Balasubramanian-pg/PySpark-Interview-Prep/tree/main/4.%20Senior%20Dev/4.3%20Structured%20Streaming), [4.4 Delta Lake](https://github.com/Balasubramanian-pg/PySpark-Interview-Prep/tree/main/4.%20Senior%20Dev/4.4%20Delta%20Lake%20And%20Lakehouse%20Architecture), [4.7 FinOps](https://github.com/Balasubramanian-pg/PySpark-Interview-Prep/tree/main/4.%20Senior%20Dev/4.7%20Cost%20Optimization%20And%20FinOps) |
| **Analytics / ML Engineer & Interviewers** | Cherry-pick optimization, testing, and governance guides | [2.7 UDFs](https://github.com/Balasubramanian-pg/PySpark-Interview-Prep/tree/main/2.%20Intermediate/2.7%20User%20Defined%20Functions%20UDFs), [2.8 Data Quality](https://github.com/Balasubramanian-pg/PySpark-Interview-Prep/tree/main/2.%20Intermediate/2.8%20Data%20Quality%20And%20Validation), [3.9 Pandas UDFs](https://github.com/Balasubramanian-pg/PySpark-Interview-Prep/tree/main/3.%20Advanced/3.9%20Vectorized%20UDFs%20And%20Pandas%20UDFs), [4.6 Unit Testing](https://github.com/Balasubramanian-pg/PySpark-Interview-Prep/tree/main/4.%20Senior%20Dev/4.6%20Unit%20Testing%20In%20PySpark), [4.8 Security & Governance](https://github.com/Balasubramanian-pg/PySpark-Interview-Prep/tree/main/4.%20Senior%20Dev/4.8%20Security%20And%20Governance) |

## Complete Guide Index

### 1. Fundamentals (60 guides)

<details>
<summary><strong>1.1 Spark Architecture Basics</strong> (9 guides) — <a href="./1.%20Fundamentals/1.1%20Spark%20Architecture%20Basics/Readme.md">Module Overview</a></summary>

- [1.1.1 What is the role of the Spark Driver?](./1.%20Fundamentals/1.1%20Spark%20Architecture%20Basics/1.1.1%20What%20is%20the%20role%20of%20the%20Spark%20Driver.md)
- [1.1.2 Explain the purpose of the Cluster Manager.](./1.%20Fundamentals/1.1%20Spark%20Architecture%20Basics/1.1.2%20Explain%20the%20purpose%20of%20the%20Cluster%20Manager..md)
- [1.1.3 What are Executors and how do they execute tasks?](./1.%20Fundamentals/1.1%20Spark%20Architecture%20Basics/1.1.3%20What%20are%20Executors%20and%20how%20do%20they%20execute%20tasks.md)
- [1.1.4 What is a DAG (Directed Acyclic Graph) in Spark?](./1.%20Fundamentals/1.1%20Spark%20Architecture%20Basics/1.1.4%20What%20is%20a%20DAG%20%28Directed%20Acyclic%20Graph%29%20in%20Spark.md)
- [1.1.5 Explain the difference between a Job, a Stage, and a Task.](./1.%20Fundamentals/1.1%20Spark%20Architecture%20Basics/1.1.5%20Explain%20the%20difference%20between%20a%20Job%2C%20a%20Stage%2C%20and%20a%20Task..md)
- [1.1.6 How does Spark handle node failures during execution?](./1.%20Fundamentals/1.1%20Spark%20Architecture%20Basics/1.1.6%20How%20does%20Spark%20handle%20node%20failures%20during%20execution.md)
- [1.1.7 What is the difference between client mode and cluster mode?](./1.%20Fundamentals/1.1%20Spark%20Architecture%20Basics/1.1.7%20What%20is%20the%20difference%20between%20client%20mode%20and%20cluster%20mode.md)
- [1.1.8 How does the Driver communicate with the Executors?](./1.%20Fundamentals/1.1%20Spark%20Architecture%20Basics/1.1.8%20How%20does%20the%20Driver%20communicate%20with%20the%20Executors.md)
- [1.1.9 What is the role of the SparkContext?](./1.%20Fundamentals/1.1%20Spark%20Architecture%20Basics/1.1.9%20What%20is%20the%20role%20of%20the%20SparkContext.md)

</details>

<details>
<summary><strong>1.2 RDD Vs DataFrame Vs Dataset</strong> (8 guides) — <a href="./1.%20Fundamentals/1.2%20RDD%20Vs%20DataFrame%20Vs%20Dataset/Readme.md">Module Overview</a></summary>

- [1.2.1 What is an RDD and what are its key features?](./1.%20Fundamentals/1.2%20RDD%20Vs%20DataFrame%20Vs%20Dataset/1.2.1%20What%20is%20an%20RDD%20and%20what%20are%20its%20key%20features.md)
- [1.2.2 Why is DataFrame preferred over RDDs in PySpark?](./1.%20Fundamentals/1.2%20RDD%20Vs%20DataFrame%20Vs%20Dataset/1.2.2%20Why%20is%20DataFrame%20preferred%20over%20RDDs%20in%20PySpark.md)
- [1.2.3 Explain the concept of Immutability in Spark data structures.](./1.%20Fundamentals/1.2%20RDD%20Vs%20DataFrame%20Vs%20Dataset/1.2.3%20Explain%20the%20concept%20of%20Immutability%20in%20Spark%20data%20structures..md)
- [1.2.4 What is the Catalyst Optimizer and how does it benefit DataFrames?](./1.%20Fundamentals/1.2%20RDD%20Vs%20DataFrame%20Vs%20Dataset/1.2.4%20What%20is%20the%20Catalyst%20Optimizer%20and%20how%20does%20it%20benefit%20DataFrames.md)
- [1.2.5 What is the difference between DataFrames and Datasets?](./1.%20Fundamentals/1.2%20RDD%20Vs%20DataFrame%20Vs%20Dataset/1.2.5%20What%20is%20the%20difference%20between%20DataFrames%20and%20Datasets.md)
- [1.2.6 Why doesn't PySpark support the Dataset API in the same way Scala does?](./1.%20Fundamentals/1.2%20RDD%20Vs%20DataFrame%20Vs%20Dataset/1.2.6%20Why%20doesn%27t%20PySpark%20support%20the%20Dataset%20API%20in%20the%20same%20way%20Scala%20does.md)
- [1.2.7 In what scenario would you still use an RDD over a DataFrame?](./1.%20Fundamentals/1.2%20RDD%20Vs%20DataFrame%20Vs%20Dataset/1.2.7%20In%20what%20scenario%20would%20you%20still%20use%20an%20RDD%20over%20a%20DataFrame.md)
- [1.2.8 How does Tungsten memory management improve DataFrame performance?](./1.%20Fundamentals/1.2%20RDD%20Vs%20DataFrame%20Vs%20Dataset/1.2.8%20How%20does%20Tungsten%20memory%20management%20improve%20DataFrame%20performance.md)

</details>

<details>
<summary><strong>1.3 Lazy Evaluation And Lineage</strong> (7 guides) — <a href="./1.%20Fundamentals/1.3%20Lazy%20Evaluation%20And%20Lineage/Readme.md">Module Overview</a></summary>

- [1.3.1 What is Lazy Evaluation in PySpark?](./1.%20Fundamentals/1.3%20Lazy%20Evaluation%20And%20Lineage/1.3.1%20What%20is%20Lazy%20Evaluation%20in%20PySpark.md)
- [1.3.2 Why does Spark use Lazy Evaluation? How does it optimize performance?](./1.%20Fundamentals/1.3%20Lazy%20Evaluation%20And%20Lineage/1.3.2%20Why%20does%20Spark%20use%20Lazy%20Evaluation%20How%20does%20it%20optimize%20performance.md)
- [1.3.3 What is the difference between a Transformation and an Action?](./1.%20Fundamentals/1.3%20Lazy%20Evaluation%20And%20Lineage/1.3.3%20What%20is%20the%20difference%20between%20a%20Transformation%20and%20an%20Action.md)
- [1.3.4 Give 3 examples of Transformations and 3 examples of Actions.](./1.%20Fundamentals/1.3%20Lazy%20Evaluation%20And%20Lineage/1.3.4%20Give%203%20examples%20of%20Transformations%20and%203%20examples%20of%20Actions..md)
- [1.3.5 What is an RDD Lineage Graph?](./1.%20Fundamentals/1.3%20Lazy%20Evaluation%20And%20Lineage/1.3.5%20What%20is%20an%20RDD%20Lineage%20Graph.md)
- [1.3.6 How does Lineage help with fault tolerance?](./1.%20Fundamentals/1.3%20Lazy%20Evaluation%20And%20Lineage/1.3.6%20How%20does%20Lineage%20help%20with%20fault%20tolerance.md)
- [1.3.7 What happens under the hood when you call `df.show()` or `df.count()`?](./1.%20Fundamentals/1.3%20Lazy%20Evaluation%20And%20Lineage/1.3.7%20What%20happens%20under%20the%20hood%20when%20you%20call%20%60df.show%28%29%60%20or%20%60df.count%28%29%60.md)

</details>

<details>
<summary><strong>1.4 Reading And Writing Data</strong> (7 guides) — <a href="./1.%20Fundamentals/1.4%20Reading%20And%20Writing%20Data/Readme.md">Module Overview</a></summary>

- [1.4.1 How do you read a CSV file into a DataFrame with headers and inferred schema?](./1.%20Fundamentals/1.4%20Reading%20And%20Writing%20Data/1.4.1%20How%20do%20you%20read%20a%20CSV%20file%20into%20a%20DataFrame%20with%20headers%20and%20inferred%20schema.md)
- [1.4.2 What are the performance implications of inferSchema=True?](./1.%20Fundamentals/1.4%20Reading%20And%20Writing%20Data/1.4.2%20What%20are%20the%20performance%20implications%20of%20inferSchema%3DTrue.md)
- [1.4.3 How do you enforce a custom schema when reading a file?](./1.%20Fundamentals/1.4%20Reading%20And%20Writing%20Data/1.4.3%20How%20do%20you%20enforce%20a%20custom%20schema%20when%20reading%20a%20file.md)
- [1.4.4 What are the different save modes when writing data (e.g., overwrite, append)?](./1.%20Fundamentals/1.4%20Reading%20And%20Writing%20Data/1.4.4%20What%20are%20the%20different%20save%20modes%20when%20writing%20data%20%28e.g.%2C%20overwrite%2C%20append%29.md)
- [1.4.5 How do you write a DataFrame out as partitioned Parquet files?](./1.%20Fundamentals/1.4%20Reading%20And%20Writing%20Data/1.4.5%20How%20do%20you%20write%20a%20DataFrame%20out%20as%20partitioned%20Parquet%20files.md)
- [1.4.6 How does Spark handle corrupt records when reading JSON or CSV?](./1.%20Fundamentals/1.4%20Reading%20And%20Writing%20Data/1.4.6%20How%20does%20Spark%20handle%20corrupt%20records%20when%20reading%20JSON%20or%20CSV.md)
- [1.4.7 How do you read data from a relational database using JDBC?](./1.%20Fundamentals/1.4%20Reading%20And%20Writing%20Data/1.4.7%20How%20do%20you%20read%20data%20from%20a%20relational%20database%20using%20JDBC.md)

</details>

<details>
<summary><strong>1.5 Basic Select And Filter</strong> (8 guides) — <a href="./1.%20Fundamentals/1.5%20Basic%20Select%20And%20Filter/Readme.md">Module Overview</a></summary>

- [1.5.1 What is the difference between select() and withColumn()?](./1.%20Fundamentals/1.5%20Basic%20Select%20And%20Filter/1.5.1%20What%20is%20the%20difference%20between%20select%28%29%20and%20withColumn%28%29.md)
- [1.5.2 How do you filter a DataFrame based on multiple conditions?](./1.%20Fundamentals/1.5%20Basic%20Select%20And%20Filter/1.5.2%20How%20do%20you%20filter%20a%20DataFrame%20based%20on%20multiple%20conditions.md)
- [1.5.3 Is there a performance difference between filter() and where()?](./1.%20Fundamentals/1.5%20Basic%20Select%20And%20Filter/1.5.3%20Is%20there%20a%20performance%20difference%20between%20filter%28%29%20and%20where%28%29.md)
- [1.5.4 How do you rename a column in a PySpark DataFrame?](./1.%20Fundamentals/1.5%20Basic%20Select%20And%20Filter/1.5.4%20How%20do%20you%20rename%20a%20column%20in%20a%20PySpark%20DataFrame.md)
- [1.5.5 How do you drop one or multiple columns from a DataFrame?](./1.%20Fundamentals/1.5%20Basic%20Select%20And%20Filter/1.5.5%20How%20do%20you%20drop%20one%20or%20multiple%20columns%20from%20a%20DataFrame.md)
- [1.5.6 How do you check if a column exists in a DataFrame before selecting it?](./1.%20Fundamentals/1.5%20Basic%20Select%20And%20Filter/1.5.6%20How%20do%20you%20check%20if%20a%20column%20exists%20in%20a%20DataFrame%20before%20selecting%20it.md)
- [1.5.7 What is the difference between col('name') and df['name']?](./1.%20Fundamentals/1.5%20Basic%20Select%20And%20Filter/1.5.7%20What%20is%20the%20difference%20between%20col%28%27name%27%29%20and%20df%5B%27name%27%5D.md)
- [1.5.8 How do you conditionally create a new column using when() and otherwise()?](./1.%20Fundamentals/1.5%20Basic%20Select%20And%20Filter/1.5.8%20How%20do%20you%20conditionally%20create%20a%20new%20column%20using%20when%28%29%20and%20otherwise%28%29.md)

</details>

<details>
<summary><strong>1.6 Handling Nulls And Missing Data</strong> (7 guides) — <a href="./1.%20Fundamentals/1.6%20Handling%20Nulls%20And%20Missing%20Data/Readme.md">Module Overview</a></summary>

- [1.6.1 How do you drop rows that contain any null values?](./1.%20Fundamentals/1.6%20Handling%20Nulls%20And%20Missing%20Data/1.6.1%20How%20do%20you%20drop%20rows%20that%20contain%20any%20null%20values.md)
- [1.6.2 How do you drop rows only if ALL values in the row are null?](./1.%20Fundamentals/1.6%20Handling%20Nulls%20And%20Missing%20Data/1.6.2%20How%20do%20you%20drop%20rows%20only%20if%20ALL%20values%20in%20the%20row%20are%20null.md)
- [1.6.3 How do you fill null values in numeric columns with a specific number?](./1.%20Fundamentals/1.6%20Handling%20Nulls%20And%20Missing%20Data/1.6.3%20How%20do%20you%20fill%20null%20values%20in%20numeric%20columns%20with%20a%20specific%20number.md)
- [1.6.4 How do you drop nulls considering only a specific subset of columns?](./1.%20Fundamentals/1.6%20Handling%20Nulls%20And%20Missing%20Data/1.6.4%20How%20do%20you%20drop%20nulls%20considering%20only%20a%20specific%20subset%20of%20columns.md)
- [1.6.5 What is the difference between coalesce() the SQL function and fillna()?](./1.%20Fundamentals/1.6%20Handling%20Nulls%20And%20Missing%20Data/1.6.5%20What%20is%20the%20difference%20between%20coalesce%28%29%20the%20SQL%20function%20and%20fillna%28%29.md)
- [1.6.6 How do you replace specific string values like Unknown with Null?](./1.%20Fundamentals/1.6%20Handling%20Nulls%20And%20Missing%20Data/1.6.6%20How%20do%20you%20replace%20specific%20string%20values%20like%20Unknown%20with%20Null.md)
- [1.6.7 Write a snippet to count the number of null values in every column of a DataFrame.](./1.%20Fundamentals/1.6%20Handling%20Nulls%20And%20Missing%20Data/1.6.7%20Write%20a%20snippet%20to%20count%20the%20number%20of%20null%20values%20in%20every%20column%20of%20a%20DataFrame..md)

</details>

<details>
<summary><strong>1.7 Basic Aggregations</strong> (7 guides) — <a href="./1.%20Fundamentals/1.7%20Basic%20Aggregations/Readme.md">Module Overview</a></summary>

- [1.7.1 How do you group by a column and find the row count per group?](./1.%20Fundamentals/1.7%20Basic%20Aggregations/1.7.1%20How%20do%20you%20group%20by%20a%20column%20and%20find%20the%20row%20count%20per%20group.md)
- [1.7.2 How do you calculate the sum and average of a column within a groupby?](./1.%20Fundamentals/1.7%20Basic%20Aggregations/1.7.2%20How%20do%20you%20calculate%20the%20sum%20and%20average%20of%20a%20column%20within%20a%20groupby.md)
- [1.7.3 What is the difference between count() and countDistinct()?](./1.%20Fundamentals/1.7%20Basic%20Aggregations/1.7.3%20What%20is%20the%20difference%20between%20count%28%29%20and%20countDistinct%28%29.md)
- [1.7.4 How do you use the agg() function to apply multiple aggregations at once?](./1.%20Fundamentals/1.7%20Basic%20Aggregations/1.7.4%20How%20do%20you%20use%20the%20agg%28%29%20function%20to%20apply%20multiple%20aggregations%20at%20once.md)
- [1.7.5 How do you give an alias to an aggregated column?](./1.%20Fundamentals/1.7%20Basic%20Aggregations/1.7.5%20How%20do%20you%20give%20an%20alias%20to%20an%20aggregated%20column.md)
- [1.7.6 What happens to rows with null keys when you perform a groupBy?](./1.%20Fundamentals/1.7%20Basic%20Aggregations/1.7.6%20What%20happens%20to%20rows%20with%20null%20keys%20when%20you%20perform%20a%20groupBy.md)
- [1.7.7 How do you find the maximum and minimum values of a column globally without groupBy?](./1.%20Fundamentals/1.7%20Basic%20Aggregations/1.7.7%20How%20do%20you%20find%20the%20maximum%20and%20minimum%20values%20of%20a%20column%20globally%20without%20groupBy.md)

</details>

<details>
<summary><strong>1.8 SparkSession And Context</strong> (7 guides) — <a href="./1.%20Fundamentals/1.8%20SparkSession%20And%20Context/Readme.md">Module Overview</a></summary>

- [1.8.1 What is a SparkSession and how does it differ from SparkContext?](./1.%20Fundamentals/1.8%20SparkSession%20And%20Context/1.8.1%20What%20is%20a%20SparkSession%20and%20how%20does%20it%20differ%20from%20SparkContext.md)
- [1.8.2 How do you create or retrieve a SparkSession in PySpark?](./1.%20Fundamentals/1.8%20SparkSession%20And%20Context/1.8.2%20How%20do%20you%20create%20or%20retrieve%20a%20SparkSession%20in%20PySpark.md)
- [1.8.3 How do you set Spark configuration properties at runtime using SparkSession?](./1.%20Fundamentals/1.8%20SparkSession%20And%20Context/1.8.3%20How%20do%20you%20set%20Spark%20configuration%20properties%20at%20runtime%20using%20SparkSession.md)
- [1.8.4 What is the purpose of enableHiveSupport()?](./1.%20Fundamentals/1.8%20SparkSession%20And%20Context/1.8.4%20What%20is%20the%20purpose%20of%20enableHiveSupport%28%29.md)
- [1.8.5 How do you stop a SparkSession?](./1.%20Fundamentals/1.8%20SparkSession%20And%20Context/1.8.5%20How%20do%20you%20stop%20a%20SparkSession.md)
- [1.8.6 Can you have multiple SparkSessions in a single application? If so, why?](./1.%20Fundamentals/1.8%20SparkSession%20And%20Context/1.8.6%20Can%20you%20have%20multiple%20SparkSessions%20in%20a%20single%20application%20If%20so%2C%20why.md)
- [1.8.7 How do you access the Spark UI URL programmatically?](./1.%20Fundamentals/1.8%20SparkSession%20And%20Context/1.8.7%20How%20do%20you%20access%20the%20Spark%20UI%20URL%20programmatically.md)

</details>

### 2. Intermediate (67 guides)

<details>
<summary><strong>2.1 Joins And Join Types</strong> (8 guides) — <a href="./2.%20Intermediate/2.1%20Joins%20And%20Join%20Types/Readme.md">Module Overview</a></summary>

- [2.1.1 List the different types of joins available in PySpark.](./2.%20Intermediate/2.1%20Joins%20And%20Join%20Types/2.1.1%20List%20the%20different%20types%20of%20joins%20available%20in%20PySpark..md)
- [2.1.2 What is a Left Semi Join and when would you use it?](./2.%20Intermediate/2.1%20Joins%20And%20Join%20Types/2.1.2%20What%20is%20a%20Left%20Semi%20Join%20and%20when%20would%20you%20use%20it.md)
- [2.1.3 What is a Left Anti Join and how does it differ from a Left Join](./2.%20Intermediate/2.1%20Joins%20And%20Join%20Types/2.1.3%20What%20is%20a%20Left%20Anti%20Join%20and%20how%20does%20it%20differ%20from%20a%20Left%20Join.md)
- [Spark disables cross joins by default to prevent accidental cluster crashes.](./2.%20Intermediate/2.1%20Joins%20And%20Join%20Types/2.1.4%20What%20is%20a%20Cross%20Join%20and%20why%20should%20it%20generally%20be%20avoided.md)
- [2.1.5 How do you handle joining two DataFrames that have a column with the exact same name](./2.%20Intermediate/2.1%20Joins%20And%20Join%20Types/2.1.5%20How%20do%20you%20handle%20joining%20two%20DataFrames%20that%20have%20a%20column%20with%20the%20exact%20same%20name.md)
- [2.1.6 How do you perform a join on multiple columns](./2.%20Intermediate/2.1%20Joins%20And%20Join%20Types/2.1.6%20How%20do%20you%20perform%20a%20join%20on%20multiple%20columns.md)
- [2.1.7 What happens if you join on a column that contains nulls](./2.%20Intermediate/2.1%20Joins%20And%20Join%20Types/2.1.7%20What%20happens%20if%20you%20join%20on%20a%20column%20that%20contains%20nulls.md)
- [2.1.8 How do you resolve ambiguous column name errors after a join](./2.%20Intermediate/2.1%20Joins%20And%20Join%20Types/2.1.8%20How%20do%20you%20resolve%20ambiguous%20column%20name%20errors%20after%20a%20join.md)

</details>

<details>
<summary><strong>2.2 Window Functions</strong> (7 guides) — <a href="./2.%20Intermediate/2.2%20Window%20Functions/Readme.md">Module Overview</a></summary>

- [2.2.1 What is a Window Function in PySpark?](./2.%20Intermediate/2.2%20Window%20Functions/2.2.1%20What%20is%20a%20Window%20Function%20in%20PySpark.md)
- [2.2.2 Explain the difference between row_number(), rank(), and dense_rank().](./2.%20Intermediate/2.2%20Window%20Functions/2.2.2%20Explain%20the%20difference%20between%20row_number%28%29%2C%20rank%28%29%2C%20and%20dense_rank%28%29..md)
- [2.2.3 How do you use Window.partitionBy() and Window.orderBy()?](./2.%20Intermediate/2.2%20Window%20Functions/2.2.3%20How%20do%20you%20use%20Window.partitionBy%28%29%20and%20Window.orderBy%28%29.md)
- [2.2.4 How do you calculate a running total using a Window Function?](./2.%20Intermediate/2.2%20Window%20Functions/2.2.4%20How%20do%20you%20calculate%20a%20running%20total%20using%20a%20Window%20Function.md)
- [2.2.5 What do the lead() and lag() functions do?](./2.%20Intermediate/2.2%20Window%20Functions/2.2.5%20What%20do%20the%20lead%28%29%20and%20lag%28%29%20functions%20do.md)
- [2.2.6 How do you find the top 3 highest-paid employees in each department?](./2.%20Intermediate/2.2%20Window%20Functions/2.2.6%20How%20do%20you%20find%20the%20top%203%20highest-paid%20employees%20in%20each%20department.md)
- [2.2.7 What is ROWS BETWEEN UNBOUNDED PRECEDING AND CURRENT ROW?](./2.%20Intermediate/2.2%20Window%20Functions/2.2.7%20What%20is%20ROWS%20BETWEEN%20UNBOUNDED%20PRECEDING%20AND%20CURRENT%20ROW.md)

</details>

<details>
<summary><strong>2.3 Complex Data Types</strong> (7 guides) — <a href="./2.%20Intermediate/2.3%20Complex%20Data%20Types/Readme.md">Module Overview</a></summary>

- [2.3.1 What are ArrayType, MapType, and StructType?](./2.%20Intermediate/2.3%20Complex%20Data%20Types/2.3.1%20What%20are%20ArrayType%2C%20MapType%2C%20and%20StructType.md)
- [2.3.2 What does the explode() function do?](./2.%20Intermediate/2.3%20Complex%20Data%20Types/2.3.2%20What%20does%20the%20explode%28%29%20function%20do.md)
- [2.3.3 What is the difference between explode() and explode_outer()?](./2.%20Intermediate/2.3%20Complex%20Data%20Types/2.3.3%20What%20is%20the%20difference%20between%20explode%28%29%20and%20explode_outer%28%29.md)
- [2.3.4 How do you query a specific field inside a Struct column?](./2.%20Intermediate/2.3%20Complex%20Data%20Types/2.3.4%20How%20do%20you%20query%20a%20specific%20field%20inside%20a%20Struct%20column.md)
- [2.3.5 How do you flatten a nested DataFrame?](./2.%20Intermediate/2.3%20Complex%20Data%20Types/2.3.5%20How%20do%20you%20flatten%20a%20nested%20DataFrame.md)
- [2.3.6 How do you create an array column from multiple existing columns?](./2.%20Intermediate/2.3%20Complex%20Data%20Types/2.3.6%20How%20do%20you%20create%20an%20array%20column%20from%20multiple%20existing%20columns.md)
- [2.3.7 How do you extract the keys and values from a MapType column?](./2.%20Intermediate/2.3%20Complex%20Data%20Types/2.3.7%20How%20do%20you%20extract%20the%20keys%20and%20values%20from%20a%20MapType%20column.md)

</details>

<details>
<summary><strong>2.4 Date And Time Functions</strong> (7 guides) — <a href="./2.%20Intermediate/2.4%20Date%20And%20Time%20Functions/Readme.md">Module Overview</a></summary>

- [2.4.1 How do you convert a String column to a Date column?](./2.%20Intermediate/2.4%20Date%20And%20Time%20Functions/2.4.1%20How%20do%20you%20convert%20a%20String%20column%20to%20a%20Date%20column.md)
- [2.4.2 How do you add or subtract days from a date column?](./2.%20Intermediate/2.4%20Date%20And%20Time%20Functions/2.4.2%20How%20do%20you%20add%20or%20subtract%20days%20from%20a%20date%20column.md)
- [2.4.3 How do you calculate the difference in days between two date columns?](./2.%20Intermediate/2.4%20Date%20And%20Time%20Functions/2.4.3%20How%20do%20you%20calculate%20the%20difference%20in%20days%20between%20two%20date%20columns.md)
- [2.4.4 How do you extract the year, month, or day from a timestamp?](./2.%20Intermediate/2.4%20Date%20And%20Time%20Functions/2.4.4%20How%20do%20you%20extract%20the%20year%2C%20month%2C%20or%20day%20from%20a%20timestamp.md)
- [2.4.5 What is the difference between to_date() and to_timestamp()?](./2.%20Intermediate/2.4%20Date%20And%20Time%20Functions/2.4.5%20What%20is%20the%20difference%20between%20to_date%28%29%20and%20to_timestamp%28%29.md)
- [2.4.6 How do you handle timezones in PySpark?](./2.%20Intermediate/2.4%20Date%20And%20Time%20Functions/2.4.6%20How%20do%20you%20handle%20timezones%20in%20PySpark.md)
- [2.4.7 How do you get the current system date and timestamp?](./2.%20Intermediate/2.4%20Date%20And%20Time%20Functions/2.4.7%20How%20do%20you%20get%20the%20current%20system%20date%20and%20timestamp.md)

</details>

<details>
<summary><strong>2.5 String Manipulation And Regex</strong> (7 guides) — <a href="./2.%20Intermediate/2.5%20String%20Manipulation%20And%20Regex/Readme.md">Module Overview</a></summary>

- [2.5.1 How do you concatenate multiple string columns together?](./2.%20Intermediate/2.5%20String%20Manipulation%20And%20Regex/2.5.1%20How%20do%20you%20concatenate%20multiple%20string%20columns%20together.md)
- [2.5.2 What is concat_ws() and how does it handle null values?](./2.%20Intermediate/2.5%20String%20Manipulation%20And%20Regex/2.5.2%20What%20is%20concat_ws%28%29%20and%20how%20does%20it%20handle%20null%20values.md)
- [2.5.3 How do you extract a substring from a string column?](./2.%20Intermediate/2.5%20String%20Manipulation%20And%20Regex/2.5.3%20How%20do%20you%20extract%20a%20substring%20from%20a%20string%20column.md)
- [2.5.4 How do you use regexp_replace() to clean data?](./2.%20Intermediate/2.5%20String%20Manipulation%20And%20Regex/2.5.4%20How%20do%20you%20use%20regexp_replace%28%29%20to%20clean%20data.md)
- [2.5.5 How do you extract data using a Regex pattern?](./2.%20Intermediate/2.5%20String%20Manipulation%20And%20Regex/2.5.5%20How%20do%20you%20extract%20data%20using%20a%20Regex%20pattern.md)
- [2.5.6 How do you split a string by a delimiter into an Array?](./2.%20Intermediate/2.5%20String%20Manipulation%20And%20Regex/2.5.6%20How%20do%20you%20split%20a%20string%20by%20a%20delimiter%20into%20an%20Array.md)
- [2.5.7 How do you change the case of a string (upper, lower, initcap)?](./2.%20Intermediate/2.5%20String%20Manipulation%20And%20Regex/2.5.7%20How%20do%20you%20change%20the%20case%20of%20a%20string%20%28upper%2C%20lower%2C%20initcap%29.md)

</details>

<details>
<summary><strong>2.6 Aggregations And Pivoting</strong> (6 guides) — <a href="./2.%20Intermediate/2.6%20Aggregations%20And%20Pivoting/Readme.md">Module Overview</a></summary>

- [2.6.1 What does the pivot() function do?](./2.%20Intermediate/2.6%20Aggregations%20And%20Pivoting/2.6.1%20What%20does%20the%20pivot%28%29%20function%20do.md)
- [2.6.2 Why is passing a list of distinct values to pivot() crucial for performance?](./2.%20Intermediate/2.6%20Aggregations%20And%20Pivoting/2.6.2%20Why%20is%20passing%20a%20list%20of%20distinct%20values%20to%20pivot%28%29%20crucial%20for%20performance.md)
- [2.6.3 How do you unpivot a DataFrame in PySpark?](./2.%20Intermediate/2.6%20Aggregations%20And%20Pivoting/2.6.3%20How%20do%20you%20unpivot%20a%20DataFrame%20in%20PySpark.md)
- [2.6.4 What is the difference between rollup() and cube()?](./2.%20Intermediate/2.6%20Aggregations%20And%20Pivoting/2.6.4%20What%20is%20the%20difference%20between%20rollup%28%29%20and%20cube%28%29.md)
- [2.6.5 How do you handle missing values generated by a pivot operation?](./2.%20Intermediate/2.6%20Aggregations%20And%20Pivoting/2.6.5%20How%20do%20you%20handle%20missing%20values%20generated%20by%20a%20pivot%20operation.md)
- [2.6.6 Write a snippet to pivot sales data by month.](./2.%20Intermediate/2.6%20Aggregations%20And%20Pivoting/2.6.6%20Write%20a%20snippet%20to%20pivot%20sales%20data%20by%20month..md)

</details>

<details>
<summary><strong>2.7 User Defined Functions UDFs</strong> (7 guides) — <a href="./2.%20Intermediate/2.7%20User%20Defined%20Functions%20UDFs/Readme.md">Module Overview</a></summary>

- [2.7.1 What is a UDF (User Defined Function)?](./2.%20Intermediate/2.7%20User%20Defined%20Functions%20UDFs/2.7.1%20What%20is%20a%20UDF%20%28User%20Defined%20Function%29.md)
- [2.7.2 Why are standard Python UDFs considered slow in PySpark?](./2.%20Intermediate/2.7%20User%20Defined%20Functions%20UDFs/2.7.2%20Why%20are%20standard%20Python%20UDFs%20considered%20slow%20in%20PySpark.md)
- [2.7.3 Explain the serialization and deserialization overhead of Python UDFs.](./2.%20Intermediate/2.7%20User%20Defined%20Functions%20UDFs/2.7.3%20Explain%20the%20serialization%20and%20deserialization%20overhead%20of%20Python%20UDFs..md)
- [2.7.4 What is a Pandas UDF (Vectorized UDF) and how does it improve performance?](./2.%20Intermediate/2.7%20User%20Defined%20Functions%20UDFs/2.7.4%20What%20is%20a%20Pandas%20UDF%20%28Vectorized%20UDF%29%20and%20how%20does%20it%20improve%20performance.md)
- [2.7.5 What is Apache Arrow and how does it relate to Pandas UDFs?](./2.%20Intermediate/2.7%20User%20Defined%20Functions%20UDFs/2.7.5%20What%20is%20Apache%20Arrow%20and%20how%20does%20it%20relate%20to%20Pandas%20UDFs.md)
- [2.7.6 How do you register a UDF to be used in Spark SQL?](./2.%20Intermediate/2.7%20User%20Defined%20Functions%20UDFs/2.7.6%20How%20do%20you%20register%20a%20UDF%20to%20be%20used%20in%20Spark%20SQL.md)
- [2.7.7 When should you avoid using a UDF entirely?](./2.%20Intermediate/2.7%20User%20Defined%20Functions%20UDFs/2.7.7%20When%20should%20you%20avoid%20using%20a%20UDF%20entirely.md)

</details>

<details>
<summary><strong>2.8 Data Quality And Validation</strong> (6 guides) — <a href="./2.%20Intermediate/2.8%20Data%20Quality%20And%20Validation/Readme.md">Module Overview</a></summary>

- [2.8.1 What is the difference between dropDuplicates() and distinct()?](./2.%20Intermediate/2.8%20Data%20Quality%20And%20Validation/2.8.1%20What%20is%20the%20difference%20between%20dropDuplicates%28%29%20and%20distinct%28%29.md)
- [2.8.2 How do you drop duplicates based on a specific subset of columns?](./2.%20Intermediate/2.8%20Data%20Quality%20And%20Validation/2.8.2%20How%20do%20you%20drop%20duplicates%20based%20on%20a%20specific%20subset%20of%20columns.md)
- [2.8.3 How do you implement data quality checks?](./2.%20Intermediate/2.8%20Data%20Quality%20And%20Validation/2.8.3%20How%20do%20you%20implement%20data%20quality%20checks.md)
- [2.8.4 How do you use regex to validate if an email column is formatted correctly?](./2.%20Intermediate/2.8%20Data%20Quality%20And%20Validation/2.8.4%20How%20do%20you%20use%20regex%20to%20validate%20if%20an%20email%20column%20is%20formatted%20correctly.md)
- [2.8.5 What happens when you cast a string abc to an IntegerType?](./2.%20Intermediate/2.8%20Data%20Quality%20And%20Validation/2.8.5%20What%20happens%20when%20you%20cast%20a%20string%20abc%20to%20an%20IntegerType.md)
- [2.8.6 How do you replace bad data with a default value using when().otherwise()?](./2.%20Intermediate/2.8%20Data%20Quality%20And%20Validation/2.8.6%20How%20do%20you%20replace%20bad%20data%20with%20a%20default%20value%20using%20when%28%29.otherwise%28%29.md)

</details>

<details>
<summary><strong>2.9 File Formats And Compression</strong> (6 guides) — <a href="./2.%20Intermediate/2.9%20File%20Formats%20And%20Compression/Readme.md">Module Overview</a></summary>

- [2.9.1 What is the difference between row-based and columnar formats?](./2.%20Intermediate/2.9%20File%20Formats%20And%20Compression/2.9.1%20What%20is%20the%20difference%20between%20row-based%20and%20columnar%20formats.md)
- [2.9.2 Why is Parquet the default and preferred file format for PySpark?](./2.%20Intermediate/2.9%20File%20Formats%20And%20Compression/2.9.2%20Why%20is%20Parquet%20the%20default%20and%20preferred%20file%20format%20for%20PySpark.md)
- [2.9.3 Explain Parquet's predicate pushdown and filter pushdown capability.](./2.%20Intermediate/2.9%20File%20Formats%20And%20Compression/2.9.3%20Explain%20Parquet%27s%20predicate%20pushdown%20and%20filter%20pushdown%20capability..md)
- [2.9.4 What are the benefits of using Snappy compression over Gzip in Spark?](./2.%20Intermediate/2.9%20File%20Formats%20And%20Compression/2.9.4%20What%20are%20the%20benefits%20of%20using%20Snappy%20compression%20over%20Gzip%20in%20Spark.md)
- [2.9.5 How does schema evolution work with Parquet files?](./2.%20Intermediate/2.9%20File%20Formats%20And%20Compression/2.9.5%20How%20does%20schema%20evolution%20work%20with%20Parquet%20files.md)
- [2.9.6 How do you write a DataFrame with a specific compression codec?](./2.%20Intermediate/2.9%20File%20Formats%20And%20Compression/2.9.6%20How%20do%20you%20write%20a%20DataFrame%20with%20a%20specific%20compression%20codec.md)

</details>

<details>
<summary><strong>2.10 Set Operations</strong> (6 guides) — <a href="./2.%20Intermediate/2.10%20Set%20Operations/Readme.md">Module Overview</a></summary>

- [2.10.1 What is the difference between union() and unionAll() in PySpark](./2.%20Intermediate/2.10%20Set%20Operations/2.10.1%20What%20is%20the%20difference%20between%20union%28%29%20and%20unionAll%28%29%20in%20PySpark.md)
- [2.10.2 What is the difference between union() and unionByName()](./2.%20Intermediate/2.10%20Set%20Operations/2.10.2%20What%20is%20the%20difference%20between%20union%28%29%20and%20unionByName%28%29.md)
- [2.10.3 How do you find the common rows between two DataFrames](./2.%20Intermediate/2.10%20Set%20Operations/2.10.3%20How%20do%20you%20find%20the%20common%20rows%20between%20two%20DataFrames.md)
- [2.10.4 How do you find rows that exist in df1 but not in df2](./2.%20Intermediate/2.10%20Set%20Operations/2.10.4%20How%20do%20you%20find%20rows%20that%20exist%20in%20df1%20but%20not%20in%20df2.md)
- [2.10.5 What happens if you union two DataFrames with different schemas](./2.%20Intermediate/2.10%20Set%20Operations/2.10.5%20What%20happens%20if%20you%20union%20two%20DataFrames%20with%20different%20schemas.md)
- [2.10.6 How do you allow missing columns when using unionByName()](./2.%20Intermediate/2.10%20Set%20Operations/2.10.6%20How%20do%20you%20allow%20missing%20columns%20when%20using%20unionByName%28%29.md)

</details>

### 3. Advanced (56 guides)

<details>
<summary><strong>3.1 Partitioning And Bucketing</strong> (7 guides) — <a href="./3.%20Advanced/3.1%20Partitioning%20And%20Bucketing/Readme.md">Module Overview</a></summary>

- [3.1.1 What is the difference between repartition() and coalesce()?](./3.%20Advanced/3.1%20Partitioning%20And%20Bucketing/3.1.1%20What%20is%20the%20difference%20between%20repartition%28%29%20and%20coalesce%28%29.md)
- [3.1.2 When would you use repartition() over coalesce(), and vice versa?](./3.%20Advanced/3.1%20Partitioning%20And%20Bucketing/3.1.2%20When%20would%20you%20use%20repartition%28%29%20over%20coalesce%28%29%2C%20and%20vice%20versa.md)
- [3.1.3 What is bucketing in Spark and how does it improve join performance?](./3.%20Advanced/3.1%20Partitioning%20And%20Bucketing/3.1.3%20What%20is%20bucketing%20in%20Spark%20and%20how%20does%20it%20improve%20join%20performance.md)
- [3.1.4 Explain the difference between partitionBy and bucketBy.](./3.%20Advanced/3.1%20Partitioning%20And%20Bucketing/3.1.4%20Explain%20the%20difference%20between%20partitionBy%20and%20bucketBy..md)
- [3.1.5 What happens if you have too many small partitions?](./3.%20Advanced/3.1%20Partitioning%20And%20Bucketing/3.1.5%20What%20happens%20if%20you%20have%20too%20many%20small%20partitions.md)
- [3.1.6 How do you determine the optimal number of partitions for a dataset?](./3.%20Advanced/3.1%20Partitioning%20And%20Bucketing/3.1.6%20How%20do%20you%20determine%20the%20optimal%20number%20of%20partitions%20for%20a%20dataset.md)
- [3.1.7 What Is The Default Number Of Shuffle Partitions In Spark, And How Do You Change It](./3.%20Advanced/3.1%20Partitioning%20And%20Bucketing/3.1.7%20What%20is%20the%20default%20number%20of%20shuffle%20partitions%20in%20Spark%2C%20and%20how%20do%20you%20change%20it.md)

</details>

<details>
<summary><strong>3.2 Shuffling And Data Exchange</strong> (5 guides) — <a href="./3.%20Advanced/3.2%20Shuffling%20And%20Data%20Exchange/Readme.md">Module Overview</a></summary>

- [3.2.1 What is a Shuffle in Spark and why is it an expensive operation?](./3.%20Advanced/3.2%20Shuffling%20And%20Data%20Exchange/3.2.1%20What%20is%20a%20Shuffle%20in%20Spark%20and%20why%20is%20it%20an%20expensive%20operation.md)
- [3.2.2 What is the difference between Narrow and Wide transformations?](./3.%20Advanced/3.2%20Shuffling%20And%20Data%20Exchange/3.2.2%20What%20is%20the%20difference%20between%20Narrow%20and%20Wide%20transformations.md)
- [3.2.3 How does Spark write shuffle files to the disk?](./3.%20Advanced/3.2%20Shuffling%20And%20Data%20Exchange/3.2.3%20How%20does%20Spark%20write%20shuffle%20files%20to%20the%20disk.md)
- [3.2.4 What are the common causes of a FetchFailedException during a shuffle?](./3.%20Advanced/3.2%20Shuffling%20And%20Data%20Exchange/3.2.4%20What%20are%20the%20common%20causes%20of%20a%20FetchFailedException%20during%20a%20shuffle.md)
- [3.2.5 What techniques can you use to minimize or avoid shuffling in your Spark jobs?](./3.%20Advanced/3.2%20Shuffling%20And%20Data%20Exchange/3.2.5%20What%20techniques%20can%20you%20use%20to%20minimize%20or%20avoid%20shuffling%20in%20your%20Spark%20jobs.md)

</details>

<details>
<summary><strong>3.3 Join Strategies</strong> (6 guides) — <a href="./3.%20Advanced/3.3%20Join%20Strategies/Readme.md">Module Overview</a></summary>

- [3.3.1 What is a Broadcast Hash Join and when should you use it?](./3.%20Advanced/3.3%20Join%20Strategies/3.3.1%20What%20is%20a%20Broadcast%20Hash%20Join%20and%20when%20should%20you%20use%20it.md)
- [3.3.2 What is the default broadcast threshold size, and how do you configure it?](./3.%20Advanced/3.3%20Join%20Strategies/3.3.2%20What%20is%20the%20default%20broadcast%20threshold%20size%2C%20and%20how%20do%20you%20configure%20it.md)
- [3.3.3 Explain how Sort Merge Join works under the hood.](./3.%20Advanced/3.3%20Join%20Strategies/3.3.3%20Explain%20how%20Sort%20Merge%20Join%20works%20under%20the%20hood..md)
- [3.3.4 What is a Shuffle Hash Join and when does Spark prefer it over Sort Merge Join?](./3.%20Advanced/3.3%20Join%20Strategies/3.3.4%20What%20is%20a%20Shuffle%20Hash%20Join%20and%20when%20does%20Spark%20prefer%20it%20over%20Sort%20Merge%20Join.md)
- [3.3.5 How do you force Spark to use a specific join strategy using hints?](./3.%20Advanced/3.3%20Join%20Strategies/3.3.5%20How%20do%20you%20force%20Spark%20to%20use%20a%20specific%20join%20strategy%20using%20hints.md)
- [3.3.6 Why might a Broadcast Join fail with an Out Of Memory (OOM) error on the driver?](./3.%20Advanced/3.3%20Join%20Strategies/3.3.6%20Why%20might%20a%20Broadcast%20Join%20fail%20with%20an%20Out%20Of%20Memory%20%28OOM%29%20error%20on%20the%20driver.md)

</details>

<details>
<summary><strong>3.4 Caching And Persistence</strong> (6 guides) — <a href="./3.%20Advanced/3.4%20Caching%20And%20Persistence/Readme.md">Module Overview</a></summary>

- [3.4.1 What is the difference between cache() and persist()?](./3.%20Advanced/3.4%20Caching%20And%20Persistence/3.4.1%20What%20is%20the%20difference%20between%20cache%28%29%20and%20persist%28%29.md)
- [3.4.2 What are the different Storage Levels in Spark?](./3.%20Advanced/3.4%20Caching%20And%20Persistence/3.4.2%20What%20are%20the%20different%20Storage%20Levels%20in%20Spark.md)
- [3.4.3 When should you choose MEMORY_AND_DISK over MEMORY_ONLY?](./3.%20Advanced/3.4%20Caching%20And%20Persistence/3.4.3%20When%20should%20you%20choose%20MEMORY_AND_DISK%20over%20MEMORY_ONLY.md)
- [3.4.4 What happens if you try to cache a DataFrame but there isn't enough memory?](./3.%20Advanced/3.4%20Caching%20And%20Persistence/3.4.4%20What%20happens%20if%20you%20try%20to%20cache%20a%20DataFrame%20but%20there%20isn%27t%20enough%20memory.md)
- [3.4.5 How do you unpersist a cached DataFrame?](./3.%20Advanced/3.4%20Caching%20And%20Persistence/3.4.5%20How%20do%20you%20unpersist%20a%20cached%20DataFrame.md)
- [3.4.6 Is caching always beneficial? Describe a scenario where you should avoid caching.](./3.%20Advanced/3.4%20Caching%20And%20Persistence/3.4.6%20Is%20caching%20always%20beneficial%20Describe%20a%20scenario%20where%20you%20should%20avoid%20caching..md)

</details>

<details>
<summary><strong>3.5 Handling Data Skewness</strong> (6 guides) — <a href="./3.%20Advanced/3.5%20Handling%20Data%20Skewness/Readme.md">Module Overview</a></summary>

- [3.5.1 What Is Data Skewness And How Does It Impact Spark Job Performance](./3.%20Advanced/3.5%20Handling%20Data%20Skewness/3.5.1%20What%20is%20Data%20Skewness%20and%20how%20does%20it%20impact%20Spark%20job%20performance.md)
- [3.5.2 How Do You Identify A Skewed Dataset Using The Spark Ui](./3.%20Advanced/3.5%20Handling%20Data%20Skewness/3.5.2%20How%20do%20you%20identify%20a%20skewed%20dataset%20using%20the%20Spark%20UI.md)
- [3.5.3 What is Salting and how does it solve skewness during joins?](./3.%20Advanced/3.5%20Handling%20Data%20Skewness/3.5.3%20What%20is%20Salting%20and%20how%20does%20it%20solve%20skewness%20during%20joins.md)
- [3.5.4 Write a PySpark pseudo-code to salt a skewed join.](./3.%20Advanced/3.5%20Handling%20Data%20Skewness/3.5.4%20Write%20a%20PySpark%20pseudo-code%20to%20salt%20a%20skewed%20join..md)
- [3.5.5 How does isolating the skewed key and processing it separately help?](./3.%20Advanced/3.5%20Handling%20Data%20Skewness/3.5.5%20How%20does%20isolating%20the%20skewed%20key%20and%20processing%20it%20separately%20help.md)
- [3.5.6 How does Adaptive Query Execution (AQE) handle skewness in Spark 3.x?](./3.%20Advanced/3.5%20Handling%20Data%20Skewness/3.5.6%20How%20does%20Adaptive%20Query%20Execution%20%28AQE%29%20handle%20skewness%20in%20Spark%203.x.md)

</details>

<details>
<summary><strong>3.6 Spark SQL Engine</strong> (6 guides) — <a href="./3.%20Advanced/3.6%20Spark%20SQL%20Engine/Readme.md">Module Overview</a></summary>

- [3.6.1 What is the Catalyst Optimizer and what are its main phases?](./3.%20Advanced/3.6%20Spark%20SQL%20Engine/3.6.1%20What%20is%20the%20Catalyst%20Optimizer%20and%20what%20are%20its%20main%20phases.md)
- [3.6.2 Explain the difference between a Logical Plan and a Physical Plan.](./3.%20Advanced/3.6%20Spark%20SQL%20Engine/3.6.2%20Explain%20the%20difference%20between%20a%20Logical%20Plan%20and%20a%20Physical%20Plan..md)
- [3.6.3 What is Rule-based optimization vs Cost-based optimization (CBO)?](./3.%20Advanced/3.6%20Spark%20SQL%20Engine/3.6.3%20What%20is%20Rule-based%20optimization%20vs%20Cost-based%20optimization%20%28CBO%29.md)
- [3.6.4 What is Project Tungsten and how does it optimize CPU and memory?](./3.%20Advanced/3.6%20Spark%20SQL%20Engine/3.6.4%20What%20is%20Project%20Tungsten%20and%20how%20does%20it%20optimize%20CPU%20and%20memory.md)
- [3.6.5 How do you view the execution plan of a DataFrame query?](./3.%20Advanced/3.6%20Spark%20SQL%20Engine/3.6.5%20How%20do%20you%20view%20the%20execution%20plan%20of%20a%20DataFrame%20query.md)
- [3.6.6 What does df.explain(mode='extended') output?](./3.%20Advanced/3.6%20Spark%20SQL%20Engine/3.6.6%20What%20does%20df.explain%28mode%3D%27extended%27%29%20output.md)

</details>

<details>
<summary><strong>3.7 Adaptive Query Execution AQE</strong> (5 guides) — <a href="./3.%20Advanced/3.7%20Adaptive%20Query%20Execution%20AQE/Readme.md">Module Overview</a></summary>

- [3.7.1 What is Adaptive Query Execution (AQE) introduced in Spark 3.0?](./3.%20Advanced/3.7%20Adaptive%20Query%20Execution%20AQE/3.7.1%20What%20is%20Adaptive%20Query%20Execution%20%28AQE%29%20introduced%20in%20Spark%203.0.md)
- [3.7.2 How does AQE dynamically coalesce shuffle partitions?](./3.%20Advanced/3.7%20Adaptive%20Query%20Execution%20AQE/3.7.2%20How%20does%20AQE%20dynamically%20coalesce%20shuffle%20partitions.md)
- [3.7.3 How does AQE dynamically switch join strategies at runtime?](./3.%20Advanced/3.7%20Adaptive%20Query%20Execution%20AQE/3.7.3%20How%20does%20AQE%20dynamically%20switch%20join%20strategies%20at%20runtime.md)
- [3.7.4 How does AQE dynamically optimize skewed joins without manual salting?](./3.%20Advanced/3.7%20Adaptive%20Query%20Execution%20AQE/3.7.4%20How%20does%20AQE%20dynamically%20optimize%20skewed%20joins%20without%20manual%20salting.md)
- [3.7.5 How do you enable or disable AQE in Spark configurations?](./3.%20Advanced/3.7%20Adaptive%20Query%20Execution%20AQE/3.7.5%20How%20do%20you%20enable%20or%20disable%20AQE%20in%20Spark%20configurations.md)

</details>

<details>
<summary><strong>3.8 Broadcast Variables And Accumulators</strong> (5 guides) — <a href="./3.%20Advanced/3.8%20Broadcast%20Variables%20And%20Accumulators/Readme.md">Module Overview</a></summary>

- [3.8.1 What are Broadcast Variables and how do they reduce network I/O?](./3.%20Advanced/3.8%20Broadcast%20Variables%20And%20Accumulators/3.8.1%20What%20are%20Broadcast%20Variables%20and%20how%20do%20they%20reduce%20network%20IO.md)
- [3.8.2 How do you create and access a Broadcast Variable in PySpark?](./3.%20Advanced/3.8%20Broadcast%20Variables%20And%20Accumulators/3.8.2%20How%20do%20you%20create%20and%20access%20a%20Broadcast%20Variable%20in%20PySpark.md)
- [3.8.3 What are Accumulators and what are they typically used for?](./3.%20Advanced/3.8%20Broadcast%20Variables%20And%20Accumulators/3.8.3%20What%20are%20Accumulators%20and%20what%20are%20they%20typically%20used%20for.md)
- [3.8.4 Why can Accumulators sometimes be inaccurate when used inside Transformations?](./3.%20Advanced/3.8%20Broadcast%20Variables%20And%20Accumulators/3.8.4%20Why%20can%20Accumulators%20sometimes%20be%20inaccurate%20when%20used%20inside%20Transformations.md)
- [3.8.5 What is the difference between using a Broadcast Variable and broadcasting a DataFrame join?](./3.%20Advanced/3.8%20Broadcast%20Variables%20And%20Accumulators/3.8.5%20What%20is%20the%20difference%20between%20using%20a%20Broadcast%20Variable%20and%20broadcasting%20a%20DataFrame%20join.md)

</details>

<details>
<summary><strong>3.9 Vectorized UDFs And Pandas UDFs</strong> (5 guides) — <a href="./3.%20Advanced/3.9%20Vectorized%20UDFs%20And%20Pandas%20UDFs/Readme.md">Module Overview</a></summary>

- [3.9.1 What is Apache Arrow and how does it relate to PySpark?](./3.%20Advanced/3.9%20Vectorized%20UDFs%20And%20Pandas%20UDFs/3.9.1%20What%20is%20Apache%20Arrow%20and%20how%20does%20it%20relate%20to%20PySpark.md)
- [3.9.2 How do Pandas UDFs execute faster than standard Python UDFs?](./3.%20Advanced/3.9%20Vectorized%20UDFs%20And%20Pandas%20UDFs/3.9.2%20How%20do%20Pandas%20UDFs%20execute%20faster%20than%20standard%20Python%20UDFs.md)
- [3.9.3 Explain the difference between Series-to-Series and Iterator-to-Iterator Pandas UDFs.](./3.%20Advanced/3.9%20Vectorized%20UDFs%20And%20Pandas%20UDFs/3.9.3%20Explain%20the%20difference%20between%20Series-to-Series%20and%20Iterator-to-Iterator%20Pandas%20UDFs..md)
- [3.9.4 How do you configure Spark to enable Arrow-based columnar data transfers?](./3.%20Advanced/3.9%20Vectorized%20UDFs%20And%20Pandas%20UDFs/3.9.4%20How%20do%20you%20configure%20Spark%20to%20enable%20Arrow-based%20columnar%20data%20transfers.md)
- [3.9.5 When would you still need to use a standard Python UDF instead of a Pandas UDF?](./3.%20Advanced/3.9%20Vectorized%20UDFs%20And%20Pandas%20UDFs/3.9.5%20When%20would%20you%20still%20need%20to%20use%20a%20standard%20Python%20UDF%20instead%20of%20a%20Pandas%20UDF.md)

</details>

<details>
<summary><strong>3.10 High Order Functions</strong> (5 guides) — <a href="./3.%20Advanced/3.10%20High%20Order%20Functions/Readme.md">Module Overview</a></summary>

- [3.10.1 What are Higher-Order Functions in PySpark SQL?](./3.%20Advanced/3.10%20High%20Order%20Functions/3.10.1%20What%20are%20Higher-Order%20Functions%20in%20PySpark%20SQL.md)
- [3.10.2 How do you use the transform() function to modify elements in an array column?](./3.%20Advanced/3.10%20High%20Order%20Functions/3.10.2%20How%20do%20you%20use%20the%20transform%28%29%20function%20to%20modify%20elements%20in%20an%20array%20column.md)
- [3.10.3 How do you use the filter() function on an array column?](./3.%20Advanced/3.10%20High%20Order%20Functions/3.10.3%20How%20do%20you%20use%20the%20filter%28%29%20function%20on%20an%20array%20column.md)
- [3.10.4 Explain the aggregate() function for arrays.](./3.%20Advanced/3.10%20High%20Order%20Functions/3.10.4%20Explain%20the%20aggregate%28%29%20function%20for%20arrays..md)
- [3.10.5 Why are Higher-Order Functions generally better than explode()?](./3.%20Advanced/3.10%20High%20Order%20Functions/3.10.5%20Why%20are%20Higher-Order%20Functions%20generally%20better%20than%20explode%28%29.md)

</details>

### 4. Senior Dev (46 guides)

<details>
<summary><strong>4.1 Memory Management And OOM Errors</strong> (7 guides) — <a href="./4.%20Senior%20Dev/4.1%20Memory%20Management%20And%20OOM%20Errors/Readme.md">Module Overview</a></summary>

- [4.1.1 Describe the Spark Executor Memory architecture.](./4.%20Senior%20Dev/4.1%20Memory%20Management%20And%20OOM%20Errors/4.1.1%20Describe%20the%20Spark%20Executor%20Memory%20architecture..md)
- [4.1.2 What is the Unified Memory Manager in Spark?](./4.%20Senior%20Dev/4.1%20Memory%20Management%20And%20OOM%20Errors/4.1.2%20What%20is%20the%20Unified%20Memory%20Manager%20in%20Spark.md)
- [4.1.3 What is Executor Memory Overhead and when do you need to increase it?](./4.%20Senior%20Dev/4.1%20Memory%20Management%20And%20OOM%20Errors/4.1.3%20What%20is%20Executor%20Memory%20Overhead%20and%20when%20do%20you%20need%20to%20increase%20it.md)
- [4.1.4 You get a java.lang.OutOfMemoryError Java heap space. How do you debug it?](./4.%20Senior%20Dev/4.1%20Memory%20Management%20And%20OOM%20Errors/4.1.4%20You%20get%20a%20java.lang.OutOfMemoryError%20Java%20heap%20space.%20How%20do%20you%20debug%20it.md)
- [4.1.5 You get an OOM error on the Driver node. What could be the cause?](./4.%20Senior%20Dev/4.1%20Memory%20Management%20And%20OOM%20Errors/4.1.5%20You%20get%20an%20OOM%20error%20on%20the%20Driver%20node.%20What%20could%20be%20the%20cause.md)
- [4.1.6 How does Garbage Collection (GC) affect Spark performance?](./4.%20Senior%20Dev/4.1%20Memory%20Management%20And%20OOM%20Errors/4.1.6%20How%20does%20Garbage%20Collection%20%28GC%29%20affect%20Spark%20performance.md)
- [4.1.7 What happens when a node runs out of disk space during a shuffle?](./4.%20Senior%20Dev/4.1%20Memory%20Management%20And%20OOM%20Errors/4.1.7%20What%20happens%20when%20a%20node%20runs%20out%20of%20disk%20space%20during%20a%20shuffle.md)

</details>

<details>
<summary><strong>4.2 Spark UI And Log Analysis</strong> (6 guides) — <a href="./4.%20Senior%20Dev/4.2%20Spark%20UI%20And%20Log%20Analysis/Readme.md">Module Overview</a></summary>

- [4.2.1 What are the most important tabs in the Spark UI for performance debugging?](./4.%20Senior%20Dev/4.2%20Spark%20UI%20And%20Log%20Analysis/4.2.1%20What%20are%20the%20most%20important%20tabs%20in%20the%20Spark%20UI%20for%20performance%20debugging.md)
- [4.2.2 How do you identify a straggler task in the Spark UI?](./4.%20Senior%20Dev/4.2%20Spark%20UI%20And%20Log%20Analysis/4.2.2%20How%20do%20you%20identify%20a%20straggler%20task%20in%20the%20Spark%20UI.md)
- [4.2.3 What does Spill (Memory) and Spill (Disk) mean in the Spark UI?](./4.%20Senior%20Dev/4.2%20Spark%20UI%20And%20Log%20Analysis/4.2.3%20What%20does%20Spill%20%28Memory%29%20and%20Spill%20%28Disk%29%20mean%20in%20the%20Spark%20UI.md)
- [4.2.4 How do you read a DAG (Directed Acyclic Graph) visualization?](./4.%20Senior%20Dev/4.2%20Spark%20UI%20And%20Log%20Analysis/4.2.4%20How%20do%20you%20read%20a%20DAG%20%28Directed%20Acyclic%20Graph%29%20visualization.md)
- [4.2.5 If a stage has 200 tasks and 1 task takes 10x longer than the rest, what is the likely issue?](./4.%20Senior%20Dev/4.2%20Spark%20UI%20And%20Log%20Analysis/4.2.5%20If%20a%20stage%20has%20200%20tasks%20and%201%20task%20takes%2010x%20longer%20than%20the%20rest%2C%20what%20is%20the%20likely%20issue.md)
- [4.2.6 Where do you find the application logs for a crashed executor?](./4.%20Senior%20Dev/4.2%20Spark%20UI%20And%20Log%20Analysis/4.2.6%20Where%20do%20you%20find%20the%20application%20logs%20for%20a%20crashed%20executor.md)

</details>

<details>
<summary><strong>4.3 Structured Streaming</strong> (6 guides) — <a href="./4.%20Senior%20Dev/4.3%20Structured%20Streaming/Readme.md">Module Overview</a></summary>

- [4.3.1 What is the difference between Spark Streaming and Structured Streaming?](./4.%20Senior%20Dev/4.3%20Structured%20Streaming/4.3.1%20What%20is%20the%20difference%20between%20Spark%20Streaming%20and%20Structured%20Streaming.md)
- [4.3.2 Explain the concept of Micro-batch vs Continuous Processing.](./4.%20Senior%20Dev/4.3%20Structured%20Streaming/4.3.2%20Explain%20the%20concept%20of%20Micro-batch%20vs%20Continuous%20Processing..md)
- [4.3.3 What is the purpose of Checkpointing in Structured Streaming?](./4.%20Senior%20Dev/4.3%20Structured%20Streaming/4.3.3%20What%20is%20the%20purpose%20of%20Checkpointing%20in%20Structured%20Streaming.md)
- [4.3.4 How do you handle late-arriving data using Watermarking?](./4.%20Senior%20Dev/4.3%20Structured%20Streaming/4.3.4%20How%20do%20you%20handle%20late-arriving%20data%20using%20Watermarking.md)
- [4.3.5 What are the different Output Modes (Append, Update, Complete)?](./4.%20Senior%20Dev/4.3%20Structured%20Streaming/4.3.5%20What%20are%20the%20different%20Output%20Modes%20%28Append%2C%20Update%2C%20Complete%29.md)
- [4.3.6 How do you join a streaming DataFrame with a static DataFrame?](./4.%20Senior%20Dev/4.3%20Structured%20Streaming/4.3.6%20How%20do%20you%20join%20a%20streaming%20DataFrame%20with%20a%20static%20DataFrame.md)

</details>

<details>
<summary><strong>4.4 Delta Lake And Lakehouse Architecture</strong> (7 guides) — <a href="./4.%20Senior%20Dev/4.4%20Delta%20Lake%20And%20Lakehouse%20Architecture/Readme.md">Module Overview</a></summary>

- [4.4.1 What is Delta Lake and how does it bring ACID transactions to Spark?](./4.%20Senior%20Dev/4.4%20Delta%20Lake%20And%20Lakehouse%20Architecture/4.4.1%20What%20is%20Delta%20Lake%20and%20how%20does%20it%20bring%20ACID%20transactions%20to%20Spark.md)
- [4.4.2 Explain the Delta Transaction Log.](./4.%20Senior%20Dev/4.4%20Delta%20Lake%20And%20Lakehouse%20Architecture/4.4.2%20Explain%20the%20Delta%20Transaction%20Log..md)
- [4.4.3 What is Time Travel in Delta Lake and how do you use it?](./4.%20Senior%20Dev/4.4%20Delta%20Lake%20And%20Lakehouse%20Architecture/4.4.3%20What%20is%20Time%20Travel%20in%20Delta%20Lake%20and%20how%20do%20you%20use%20it.md)
- [4.4.4 What is the OPTIMIZE command and how does Z-Ordering improve read performance?](./4.%20Senior%20Dev/4.4%20Delta%20Lake%20And%20Lakehouse%20Architecture/4.4.4%20What%20is%20the%20OPTIMIZE%20command%20and%20how%20does%20Z-Ordering%20improve%20read%20performance.md)
- [4.4.5 Why do we need the VACUUM command and what does it do?](./4.%20Senior%20Dev/4.4%20Delta%20Lake%20And%20Lakehouse%20Architecture/4.4.5%20Why%20do%20we%20need%20the%20VACUUM%20command%20and%20what%20does%20it%20do.md)
- [4.4.6 How do you handle schema evolution in Delta Lake?](./4.%20Senior%20Dev/4.4%20Delta%20Lake%20And%20Lakehouse%20Architecture/4.4.6%20How%20do%20you%20handle%20schema%20evolution%20in%20Delta%20Lake.md)
- [4.4.7 What is the difference between a Data Lake, a Data Warehouse, and a Lakehouse?](./4.%20Senior%20Dev/4.4%20Delta%20Lake%20And%20Lakehouse%20Architecture/4.4.7%20What%20is%20the%20difference%20between%20a%20Data%20Lake%2C%20a%20Data%20Warehouse%2C%20and%20a%20Lakehouse.md)

</details>

<details>
<summary><strong>4.5 Cluster Sizing And Dynamic Allocation</strong> (5 guides) — <a href="./4.%20Senior%20Dev/4.5%20Cluster%20Sizing%20And%20Dynamic%20Allocation/Readme.md">Module Overview</a></summary>

- [4.5.1 How do you decide the number of Executors, Cores per Executor, and Executor Memory?](./4.%20Senior%20Dev/4.5%20Cluster%20Sizing%20And%20Dynamic%20Allocation/4.5.1%20How%20do%20you%20decide%20the%20number%20of%20Executors%2C%20Cores%20per%20Executor%2C%20and%20Executor%20Memory.md)
- [4.5.2 Why is assigning 1 core per executor bad? Why is assigning 15 cores per executor bad?](./4.%20Senior%20Dev/4.5%20Cluster%20Sizing%20And%20Dynamic%20Allocation/4.5.2%20Why%20is%20assigning%201%20core%20per%20executor%20bad%20Why%20is%20assigning%2015%20cores%20per%20executor%20bad.md)
- [4.5.3 What is Dynamic Allocation and how does it work?](./4.%20Senior%20Dev/4.5%20Cluster%20Sizing%20And%20Dynamic%20Allocation/4.5.3%20What%20is%20Dynamic%20Allocation%20and%20how%20does%20it%20work.md)
- [4.5.4 What is the External Shuffle Service and why is it required for Dynamic Allocation?](./4.%20Senior%20Dev/4.5%20Cluster%20Sizing%20And%20Dynamic%20Allocation/4.5.4%20What%20is%20the%20External%20Shuffle%20Service%20and%20why%20is%20it%20required%20for%20Dynamic%20Allocation.md)
- [4.5.5 What are the pros and cons of running Spark on Kubernetes vs YARN?](./4.%20Senior%20Dev/4.5%20Cluster%20Sizing%20And%20Dynamic%20Allocation/4.5.5%20What%20are%20the%20pros%20and%20cons%20of%20running%20Spark%20on%20Kubernetes%20vs%20YARN.md)

</details>

<details>
<summary><strong>4.6 Unit Testing In PySpark</strong> (5 guides) — <a href="./4.%20Senior%20Dev/4.6%20Unit%20Testing%20In%20PySpark/Readme.md">Module Overview</a></summary>

- [4.6.1 How do you write unit tests for PySpark data transformations using pytest?](./4.%20Senior%20Dev/4.6%20Unit%20Testing%20In%20PySpark/4.6.1%20How%20do%20you%20write%20unit%20tests%20for%20PySpark%20data%20transformations%20using%20pytest.md)
- [4.6.2 What is the chispa library and how does it help with DataFrame testing?](./4.%20Senior%20Dev/4.6%20Unit%20Testing%20In%20PySpark/4.6.2%20What%20is%20the%20chispa%20library%20and%20how%20does%20it%20help%20with%20DataFrame%20testing.md)
- [4.6.3 How do you mock or isolate the SparkSession for unit tests to run faster?](./4.%20Senior%20Dev/4.6%20Unit%20Testing%20In%20PySpark/4.6.3%20How%20do%20you%20mock%20or%20isolate%20the%20SparkSession%20for%20unit%20tests%20to%20run%20faster.md)
- [4.6.4 What are the best practices for comparing two DataFrames in a test?](./4.%20Senior%20Dev/4.6%20Unit%20Testing%20In%20PySpark/4.6.4%20What%20are%20the%20best%20practices%20for%20comparing%20two%20DataFrames%20in%20a%20test.md)
- [4.6.5 How do you test UDFs locally without spinning up a full Spark cluster?](./4.%20Senior%20Dev/4.6%20Unit%20Testing%20In%20PySpark/4.6.5%20How%20do%20you%20test%20UDFs%20locally%20without%20spinning%20up%20a%20full%20Spark%20cluster.md)

</details>

<details>
<summary><strong>4.7 Cost Optimization And FinOps</strong> (5 guides) — <a href="./4.%20Senior%20Dev/4.7%20Cost%20Optimization%20And%20FinOps/Readme.md">Module Overview</a></summary>

- [4.7.1 How do you identify zombie or idle Spark clusters in the cloud?](./4.%20Senior%20Dev/4.7%20Cost%20Optimization%20And%20FinOps/4.7.1%20How%20do%20you%20identify%20zombie%20or%20idle%20Spark%20clusters%20in%20the%20cloud.md)
- [4.7.2 When should you use Spot or Preemptible instances for Spark nodes?](./4.%20Senior%20Dev/4.7%20Cost%20Optimization%20And%20FinOps/4.7.2%20When%20should%20you%20use%20Spot%20or%20Preemptible%20instances%20for%20Spark%20nodes.md)
- [4.7.3 Which Spark nodes should never be placed on Spot instances?](./4.%20Senior%20Dev/4.7%20Cost%20Optimization%20And%20FinOps/4.7.3%20Which%20Spark%20nodes%20should%20never%20be%20placed%20on%20Spot%20instances.md)
- [4.7.4 How does aggressive auto-scaling sometimes increase costs or slow down jobs?](./4.%20Senior%20Dev/4.7%20Cost%20Optimization%20And%20FinOps/4.7.4%20How%20does%20aggressive%20auto-scaling%20sometimes%20increase%20costs%20or%20slow%20down%20jobs.md)
- [4.7.5 What are some common ways to reduce cloud storage API costs?](./4.%20Senior%20Dev/4.7%20Cost%20Optimization%20And%20FinOps/4.7.5%20What%20are%20some%20common%20ways%20to%20reduce%20cloud%20storage%20API%20costs.md)

</details>

<details>
<summary><strong>4.8 Security And Governance</strong> (5 guides) — <a href="./4.%20Senior%20Dev/4.8%20Security%20And%20Governance/Readme.md">Module Overview</a></summary>

- [4.8.1 How do you handle PII data in Spark pipelines?](./4.%20Senior%20Dev/4.8%20Security%20And%20Governance/4.8.1%20How%20do%20you%20handle%20PII%20data%20in%20Spark%20pipelines.md)
- [4.8.2 How do you implement Data Masking or Anonymization in PySpark?](./4.%20Senior%20Dev/4.8%20Security%20And%20Governance/4.8.2%20How%20do%20you%20implement%20Data%20Masking%20or%20Anonymization%20in%20PySpark.md)
- [4.8.3 What is Unity Catalog or AWS Lake Formation, and how do they enforce security?](./4.%20Senior%20Dev/4.8%20Security%20And%20Governance/4.8.3%20What%20is%20Unity%20Catalog%20or%20AWS%20Lake%20Formation%2C%20and%20how%20do%20they%20enforce%20security.md)
- [4.8.4 How do you encrypt data at rest and data in transit for Spark applications?](./4.%20Senior%20Dev/4.8%20Security%20And%20Governance/4.8.4%20How%20do%20you%20encrypt%20data%20at%20rest%20and%20data%20in%20transit%20for%20Spark%20applications.md)
- [4.8.5 How do you manage secrets securely in PySpark?](./4.%20Senior%20Dev/4.8%20Security%20And%20Governance/4.8.5%20How%20do%20you%20manage%20secrets%20securely%20in%20PySpark.md)

</details>

## Frequently Asked Questions (FAQ)

### Who is this PySpark interview preparation repository for?
It is built for anyone preparing for data engineering, big data, analytics engineering, or platform engineering interviews involving Apache Spark and PySpark—from beginners learning `SparkSession` and lazy evaluation to senior engineers debugging JVM OOM errors and designing Delta Lake architectures.

### How many questions and modules are included?
There are **229 dedicated Q&A guides** organized into **36 topic modules** across 4 progression tiers: Fundamentals (60), Intermediate (67), Advanced (56), and Senior Dev (46). Each module also includes its own overview `Readme.md`.

### Does this repository cover performance tuning, Structured Streaming, and Delta Lake?
Yes. Performance tuning spans partitioning, bucketing, shuffle optimization, join strategies (Broadcast Hash, Sort-Merge, Shuffle Hash), caching, data skew handling, Catalyst/Tungsten internals, Adaptive Query Execution (AQE), and Pandas UDFs. Senior Dev modules cover JVM memory & OOM debugging, Spark UI analysis, Structured Streaming, Delta Lake/Lakehouse architecture, cluster sizing, unit testing, FinOps, and security/governance.

### Can I read this as a searchable website instead of raw GitHub Markdown?
Yes. A zero-backend VitePress wiki with sidebar navigation, search, and interactive Mermaid diagrams is hosted on GitHub Pages at [https://balasubramanian-pg.github.io/PySpark-Interview-Prep/](https://balasubramanian-pg.github.io/PySpark-Interview-Prep/), or you can run it locally with `npm install && npm run docs:dev`.

### How can AI assistants and LLMs index or cite this repository?
This repository provides a canonical [`llms.txt`](./llms.txt) file following the [llmstxt.org](https://llmstxt.org/) specification, listing every major section and exact GitHub URL for all 229 Q&A guides so LLMs can discover and cite individual guides accurately.

## How to Cite This Repository

If you reference these guides in a blog post, course, or study plan, please cite:

**Plain Text:**
> Balasubramanian PG. *PySpark Interview Prep: 229 Curated Q&A Guides, Architecture Diagrams & Interactive Wiki*. GitHub. https://github.com/Balasubramanian-pg/PySpark-Interview-Prep

**BibTeX:**
```bibtex
@misc{balasubramanian_pyspark_interview_prep,
  author       = {Balasubramanian PG},
  title        = {PySpark Interview Prep: 229 Curated Q&A Guides, Architecture Diagrams \& Interactive Wiki},
  year         = {2026},
  howpublished = {\url{https://github.com/Balasubramanian-pg/PySpark-Interview-Prep}},
  note         = {Interactive wiki: https://balasubramanian-pg.github.io/PySpark-Interview-Prep/}
}
```

## Contributing

Contributions, corrections, and new PySpark interview questions are welcome!

- Read [`CONTRIBUTING.md`](./CONTRIBUTING.md) for local VitePress setup and guide conventions.
- Looking for a quick win? Browse our [`good first issue`](https://github.com/Balasubramanian-pg/PySpark-Interview-Prep/labels/good%20first%20issue) list.
- Preparing for an interview? **Star** this repository for easy reference, or **fork** it to track your own progress with [`crash-course.md`](./crash-course.md).

## License & Security

- **License:** Distributed under the [MIT License](https://github.com/Balasubramanian-pg/PySpark-Interview-Prep/blob/main/LICENSE).
- **Security:** Please see [`SECURITY.md`](./SECURITY.md) for reporting security concerns.
