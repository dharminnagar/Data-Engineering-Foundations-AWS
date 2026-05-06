---
title: "Data Warehousing with Redshift"
tags:
  - data-engineering
  - aws-foundations
  - data-warehouse
date: 2026-05-06
related:
  - "[[Data-Architecture-And-Storage]]"
  - "[[ETL-Pipelines-And-AWS-Glue]]"
  - "[[AWS-Serverless-Data-Architecture]]"
source-count: 3
---

# Data Warehousing with Redshift

## What it is

Amazon Redshift is a fully managed, petabyte-scale data warehouse service optimized for analytical queries on large datasets. Unlike transactional databases (RDS) designed for fast individual record lookups and updates, data warehouses like Redshift are designed for complex analytical queries that scan millions or billions of rows, compute aggregations, and return results in seconds. Redshift uses columnar storage (storing data by column rather than row), which compresses data dramatically and makes analytical queries efficient. It processes data distributed across multiple nodes, enabling parallelized query execution.

A data warehouse is the endpoint for ETL pipelines. Operational data (transactions, customer interactions, inventory updates) flows through ETL pipelines and lands in a data warehouse where it's organized and optimized for analysis. Analytics teams (business analysts, data scientists, BI tools) then query the warehouse to understand business metrics, find trends, and support decision-making. Redshift stores carefully organized, aggregated, business-ready data—the "Gold" layer in a medallion architecture.

Redshift differs from data lakes (S3 with Parquet files queried via Athena) in structure and query optimization. While data lakes offer flexibility (raw data is preserved for re-processing), Redshift offers performance (queries are optimized through careful table design). Often, organizations use both: data lakes as flexible storage with Redshift as a performant analysis layer.

## How it works

Redshift clusters consist of multiple compute nodes connected by high-speed network interconnects. A leader node coordinates query execution, while compute nodes process data in parallel. Data is distributed across compute nodes using a distribution key—when a new row arrives, Redshift assigns it to a compute node based on the distribution key value. Queries execute in parallel across all compute nodes, each processing its subset of data, with results aggregated by the leader node.

Table design in Redshift determines query performance. The distribution key (which column(s) determine placement on compute nodes) should be chosen so that queries don't require shuffling data across nodes. The sort key (how data is physically ordered on disk) should match common query filters, enabling efficient scanning. Compression encoding (gzip, delta, etc.) reduces storage and improves performance. A poorly designed table (wrong distribution key, no sort key, inappropriate compression) runs slowly despite Redshift's powerful infrastructure.

Workload management (WLM) allows administrators to allocate resources to different query types. Analytics queries might get more resources; operational queries might get less. Short Query Acceleration (SQA) fast-tracks simple queries to quick-return queues. Concurrency scaling automatically provisions additional nodes when query queues exceed thresholds, enabling predictable performance even under variable load.

Redshift integrates with data lakes through Redshift Spectrum—the ability to query Parquet data in S3 directly without loading into Redshift. A data engineer might load hot data (frequently accessed) into Redshift and keep cold data (rarely accessed) in S3. Queries seamlessly read from both.

## Why it matters

Analytical performance directly impacts decision speed. A dashboard query that runs in 30 seconds enables near real-time monitoring; a query requiring 10 minutes is unusable for dynamic exploration. Redshift's columnar architecture and optimization ensures analytical queries complete quickly, enabling rapid decision-making.

Data warehouses enforce consistency. All analytics teams querying Redshift see consistent numbers for key metrics. Without a centralized warehouse, different teams might compute metrics differently, leading to conflicting business numbers. A data warehouse is the "single source of truth" for organizational analytics.

Cost efficiency emerges from consolidating analytics infrastructure. Without a data warehouse, organizations might run separate databases for different teams' needs, duplicating data and infrastructure. A centralized warehouse reduces duplication and infrastructure costs.

Redshift enables sophisticated analytics that operational databases cannot support. Complex joins across many tables, aggregations across billions of rows, and advanced analytics (window functions, statistical functions) are slow in transactional databases but efficient in Redshift.

## Concrete examples

**Example 1: E-commerce Analytics Warehouse**
A retailer loads daily sales transactions into Redshift, with distribution key on customer_id and sort key on transaction_date. This enables efficient queries like "total sales by customer" or "customer transactions in the last 30 days". Additional dimension tables (customer, product, region) are loaded with full refresh nightly. Analysts query Redshift to monitor sales trends, identify high-value customers, and analyze promotional effectiveness. Because queries run in seconds, analysts can explore interactively—filtering to a product category, drilling down to a region, etc.

**Example 2: IoT Data Warehouse**
An industrial company ingests sensor data from thousands of machines. Raw data (millions of readings daily) is stored in S3 (Parquet format) for archival. Aggregated metrics (hourly averages, error rates per machine) are loaded into Redshift. Engineers query Redshift to detect anomalies, identify equipment failures early, and optimize maintenance schedules. Historical sensor readings in S3 are available for ad-hoc analysis if needed, but regular monitoring queries hit Redshift.

**Example 3: Multi-tenant Analytics**
A SaaS company serves multiple customers who each need analytics dashboards. They design Redshift with a distribution key on customer_id—each customer's data concentrates on specific compute nodes. When a customer runs a dashboard query, it's fast because data is collocated. Access controls ensure customers see only their data. This design enables cost-efficient multi-tenancy where one Redshift cluster serves many customers.

## Evidence from sources

AWS prescriptive guidance explicitly documents the S3-Glue-Redshift pattern, describing Redshift as the target for loading processed data from ETL pipelines. AWS documentation emphasizes that Redshift is "petabyte-scale" and optimized for analytical queries, with guidance on choosing distribution keys, sort keys, and compression encoding. The course identifies data warehousing as a core AWS service.

The Coursera course learning outcomes explicitly include data warehousing services. Redshift handles the analytical workload that operationally-focused services like RDS cannot efficiently support. AWS documentation covers workload management and query optimization, emphasizing that infrastructure alone doesn't ensure good performance—careful table design is essential.

> "Amazon Redshift is a fully managed, petabyte-scale data warehouse. With Redshift, you can query petabytes of structured and semi-structured data using standard SQL."
> — AWS Redshift Documentation

## Connections to other concepts

- [[Data-Architecture-And-Storage]] — Redshift implements the Gold layer in medallion architecture
- [[ETL-Pipelines-And-AWS-Glue]] — Glue loads data into Redshift
- [[AWS-Serverless-Data-Architecture]] — Redshift Spectrum enables querying S3 data
- [[Data-Security-And-IAM]] — Access controls in Redshift enforce data security

## Common misconceptions

- **Misconception:** Redshift is just a "data lake plus query engine."
  **Reality:** Redshift is fundamentally different—columnar storage, distribution keys, sort keys, and workload management are specifically optimized for analytical performance.

- **Misconception:** Any table design works in Redshift; performance comes from infrastructure.
  **Reality:** Table design (distribution key, sort key, compression) dramatically impacts performance. Poor design makes even large clusters slow.

- **Misconception:** Redshift replaces databases like RDS.
  **Reality:** Redshift and RDS serve different purposes—RDS handles operational transactions; Redshift handles analytics. Both are needed.

## Questions to explore

- How is data warehousing different architecturally from a large relational database?
- What strategies enable real-time analytics in Redshift?
- How do data warehouses handle schema changes as requirements evolve?
