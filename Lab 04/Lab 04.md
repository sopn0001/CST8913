# Cloud Migration Assessment Report

## 1) Digital Estate Understanding

**Definition:**
A digital estate is all IT assets, including servers, applications,
data, and dependencies.

**Why It Matters:**
Helps identify risks, dependencies, and migration requirements before
moving to Azure.

**Risks Without Assessment:** 
- Unexpected downtime
- Application failures
- Data loss

## 2) Discovery & Assessment Approach (Azure Migrate)

**Type of Discovery:**
Agentless discovery using Azure Migrate appliance.

**Data Collected:** 
CPU/memory usage, disk I/O, network traffic, OS details, installed apps, inter-server communications

**Discovered Workloads:** All servers (WEB-01 - APP-01 - DB-01 - DC-01 - FILE-01)

## 3) Dependency Analysis

**Server Dependencies:** 
- WEB-01 → APP-01 
- APP-01 → DB-01 
- All → DC-01 
- Users → FILE-01 (file shares)

**Why It Prevents Outages:**
Ensures dependent systems migrate together to avoid service disruption.

**Migration Group:**
WEB-01, APP-01, DB-01 (Application Tier)

## 4) Azure Readiness & Suitability

  Server    Readiness             Justification   Remediation
  --------- --------------------- --------------- --------------------
  WEB-01    Ready                 Supported OS    None
  APP-01    Ready                 Supported OS    None
  DB-01     Conditionally Ready   Critical DB     Test, optimize SQL
  DC-01     Ready                 Supported OS    Configure Azure AD
  FILE-01   Not Ready             Legacy OS       Upgrade OS


## 5) Sizing & Cost Considerations

**Azure Migrate Support:**
Analyzes performance data to recommend VM sizes and estimate costs.

**Performance-Based Sizing:**
Based on actual usage data.

**As-Is Sizing:**
Copies current hardware specifications.

## 6) Migration Prioritization & Plan

**First Workload:**
WEB-01 (low risk, public-facing)

**Reason:**
Low downtime impact and easy validation.

**Migration Order:** 
1. WEB-01
2. APP-01 + DB-01
3. DC-01
4. FILE-01
