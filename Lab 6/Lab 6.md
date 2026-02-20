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

## 1 Cloud Resource Descriptions and Comparison Table:

| #  | Description | AWS (Service Name) | Azure (Service Name) | Google Cloud (Service Name) |
|----|-------------|--------------------|----------------------|----------------------------|
| 1  | A compute service that provides scalable virtual machines for running applications. | AWS EC2 | Azure Virtual Machine | Compute Engine |
| 2  | An object storage service used to store and retrieve data, commonly used for backups and static website content. | Amazon S3 | Azure Blob Storage | Cloud Storage |
| 3  | A managed relational database service that supports multiple database engines like MySQL, PostgreSQL, and SQL Server. | AWS RDS | Azure SQL | Azure SQL |
| 4  | A serverless compute service that allows you to run code in response to events without provisioning or managing servers. | AWS Lambda | Azure Functions | Cloud Functions |
| 5  | A virtual private network service that allows you to create isolated networks within the cloud provider's infrastructure. | Amazon VPC | Azure Virtual Network (VNet) | Virtual Private Cloud (VPC) |
| 6  | A content delivery network (CDN) service that delivers data, videos, applications, and APIs to customers around the world with low latency. | Amazon CloudFront | Azure CDN | Cloud CDN |
| 7  | A managed NoSQL database service designed for low-latency, high-scale applications. | Amazon DynamoDB | Azure Cosmos DB | Firestore |
| 8  | A block storage service for use with virtual machines, offering persistent storage for data. | Amazon EBS | Azure Managed Disks | Persistent Disk |
| 9  | A managed container orchestration service based on Kubernetes. | Amazon EKS | Azure Kubernetes Service | Azure Kubernetes Service |
| 10 | A service for managing user access and encryption keys to secure cloud resources. | AWS IAM | Azure Active Directory (Entra ID) | Cloud IAM |
| 11 | A platform that automates application deployment and scaling without needing to manage infrastructure. | AWS Elastic Beanstalk | Azure App Service | Google App Engine |
| 12 | A service that provides monitoring and logging of applications and infrastructure, offering insights into resource usage and performance. | Amazon CloudWatch | Amazon CloudWatch | Cloud Monitoring |
| 13 | A domain name system (DNS) service that routes traffic globally and translates domain names to IP addresses. | Amazon Route 53 | Azure DNS | Cloud DNS |
| 14 | A load balancing service that distributes incoming network traffic across multiple targets, improving application availability. | Elastic Load Balancing | Azure Load Balancer | Cloud Load Balancing |
| 15 | A service that automatically scales your cloud infrastructure based on demand, ensuring resources are available as needed. | Auto Scaling | Azure Autoscale | Compute Autoscaler |
| 16 | A message queuing service that enables applications to send and receive messages between different components. | Amazon SQS | Azure Service Bus | Pub/Sub |
| 17 | A managed real-time data streaming service that collects and processes large amounts of data from various sources. | Amazon Kinesis | Azure Event Hubs | Pub/Sub |
| 18 | A fully managed, highly scalable data warehouse service optimized for analytics and large-scale queries. | Amazon Redshift | Amazon Redshift | BigQuery |
| 19 | A service that automates the execution of workflows and allows the integration of different cloud services in a sequence of steps. | AWS Step Functions | Azure Logic Apps | Cloud Workflows |
| 20 | A service that integrates multiple data sources and enables data migration, transformation, and movement across platforms. | AWS Glue | Azure Data Factory | Cloud Dataflow |
| 21 | A data catalog and governance service that helps manage metadata across your data estate, supporting compliance and security. | AWS Glue Data Catalog | Microsoft Purview | Dataplex |
| 22 | A set of machine learning and AI services that provide pre-built models, APIs, and tools for developers to easily implement AI in their apps. | Amazon SageMaker | Azure AI Services | Vertex AI |
| 23 | A service that allows you to define and deploy infrastructure using code, automating the management of cloud resources. | AWS CloudFormation | Azure Resource Manager | Google Cloud Deployment Manager |
| 24 | A fully managed CI/CD service that automates the building, testing, and deployment of applications to production environments. | AWS CodePipeline | Azure DevOps Pipelines | Cloud Build |
| 25 | A desktop as a service (DaaS) offering that allows you to deploy virtual desktops in the cloud and access them remotely. | Amazon WorkSpaces | Azure Virtual Desktop (AVD) |  |
| 26 | A backup and disaster recovery service that helps to protect your data by creating backups and replicas of your cloud resources. | AWS Backup | Azure Backup | Backup and DR |
| 27 | A service designed for big data analytics, allowing organizations to store, process, and analyze large datasets in real time. | Amazon EMR | Azure Synapse Analytics | BigQuery |
| 28 | A file storage service for storing and sharing files with users, typically used in shared file systems across applications. | Amazon EFS | Azure Files | Filestore |
| 29 | A service that helps you transcode, process, and stream media content such as video and audio. | AWS Elemental MediaConvert | Azure Media Services | Transcoder API |
| 30 | A real-time communication service used for sending notifications, emails, and text messages to users and devices. | Amazon SNS | Azure Communication Services | Firebase Cloud Messaging (FCM) |

------------------------------------------------------------------------

## 2. Key Similarities and Differences

### 2.1 Compute Services

- Virtual Machines: AWS EC2, Azure Virtual Machines, Google Compute Engine 
- Containers: AWS EKS, Azure AKS, Google GKE
- Serverless: AWS Lambda, Azure Functions, Google Cloud Functions


All providers support on-demand VMs, managed Kubernetes, serverless
platforms, and auto-scaling. AWS offers the widest instance variety,
Azure integrates best with Windows, and Google emphasizes
container-native design.

------------------------------------------------------------------------

### 2.2 Storage Services

- Object: AWS S3, Azure Blob Storage, Google Cloud Storage
- Block: AWS EBS, Azure Managed Disks, Google Persistent Disk
- File: AWS EFS, Azure Files, Google Filestore


All platforms provide highly durable and scalable storage. AWS S3 is the
industry standard, Azure integrates well with enterprises, and Google
focuses on performance.

------------------------------------------------------------------------

### 2.3 Database Services

- Relational: AWS RDS, Azure SQL, Google Cloud SQL
- NoSQL: AWS DynamoDB, Cosmos DB, Google Firestore
- Warehouse: AWS Redshift, Azure Synapse, Google BigQuery


Differences include DynamoDB's serverless model, Cosmos DB's multi-model
design, and BigQuery's fully serverless analytics.

------------------------------------------------------------------------

### 2.4 Networking and Delivery

- Network: AWS VPC, Azure VNet, Google VPC
- CDN: AWS CloudFront, Azure CDN, Cloud CDN
- DNS: AWS Route 53, Azure DNS, Cloud DNS


Google uses a global network model, AWS offers advanced routing, and
Azure focuses on enterprise networking.

------------------------------------------------------------------------

### 2.5 DevOps and Monitoring

- Monitoring: AWS CloudWatch, Azure Monitor, Google Ops Suite
- CI/CD: AWS CodePipeline, Azure DevOps, Google Cloud Build


Azure provides strong enterprise tooling, AWS excels in serverless
orchestration, and Google emphasizes simplicity.

------------------------------------------------------------------------

## 3. Unique Features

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

## 4. Naming Conventions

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
