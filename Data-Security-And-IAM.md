---
title: "Data Security and IAM"
tags:
  - data-engineering
  - aws-foundations
  - security
date: 2026-05-06
related:
  - "[[Data-Architecture-And-Storage]]"
  - "[[Infrastructure-As-Code]]"
  - "[[Data-Orchestration-And-Automation]]"
source-count: 3
---

# Data Security and IAM

## What it is

Data security encompasses protecting data from unauthorized access, ensuring data integrity, and maintaining confidentiality and compliance. In AWS, security is implemented through multiple layers: network security (VPCs, security groups), identity and access control (IAM), encryption (in transit and at rest), and monitoring/auditing. AWS Identity and Access Management (IAM) is the primary mechanism for controlling who can access what resources.

IAM works on a principle: explicitly grant minimal permissions needed for each user or service to function. A data engineer might have permission to read S3 data and run Glue jobs, but not delete data or modify security policies. A Glue job might have permission to read from S3 and write to Redshift, but not access other services. This principle of least privilege minimizes damage if credentials are compromised.

In data systems, security affects multiple dimensions: who can read which data, what transformations are allowed, who can modify pipelines, and whether data is encrypted. Data engineers design systems where security is built-in, not an afterthought. This includes designing table schemas with access controls, encrypting data, logging access, and auditing changes.

## How it works

IAM consists of identities (users, roles, groups) and policies that grant permissions. A policy document specifies which actions (e.g., "s3:GetObject" to read S3 objects) are allowed on which resources (e.g., "arn:aws:s3:::my-data-bucket/*" for objects in a specific bucket). When a user or service attempts an action, AWS checks their policies. If the policy allows the action on that resource, it succeeds; otherwise, it fails.

In data systems, IAM roles are assigned to services. A Glue job has a role that grants permission to read S3 data and write to Redshift, but not delete S3 data or modify job definitions. An RDS database has a role controlling what it can access. Users assume roles to perform specific functions. This granular control prevents over-privileged access.

Encryption protects data at rest (stored on disk) and in transit (moving between systems). S3 encrypts objects by default using AWS-managed keys. RDS and Redshift support encryption at rest. TLS encrypts data in transit. For highly sensitive data, customers can manage their own encryption keys (Customer Master Keys in KMS), controlling who can decrypt data.

Monitoring and auditing create accountability. CloudTrail logs all API actions (who accessed what, when, what they did). CloudWatch logs application logs. These logs enable detecting unusual access patterns (someone accessing data outside their role) or diagnosing issues.

Secrets Manager stores and rotates sensitive credentials (database passwords, API keys). Applications fetch secrets from Secrets Manager rather than hardcoding them. Secrets are encrypted, and access is logged.

## Why it matters

Data breaches are expensive, damaging to reputation, and create legal liability. Security isn't optional—it's fundamental. Regulations like GDPR, HIPAA, and SOC 2 require organizations to demonstrate data security and access controls. Compliance audits verify that security controls are in place.

Insider threats are real. Employees or contractors with excessive access can accidentally or intentionally leak data. Limiting access to only needed resources reduces this risk. Auditing logs reveal if unauthorized access occurs.

Data integrity requires ensuring only authorized modifications happen. Without proper access controls, anyone could modify critical data (customer records, financial data), creating unreliable systems. Access controls and monitoring ensure integrity.

From an operational standpoint, security reduces incidents. Properly designed security means fewer breaches, less incident response, and less customer impact.

## Concrete examples

**Example 1: Multi-team Data Access**
A company has finance, marketing, and engineering teams needing different data access. IAM roles ensure:
- Finance team can read financial transaction data in Redshift and S3, cannot delete data
- Marketing team can read customer and campaign data, cannot read financial data
- Engineering team can read operational logs, cannot access financial or customer data
- Data engineers can manage pipelines but cannot access raw customer data
This prevents accidental or malicious unauthorized access.

**Example 2: Service-to-Service Authentication**
A Lambda function needs to read from S3 and write to Redshift. Rather than hardcoding AWS access keys (dangerous—if exposed, credentials are leaked), an IAM role is assigned to the Lambda function with specific permissions. The Lambda runtime automatically provides temporary credentials. When credentials are rotated (automatically by AWS), the Lambda function continues working without code changes.

**Example 3: Compliance and Auditing**
A healthcare company storing patient data must comply with HIPAA (Health Insurance Portability and Accountability Act). They configure:
- Encryption of patient data at rest and in transit
- IAM controls restricting patient data access to authorized personnel only
- CloudTrail logging all access to patient data
- Regular audits confirming only authorized users access patient data
This creates audit trails proving compliance.

## Evidence from sources

AWS prescriptive guidance emphasizes that security is a core principle of modern data architectures. The Coursera course identifies "security controls" and "authentications" as core learning areas. AWS documentation covers IAM, encryption, and monitoring extensively. The S3-Glue-Redshift pattern includes specific security guidance: storing credentials in Secrets Manager, creating IAM service roles with minimal permissions, and logging all access.

AWS's shared responsibility model clarifies that AWS provides secure infrastructure, but customers are responsible for IAM policies, encryption key management, and access control. This places security responsibility on data engineers and architects.

> "Security in AWS is a shared responsibility. AWS secures the infrastructure; you secure identity and access, encryption, and monitoring."
> — AWS Security Best Practices

## Connections to other concepts

- [[Data-Architecture-And-Storage]] — Data organization must respect security boundaries
- [[Infrastructure-As-Code]] — Security policies are defined as code and version-controlled
- [[ETL-Pipelines-And-AWS-Glue]] — Pipelines require secure access to data sources
- [[Data-Orchestration-And-Automation]] — Automated systems need proper IAM roles

## Common misconceptions

- **Misconception:** AWS handles all security; we don't need to worry about it.
  **Reality:** AWS provides infrastructure security. You must implement identity controls, encryption policies, and monitoring.

- **Misconception:** Giving everyone broad permissions is simpler than fine-grained access control.
  **Reality:** Least privilege access is simpler operationally—it prevents accidental modifications and limits breach impact.

- **Misconception:** Encryption makes systems slow.
  **Reality:** AWS services encrypt by default with minimal performance impact. Security and performance aren't in conflict.

## Questions to explore

- How do organizations handle credential rotation across multiple services?
- What auditing strategies detect suspicious access patterns?
- How is security maintained in multi-tenant data systems?
