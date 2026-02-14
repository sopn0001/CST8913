# High-Level Design: Lift-and-Shift Migration to Azure

## Solution Diagram

```
┌──────────────────────────────────────────────────────────────────┐
│                        Azure Cloud                               │
│                                                                  │
│  ┌────────────────────────────────────────────────────────────┐  │
│  │            Azure Kubernetes Service (AKS)                  │  │
│  │                                                            │  │
│  │  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐      │  │
│  │  │   Pod 1      │  │   Pod 2      │  │   Pod 3      │      │  │
│  │  │ ┌──────────┐ │  │ ┌──────────┐ │  │ ┌──────────┐ │      │  │
│  │  │ │ Node.js  │ │  │ │ Node.js  │ │  │ │ Node.js  │ │      │  │
│  │  │ │Container │ │  │ │Container │ │  │ │Container │ │      │  │
│  │  │ └──────────┘ │  │ └──────────┘ │  │ └──────────┘ │      │  │
│  │  └──────────────┘  └──────────────┘  └──────────────┘      │  │
│  │                                                            │  │
│  │                      Load Balancer                         │  │
│  └─────────────────────────┬──────────────────────────────────┘  │
│                            │                                     │
│                            │ Secure Connection                   │
│                            ▼                                     │
│  ┌──────────────────────────────────────────────────────────┐    │
│  │       Azure SQL Database (Managed Service)               │    │
│  │                                                          │    │
│  │  • Geo-Redundant Storage                                 │    │
│  │  • Automated Backups                                     │    │
│  │  • High Availability                                     │    │
│  └──────────────────────────────────────────────────────────┘    │
└──────────────────────────────────────────────────────────────────┘
```

## Architecture Description

The architecture diagram leverages Azure's platform services for enhanced scalability, availability, and reduced operational overhead:

**Azure Kubernetes Service (AKS)**: The Node.js web application is containerized and deployed as Docker containers orchestrated by AKS. The cluster is configured with multiple replicas across availability zones, ensuring high availability and fault tolerance. 

**Azure SQL Database**: The SQL Server database is migrated to Azure SQL Database, a fully managed PaaS offering that provides automatic patching, backups, high availability, and geo-redundant storage. This eliminates the need to manage SQLVM infrastructure.

**Key Benefits**: Automatic scaling based on demand, built-in high availability, reduced downtime through rolling updates, and simplified disaster recovery.

## Migration Steps

**Phase 1: Preparation & Containerization**
1. Create Dockerfile for Node.js application from WebServerVM
2. Build and test Docker image locally
3. Push image to Azure Container Registry (ACR)
4. Provision AKS cluster with 3 nodes across availability zones

**Phase 2: Database Migration**
1. Provision Azure SQL Database with appropriate tier
2. Use Azure Database Migration Service (DMS) for online migration
3. Perform initial data sync from SQLVM to Azure SQL
4. Configure connection strings and network security groups
5. Validate data integrity and application connectivity

