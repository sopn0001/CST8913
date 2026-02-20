# Lab 3 – Advanced Concept

## Application Overview

Lab Components:

On-Premises Solution Design
- Cloud Providers & Service Overview (PaaS, IaaS, SaaS)
- Migration Strategies
- Comparative Study of Cloud Providers
- Final Presentation on GitHub


## Section 1: On-Premises Solution Design:

Web Application (Monolithic) runs on physical servers inside company premises.
SQL Server database on a separate server.
Local file system storage for company data/files.
Email handled by a local server or service.
Networking (LAN/internet) via company routers & firewalls.

1. Design the current on-premises architecture

```mermaid
flowchart LR
  U[User Browser] --> FE[Static Web Apps / App Service<br/>Order Form UI]

  FE -->|POST /orders| API[Azure Functions - HTTP Trigger<br/>Order Intake API]

  API -->|Write initial order: QUEUED| DB[(Cosmos DB / Azure SQL)]
  API -->|Enqueue message: orderId| Q[Service Bus Queue<br/>+ Dead-letter Queue]

  Q -->|Trigger| PROC[Azure Functions - Service Bus Trigger<br/>Order Processor]

  PROC -->|Read/Update status: PROCESSING/PROCESSED/FAILED| DB
  PROC -->|Write receipt/invoice| BLOB[(Azure Blob Storage)]

  API -->|GET /orders/{id}| DB
  FE -->|Poll or refresh status| API

  API -. telemetry .-> AI[Application Insights]
  PROC -. telemetry .-> AI

  KV[Key Vault] -. secrets/config .-> API
  KV -. secrets/config .-> PROC
```


2. Migration Candidates (IaaS, PaaS, SaaS) 
- Web Application (Monolithic) can be migrated into IaaS inside a VM or into PaaS VM using App Service (PaaS) applying Lift-and-shift
- SQL Server Database can be migrated into IaaS "as is", but using a managed database service PaaS like Azure Cosmo is often better.
- Local File Storage PaaS Object/file storage. AWS S3, Azure Blob, GCP Cloud Storage. 
- Email Service SaaS is best replaced with a SaaS offering Managed email (SaaS) like Office 365.
- Networking resources are replaced or augmented by cloud-native networking (IaaS/PaaS).


## Section 2: Migration Strategies


## Component-by-Component Migration Strategy

### 1. Web Application (Monolithic) 

**Target:** PaaS  

**Migration Strategy:**
- **Phase 1:** Rehosting (Lift and Shift) to Virtual Machines (IaaS)
- **Phase 2:** Refactoring to a Managed App Platform (PaaS)

---

### 2. Database (SQL Server)

**Target:** PaaS  

**Migration Strategy:**
- **Phase 1:** Rehosting to SQL Server on Virtual Machines
- **Phase 2:** Replatforming to a Managed Database Service


---

### 3. File Storage

**Target:** PaaS  

**Migration Strategy:** Replace with Azure Blob


---

### 4. Networking

**Target:** Cloud-Native Networking (IaaS)

**Migration Strategy:** Rearchitect

**Components:**
- Virtual Networks (VNet/VPC)
- Subnets (Web, Database, Management)
- Network Security Groups / Firewalls


---

### 5. Email Service (Client Notifications)

**Target:** SaaS  
**Migration Strategy:** Replace with Office 365




