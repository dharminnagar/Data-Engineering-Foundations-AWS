---
title: "Infrastructure as Code"
tags:
  - data-engineering
  - aws-foundations
  - devops
date: 2026-05-06
related:
  - "[[Data-Architecture-And-Storage]]"
  - "[[Data-Orchestration-And-Automation]]"
  - "[[Data-Security-And-IAM]]"
source-count: 3
---

# Infrastructure as Code

## What it is

Infrastructure as Code (IaC) means defining infrastructure (servers, databases, networks, security policies) using code rather than manual configuration. Instead of clicking AWS console buttons to create resources, engineers write configuration files (Terraform, CloudFormation, CDK) that describe desired infrastructure. These files are version-controlled, code-reviewed, and deployed like application code. This brings software engineering practices to infrastructure—reproducibility, auditability, and automation.

IaC solves critical infrastructure problems. Manually created infrastructure is hard to replicate—recreating an entire system for disaster recovery is error-prone. Without IaC, infrastructure knowledge lives in someone's head or undocumented steps. IaC makes infrastructure visible and maintainable. Changes are code-reviewed before deployment, preventing mistakes. Infrastructure changes are audited—you can see who changed what and when.

Tools like Terraform (cloud-agnostic) and CloudFormation (AWS-specific) allow describing infrastructure declaratively—specify desired state, and tools ensure actual infrastructure matches. AWS SAM (Serverless Application Model) simplifies infrastructure for serverless applications.

## How it works

Terraform works through a three-step cycle: write (define infrastructure in .tf files), plan (Terraform computes what will change), and apply (Terraform creates or modifies resources). For example, defining an S3 bucket with encryption in Terraform:

```hcl
resource "aws_s3_bucket" "data_lake" {
  bucket = "my-data-lake"
  server_side_encryption_configuration {
    rule {
      apply_server_side_encryption_by_default {
        sse_algorithm = "AES256"
      }
    }
  }
}
```

Running `terraform apply` creates the bucket with specified encryption. If requirements change (e.g., adding versioning), the configuration is updated, and `terraform apply` modifies the bucket. History is tracked—version control shows what changed and why.

CloudFormation is AWS's native IaC service, using JSON or YAML templates. CDK (Cloud Development Kit) allows writing infrastructure in programming languages (Python, TypeScript), providing more flexibility. SAM simplifies CloudFormation for serverless applications.

IaC enables reproducibility. To deploy the same infrastructure to multiple environments (development, staging, production), the same Terraform code is applied with different variables. A developer can easily spin up a complete development environment locally or in a separate AWS account.

IaC enables collaboration. Infrastructure changes go through code review before deployment, just like application code. Teams maintain shared infrastructure templates, preventing duplicative work.

## Why it matters

IaC dramatically improves velocity. Deploying new infrastructure takes minutes (running `terraform apply`) instead of hours (manual configuration). Scaling infrastructure is automated—adding compute capacity is a code change, not manual provisioning.

Reliability improves through repeatability. Disaster recovery becomes feasible—infrastructure can be recreated automatically from code. Mistakes are prevented through code review. Rollbacks are possible—previous versions of infrastructure are in version control.

Cost control is enabled through visibility. IaC makes resource creation explicit—no surprise "orphaned" resources consuming money. Teams can audit infrastructure costs by code review.

Compliance and governance are enforceable. IaC templates can enforce security policies (encryption mandatory, open security groups forbidden). Compliance audits can examine code-controlled infrastructure.

## Concrete examples

**Example 1: Environment Parity**
A data team maintains development, staging, and production environments. Rather than manually configuring each, IaC defines a single infrastructure template. Environment-specific variables (database size, number of compute nodes) are parameterized. The same Terraform code creates consistent infrastructure across all environments. When a bug is fixed in development, confidence is high that the same fix works in production because infrastructure is identical.

**Example 2: Infrastructure Versioning and Rollback**
A data engineer modifies Redshift configuration in code, reducing node count to save costs. After deployment, performance degradation is observed. Git history shows the change. Rolling back is one command—revert the code commit, reapply Terraform, and infrastructure is restored.

**Example 3: Compliance-Enforced Security**
A compliance team creates Terraform modules ensuring security standards (encryption mandatory, logging enabled, public access forbidden). Data engineers build infrastructure from these modules, inheriting security controls. Security is built-in rather than retrofitted. Compliance audits examine code, verifying standards are followed.

## Evidence from sources

The Coursera course identifies IaC tools (Terraform, CloudFormation, AWS SAM) as core learning areas. AWS prescriptive guidance emphasizes reproducibility as a core principle—IaC enables this. AWS documentation for the ETL pattern explicitly provides Terraform code for the entire architecture, demonstrating that infrastructure is code.

AWS considers IaC fundamental to modern DevOps practices. The course lists "infrastructure as code (IaC) tools used by data engineers on AWS" as a learning outcome, reflecting that IaC is essential, not optional.

> "Infrastructure as Code enables organizations to treat infrastructure with the same rigor as application code. Changes are reviewed, version-controlled, and automated."
> — AWS Well-Architected Framework

## Connections to other concepts

- [[Data-Architecture-And-Storage]] — IaC defines data architecture and storage systems
- [[Data-Security-And-IAM]] — IAM policies are defined in IaC
- [[Data-Orchestration-And-Automation]] — Pipeline infrastructure is defined in IaC
- [[ETL-Pipelines-And-AWS-Glue]] — Glue job definitions can be defined in IaC

## Common misconceptions

- **Misconception:** IaC is only for operations/DevOps teams.
  **Reality:** Data engineers use IaC to define data infrastructure—pipelines, databases, warehouses.

- **Misconception:** IaC is complex and not worth the effort.
  **Reality:** IaC has learning curve, but pays back quickly. After initial setup, deployment is faster and more reliable.

- **Misconception:** Using AWS console is faster than IaC.
  **Reality:** Console is faster for one-off changes, but IaC is faster for multi-environment or frequent changes. IaC scales better.

## Questions to explore

- How do teams balance infrastructure flexibility with standardization through IaC?
- What strategies manage IaC for multi-account, multi-region deployments?
- How is IaC tested before production deployment?
