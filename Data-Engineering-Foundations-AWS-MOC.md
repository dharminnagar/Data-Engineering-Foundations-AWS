---
title: "Data Engineering Foundations on AWS — Map of Content"
tags:
  - research
  - moc
  - aws-foundations
date: 2026-05-06
sources:
  - "Data Engineering on AWS - Foundations | Coursera — https://www.coursera.org/learn/data-engineering-on-aws-foundations"
  - "AWS Prescriptive Guidance: Data Engineering Principles — https://docs.aws.amazon.com/prescriptive-guidance/latest/modern-data-centric-use-cases/data-engineering-principles.html"
  - "Build an ETL Pipeline Using S3, Glue, and Redshift — https://docs.aws.amazon.com/prescriptive-guidance/latest/patterns/build-an-etl-service-pipeline-to-load-data-incrementally-from-amazon-s3-to-amazon-redshift-using-aws-glue.html"
  - "AWS Security Best Practices — https://aws.amazon.com/security/best-practices/"
  - "AWS Well-Architected Framework — https://docs.aws.amazon.com/wellarchitected/latest/userguide/"
  - "AWS Lambda Integration Guide — https://www.bacancytechnology.com/blog/integrating-aws-lambda-with-rds-and-dynamodb"
  - "AWS Data Engineering on Pluralsight — https://www.pluralsight.com/paths/aws-certified-data-engineer-associate-dea-c01"
  - "Dagster: Data Engineering on AWS — https://dagster.io/learn/data-engineering-on-aws"
---

# Data Engineering Foundations on AWS

## Overview

Data engineering on AWS involves designing, building, and maintaining the systems that make data available for analytics and decision-making. The field has evolved into a sophisticated discipline combining software engineering practices (version control, testing, CI/CD), cloud infrastructure expertise, and domain knowledge about data systems. AWS provides a comprehensive suite of services for every stage of data engineering: data ingestion (S3, API connectors), storage (S3, RDS, DynamoDB, Redshift), transformation (Glue, Lambda, EMR), orchestration (MWAA), and monitoring (CloudWatch). Modern data engineering on AWS emphasizes serverless architecture (reducing operational burden), infrastructure as code (reproducibility and auditability), security and compliance (IAM, encryption, audit trails), and cost optimization (choosing appropriate services and right-sizing resources).

## Notes in this folder

| Note | What it covers |
|---|---|
| [[Data-Engineer-Role-And-Responsibilities]] | The data engineer's role, responsibilities, and how they work with other personas to enable data-driven organizations |
| [[Data-Architecture-And-Storage]] | Designing data architectures, the medallion pattern, and selecting appropriate AWS storage services (S3, RDS, DynamoDB, Redshift) |
| [[ETL-Pipelines-And-AWS-Glue]] | Building ETL pipelines using AWS Glue, the Data Catalog, and serverless transformation |
| [[Data-Warehousing-With-Redshift]] | Amazon Redshift for analytical workloads, table design, and optimizing query performance |
| [[AWS-Serverless-Data-Architecture]] | Serverless services (Lambda, S3, DynamoDB, Kinesis) and composing them into scalable data systems |
| [[Data-Security-And-IAM]] | Implementing security through IAM, encryption, access controls, and compliance |
| [[Infrastructure-As-Code]] | Using Terraform, CloudFormation, and AWS SAM to define and version infrastructure |
| [[Data-Orchestration-And-Automation]] | Apache Airflow and AWS MWAA for orchestrating complex data workflows |
| [[Key-Quotes]] | Verbatim quotes from sources organized by topic |
| [[Mindmap]] | Visual overview of core concepts and their relationships |

## Mindmap

```mermaid
mindmap
  root((AWS Data Engineering))
    Role & Responsibilities
      Data Engineer Work
      Data Discovery
      Pipeline Design
    Architecture Patterns
      Data Lake (Bronze-Silver-Gold)
      Data Warehouse
      Hybrid Architectures
      Storage Selection
    Data Integration
      ETL Pipelines
      AWS Glue
      Data Catalog
      Format Optimization
    Data Warehousing
      Amazon Redshift
      Table Design
      Query Optimization
      Workload Management
    Serverless Architecture
      Lambda
      DynamoDB
      S3
      Kinesis Streams
    Orchestration
      Apache Airflow
      AWS MWAA
      Workflow Automation
      Error Handling
    Security & Governance
      IAM Roles
      Encryption
      Access Controls
      Audit Trails
    Infrastructure & DevOps
      Infrastructure as Code
      Terraform & CloudFormation
      CI/CD Pipelines
      Version Control
```

## Key insights from this research

- **Data engineering is a distinct discipline** — Different from data science (analytics/insights) and software engineering. Data engineers focus on reliable, scalable systems that make data available. Specialization matters: software engineers can't easily become data engineers and vice versa.

- **Architectural patterns matter more than tools** — The medallion architecture (Bronze-Silver-Gold) provides a framework that works across organizations. Tool choices (Glue vs. Lambda, Redshift vs. Athena) depend on specific use cases, but architectural principles transcend individual tools.

- **Serverless is the default for new data systems** — Serverless services (S3, Glue, Lambda, DynamoDB) eliminate infrastructure operations, reducing team burden. Traditional approaches (managing Spark clusters) are increasingly legacy.

- **Infrastructure as Code enables velocity and reliability** — IaC makes infrastructure visible, testable, and reproducible. This is foundational to modern data engineering practice, not optional.

- **Security must be designed in** — Retrofitting security is expensive. Well-designed systems incorporate security from the start: IAM roles, encryption by default, audit trails. Compliance is easier with security-first design.

- **Orchestration prevents brittleness** — Without orchestration, complex pipelines are fragile. MWAA and Apache Airflow make workflows reliable, visible, and debuggable.

- **Cost optimization requires conscious design** — Resource choices (node types, storage tiers, partition strategies) dramatically affect costs. Organizations that think about cost during design avoid expensive mistakes later.

## Open questions

- What emerging technologies (dbt, Fivetran, Dataflow) are changing how data engineers build pipelines?
- How do data engineering practices differ in real-time versus batch-only systems?
- What strategies enable scaling data teams—how do platforms like data mesh architecture change data engineering?
- How are data quality and testing implemented in production data systems?
- What does the evolution from data engineer to data architect or platform engineer look like?

## Sources used

| Source | Type | Link |
|---|---|---|
| Data Engineering on AWS - Foundations (Coursera) | Course | [Coursera Link](https://www.coursera.org/learn/data-engineering-on-aws-foundations) |
| AWS Prescriptive Guidance: Data Engineering Principles | Web (agent-found) | [AWS Link](https://docs.aws.amazon.com/prescriptive-guidance/latest/modern-data-centric-use-cases/data-engineering-principles.html) |
| Build S3-Glue-Redshift ETL Pipeline | Web (agent-found) | [AWS Link](https://docs.aws.amazon.com/prescriptive-guidance/latest/patterns/build-an-etl-service-pipeline-to-load-data-incrementally-from-amazon-s3-to-amazon-redshift-using-aws-glue.html) |
| AWS Data Engineering Best Practices | Web (agent-found) | [Dagster Link](https://dagster.io/learn/data-engineering-on-aws) |
| AWS Data Engineering on AWS 2024-2025 Overview | Web (agent-found) | [Pluralsight Link](https://www.pluralsight.com/paths/aws-certified-data-engineer-associate-dea-c01) |
| Lambda, RDS, DynamoDB Integration Guide | Web (agent-found) | [Bacancy Link](https://www.bacancytechnology.com/blog/integrating-aws-lambda-with-rds-and-dynamodb) |
| AWS Best Practices for Data-Centric Architecture | Web (agent-found) | [AWS Link](https://docs.aws.amazon.com/prescriptive-guidance/latest/modern-data-centric-use-cases/introduction.html) |
| AWS Security Best Practices | Web (agent-found) | [AWS Link](https://aws.amazon.com/security/best-practices/) |
