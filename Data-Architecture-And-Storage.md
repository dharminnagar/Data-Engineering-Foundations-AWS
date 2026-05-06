---
title: "Data Architecture and Storage"
tags:
  - data-engineering
  - aws-foundations
  - architecture
date: 2026-05-06
related:
  - "[[Data-Engineer-Role-And-Responsibilities]]"
  - "[[ETL-Pipelines-And-AWS-Glue]]"
  - "[[Data-Warehousing-With-Redshift]]"
source-count: 4
---

# Data Architecture and Storage

## What it is

Data architecture is the blueprint for how an organization collects, stores, processes, and delivers data. It encompasses the overall design of data systems, including which storage technologies to use, how to organize data, what pipelines to build, and how data flows through the organization. A well-designed data architecture balances competing concerns: cost efficiency, performance, reliability, security, and maintainability. AWS offers multiple storage and database services, each optimized for different use cases, and selecting the right combination is a core responsibility of data engineers.

Modern data architecture often follows the medallion pattern, also called the data lake architecture, which organizes data into three layers. The Bronze layer contains raw, unprocessed data exactly as it arrives from source systems—unaltered, unvalidated, and potentially in different formats. The Silver layer contains cleaned, validated, and enriched data that has been processed according to business rules. The Gold layer contains highly aggregated, business-ready data optimized for specific use cases. This layered approach enables flexibility; raw data is preserved for re-processing, while aggregated data is optimized for performance.

AWS provides diverse storage options for each layer. Amazon S3 serves as the primary data lake storage, offering unlimited scalability and cost-effective object storage. For structured data requiring ACID transactions and complex queries, Amazon RDS provides relational databases (PostgreSQL, MySQL, Oracle). For high-throughput, low-latency key-value access, DynamoDB offers serverless NoSQL. For graph data, Neptune is available. For data warehousing at scale, Redshift provides petabyte-scale analytics. Choosing among these services requires understanding data characteristics, access patterns, and performance requirements.

## How it works

Data architecture design begins with understanding data sources and requirements. Engineers catalog available data sources (databases, APIs, logs, streams, files), understand their schema and volume, and assess update frequency. For structured, transactional data with complex relationships, RDS is appropriate—it provides relational integrity, ACID guarantees, and powerful SQL querying. For unstructured or semi-structured data with simple access patterns, S3 is cost-effective and scalable.

The medallion architecture implementation works as follows: data arrives into the Bronze layer (S3 with original format preserved), transformation jobs move cleaned data to the Silver layer (S3 with consistent schema, validated), and aggregation jobs create business tables in the Gold layer (S3 or Redshift for high-performance access). This design enables reproducibility—if business logic changes, engineers can replay transformations from the Bronze layer. Data lineage is clear: every Gold layer table can be traced back to its source.

Performance optimization in data architecture involves careful choices about partitioning, compression, and indexing. In S3, data is partitioned (organized in folders) by common query dimensions—often by date, region, or customer. This allows queries to scan only relevant data rather than entire datasets. Parquet format compresses data efficiently while remaining queryable. In Redshift, distribution keys and sort keys are chosen to optimize common query patterns. DynamoDB partition and sort keys must be designed to avoid hot partitions where some keys receive disproportionate traffic.

Cost optimization is integral to architecture design. S3 offers storage tiers—Standard for frequently accessed data, Infrequent Access for rarely accessed, Glacier for archival. Redshift offers different node types optimized for different workloads. Using appropriate tiers, pruning unnecessary data, and right-sizing compute resources keeps costs reasonable. A poorly architected system with inefficient partitioning or unnecessary copying of data can incur high cloud costs.

## Why it matters

Data architecture directly impacts organizational capability. A well-architected system enables fast analytics and experimentation; teams can run queries quickly and explore data flexibly. Poor architecture leads to slow queries, frustration, and expensive compute costs. Architecture decisions made early in a project compound over time; changing architecture after years of data accumulation is extremely costly.

Architecture also affects reliability and compliance. Choosing appropriate backup and replication strategies for each data store ensures data durability. Organizing data with proper access controls enables compliance with regulations like GDPR. A system without clear data lineage and governance makes compliance audits extremely difficult.

From a technical standpoint, architecture affects what's possible. A system designed only for batch analytics cannot support real-time requirements. A system designed without considering data quality early struggles with poor data problems later. Architects who think ahead about these concerns prevent expensive rework.

## Concrete examples

**Example 1: E-commerce Data Lake**
An e-commerce company designs a data lake on S3 with Bronze-Silver-Gold layers. Bronze contains raw logs from web servers (Apache JSON logs), transactional data from the order database (CSV), and product catalog data (XML). Silver layer contains cleaned web logs in Parquet format partitioned by date and hour, relational tables built from the order database, and normalized product data. Gold layer contains aggregated tables: daily sales by product category, customer purchase patterns, and inventory forecasts. Queries against the Gold layer are fast because data is already aggregated and optimized. When a new analysis is needed, engineers can access Silver or Bronze layer data.

**Example 2: Real-time Event Processing**
A mobile app company needs to track user events (app opens, purchases, errors) and respond in real-time with personalization. They use a hybrid architecture: Kinesis streams ingest events in real-time, Lambda functions enrich events and write to DynamoDB for fast lookup, and asynchronously write to S3 for archival. Redshift periodically ingests aggregated event summaries for analytics dashboards. This architecture enables low-latency personalization (DynamoDB) while preserving full event history (S3) for analysis.

**Example 3: Machine Learning Feature Store**
A company building ML models needs a centralized feature store—a system where computed features are stored and versioned. They design a Redshift table containing pre-computed features (click-through rate, user lifetime value, geographic region statistics), with version tracking. ML training pipelines fetch feature data from the version appropriate for each experiment, ensuring reproducibility. DynamoDB serves the online use case—inference requests fetch current feature values with millisecond latency.

## Evidence from sources

AWS prescriptive guidance emphasizes data architecture principles: flexibility (to support diverse use cases), reproducibility (infrastructure as code, version control), reusability (shared governed datasets), scalability (choosing configurations for any data load), and auditability (tracking lineage and dependencies). The AWS ETL pattern documentation illustrates a complete S3-Glue-Redshift architecture with explicit guidance on S3 bucket design, partitioning strategies, and security.

The Coursera course identifies "identifying common data architectures and appropriate AWS services" as a core learning outcome. This reflects that architecture selection is fundamental to data engineering work. The course also covers CI/CD and IaC tools, emphasizing that modern architecture is defined as code and version-controlled.

> "A well-designed data architecture balances flexibility, scalability, security, and cost efficiency. The medallion architecture—organizing data into Bronze, Silver, and Gold layers—provides a practical framework for building data lakes."
> — AWS Prescriptive Guidance: Modern Data-Centric Architecture

## Connections to other concepts

- [[ETL-Pipelines-And-AWS-Glue]] — Pipelines move data between architecture layers
- [[Data-Warehousing-With-Redshift]] — Redshift implements the Gold layer for many organizations
- [[AWS-Serverless-Data-Architecture]] — Serverless services (S3, Lambda, DynamoDB) enable modern architecture patterns
- [[Infrastructure-As-Code]] — Architecture is defined and versioned using IaC tools
- [[Data-Security-And-IAM]] — Data organization must respect security boundaries

## Common misconceptions

- **Misconception:** Data lakes are just big buckets of data on S3.
  **Reality:** Effective data lakes require careful organization (medallion pattern), metadata management (data catalogs), and governance. Without these, data lakes become data swamps.

- **Misconception:** A single data warehouse (Redshift) is sufficient for all needs.
  **Reality:** Different use cases require different storage technologies. Real-time personalization needs DynamoDB; data lake analytics needs S3; complex transactional systems need RDS.

- **Misconception:** Once data architecture is designed, it never changes.
  **Reality:** Requirements evolve, and architectures must adapt. Good architecture is modular and enables evolution without total rework.

## Questions to explore

- What are the tradeoffs between data lake (S3-based) and data warehouse (Redshift-based) architectures?
- How does data architecture differ for batch versus real-time use cases?
- What metadata management tools help organizations manage data lakes effectively?
