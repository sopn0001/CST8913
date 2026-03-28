# CloudMed Solutions – Zero Trust Azure Landing Zone

## 1. Company Overview
CloudMed Solutions Inc. is a healthcare technology company providing telemedicine, EMR systems, and AI-driven health analytics across Canada, the U.S., and Europe.

Because it handles sensitive health data, CloudMed must follow strict regulations (HIPAA, GDPR, PIPEDA). A **Zero Trust architecture** is required to ensure all access is verified, limited, and continuously monitored.

---

## 2. Governance & Identity

### Management Groups
```
Root
└── CloudMed
    ├── Platform
    ├── Production
    └── Development
```

### Key Controls
- **RBAC**: Separate roles for Admins, DevOps, and Finance
- **Azure Policy**:
  - Enforce allowed regions (Canada Central, West Europe)
  - Require tagging (cost center, environment)
  - Block public IPs where not needed
- **Identity Security**:
  - Azure Entra ID
  - Multi-Factor Authentication (MFA)
  - Conditional Access (location + device compliance)

---

## 3. Network Architecture

### Design: Hub-and-Spoke
- **Hub VNet** (central security layer):
  - Azure Firewall
  - Bastion (secure admin access)
  - DNS
  - Log Analytics

- **Spoke VNets** (isolated workloads):
  - App Tier
  - API Tier
  - Data Tier

### Key Principles
- No direct internet exposure for internal services
- Use **Private Endpoints** for Azure SQL and storage
- Control east–west traffic via firewall rules
- Subnet separation for each workload

---

## 4. Zero Trust Controls

### 1. Verify Explicitly
- MFA + Conditional Access
- Device and location-based policies
- Identity-based authentication for all services

### 2. Least Privilege
- Minimal RBAC assignments
- Just-in-Time (JIT) access for admins

### 3. Assume Breach
- Network segmentation (hub-spoke)
- Encryption at rest and in transit
- Full logging and monitoring

### Examples
- Bastion for secure admin access
- Private Link for databases
- No public IP policy
- Firewall inspection of all traffic

---

## 5. Monitoring, Compliance & Cost

### Monitoring
- Azure Monitor + Log Analytics
- Microsoft Defender for Cloud

### Compliance
- Azure Policy for enforcement
- Continuous compliance reporting

### Cost Control
- Budgets and alerts
- Resource tagging
- Cost analysis dashboards

---

## 6. Conceptual Diagram

```mermaid
graph TD

A[Management Groups] --> B[Platform]
A --> C[Production]
A --> D[Development]

B --> H[Hub VNet]
H --> F[Azure Firewall]
H --> Ba[Bastion]
H --> L[Log Analytics]

C --> S1[App Spoke]
C --> S2[API Spoke]
C --> S3[Data Spoke]

S3 --> DB[Azure SQL - Private Endpoint]

F --> S1
F --> S2
F --> S3

subgraph Zero Trust
Z1[Identity + MFA]
Z2[Least Privilege]
Z3[Segmentation]
end
```

---

## 7. Summary & Recommendations

### Summary
This design provides:
- Strong identity security (MFA + Conditional Access)
- Network isolation (hub-spoke + private endpoints)
- Continuous monitoring and compliance
- Scalable structure for global operations

### Recommendations
1. **Automate deployments** using Infrastructure as Code (Bicep/Terraform)
2. **Enhance cost optimization** with auto-scaling and reserved instances

