# Summary Report: Comparison of Cloud Services Across Major Providers

## Introduction

The three largest public cloud providers---Amazon Web Services (AWS),
Microsoft Azure, and Google Cloud Platform (GCP)---offer comprehensive
portfolios of cloud services. While their core offerings are broadly
equivalent, each provider differentiates itself through unique features,
architectural choices, and naming conventions.

This report examines the key similarities and differences between their
services, highlights unique capabilities, and analyzes how naming
conventions vary across platforms.

All providers support scalable, secure, pay-as-you-go infrastructure.

------------------------------------------------------------------------

## 1. Key Similarities and Differences

### 1.1 Compute Services

- Virtual Machines: AWS EC2, Azure Virtual Machines, Google Compute Engine 
- Containers: AWS EKS, Azure AKS, Google GKE
- Serverless: AWS Lambda, Azure Functions, Google Cloud Functions


All providers support on-demand VMs, managed Kubernetes, serverless
platforms, and auto-scaling. AWS offers the widest instance variety,
Azure integrates best with Windows, and Google emphasizes
container-native design.

------------------------------------------------------------------------

### 1.2 Storage Services

- Object: AWS S3, Azure Blob Storage, Google Cloud Storage
- Block: AWS EBS, Azure Managed Disks, Google Persistent Disk
- File: AWS EFS, Azure Files, Google Filestore


All platforms provide highly durable and scalable storage. AWS S3 is the
industry standard, Azure integrates well with enterprises, and Google
focuses on performance.

------------------------------------------------------------------------

### 1.3 Database Services

- Relational: AWS RDS, Azure SQL, Google Cloud SQL
- NoSQL: AWS DynamoDB, Cosmos DB, Google Firestore
- Warehouse: AWS Redshift, Azure Synapse, Google BigQuery


Differences include DynamoDB's serverless model, Cosmos DB's multi-model
design, and BigQuery's fully serverless analytics.

------------------------------------------------------------------------

### 1.4 Networking and Delivery

- Network: AWS VPC, Azure VNet, Google VPC
- CDN: AWS CloudFront, Azure CDN, Cloud CDN
- DNS: AWS Route 53, Azure DNS, Cloud DNS


Google uses a global network model, AWS offers advanced routing, and
Azure focuses on enterprise networking.

------------------------------------------------------------------------

### 1.5 DevOps and Monitoring

- Monitoring: AWS CloudWatch, Azure Monitor, Google Ops Suite
- CI/CD: AWS CodePipeline, Azure DevOps, Google Cloud Build


Azure provides strong enterprise tooling, AWS excels in serverless
orchestration, and Google emphasizes simplicity.

------------------------------------------------------------------------

## 2. Unique Features

### Amazon Web Services

-   Largest service portfolio
-   Strong partner ecosystem

### Microsoft Azure

-   Deep Microsoft integration
-   Azure Arc for hybrid management
-   Strong identity tools

### Google Cloud

-   BigQuery serverless analytics
-   Kubernetes leadership
-   Private global network

------------------------------------------------------------------------

## 3. Naming Conventions

### AWS

Uses branded acronyms such as EC2, S3, RDS, IAM.

### Azure

Uses descriptive names like Virtual Machines, Azure SQL, Azure Files.

### Google Cloud

Uses functional names such as Compute Engine, Cloud Storage, Cloud SQL.


------------------------------------------------------------------------

## Conclusion

AWS, Azure, and Google Cloud offer largely equivalent core services. AWS
leads in service breadth, Azure excels in enterprise integration, and
Google stands out in analytics and containers.

Naming conventions reflect these philosophies: AWS favors acronyms,
Azure prefers business-friendly names, and Google emphasizes clarity.

Understanding these differences helps organizations choose the best
cloud platform for their needs.
