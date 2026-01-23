# Lab 2 – IaaS/PaaS architecture

## Application Overview
The application consists of three tiers:
- **Frontend**: React UI
- **Backend**: Flask Web API
- **Database**: PostgreSQL


## 1. IaaS (Infrastructure as a Service) model – In the IaaS model, the cloud provider supplies compute, networking, and storage. The team manages:
- Virtual machines
- Operating systems
- Runtime environments
- Application deployment
- Database installation and maintenance


#### IaaS Diagram: Shows all components (React frontend, Flask backend, and Postgres DB) running on virtual machines (VMs) in the cloud, with you responsible for the OS, runtime, and database management.


```mermaid
architecture-beta
    group cloud(cloud)[Cloud Provider IaaS]

    service user(internet)[User]
    service react_vm(server)[React Frontend VM] in cloud
    service flask_vm(server)[Flask Web Server VM] in cloud
    service postgres_vm(database)[Postgres VM] in cloud

    user:R --> L:react_vm
    react_vm:R --> L:flask_vm
    flask_vm:R --> L:postgres_vm

```

## 2. PaaS (Platform as a Service) model – In the PaaS model, the cloud provider manages infrastructure, OS, and runtime. The team focuses on:
- Application code
- Configuration
- Scaling rules



#### PaaS Diagram: Shows the React frontend deployed with a PaaS web/app service (like AWS Amplify, Azure App Service, or GCP App Engine), Flask API on a PaaS offering (e.g., AWS Elastic Beanstalk, Azure Web Apps), and Postgres as a managed database service (like AWS RDS, Azure Database for PostgreSQL, or Cloud SQL).

PaaS Deployment Architecture:

```mermaid
architecture-beta
    group cloud(cloud)[Cloud Provider PaaS]

    service user(internet)[User]
    service react_app(server)[React App Service] in cloud
    service flask_api(server)[Flask API Service] in cloud
    service postgres_db(database)[Managed Postgres DB] in cloud

    user:R --> L:react_app
    react_app:R --> L:flask_api
    flask_api:R --> L:postgres_db
```
