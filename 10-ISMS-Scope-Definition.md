# 10 — ISMS Scope Definition

## Scope Statement

The ISMS for CloudBridge Technologies Inc. encompasses the design, development, and operation of the SaaS supply chain visibility platform, including supporting corporate functions and infrastructure.

## Organizational Scope

### In-Scope Departments

| Department | Function | Headcount |
|---|---|---|
| Engineering | Platform development, infrastructure, security engineering | 85 |
| Product | Product management, UX, feature roadmap | 20 |
| Sales | Enterprise sales, customer success, partnerships | 55 |
| Operations | IT support, facilities, corporate operations | 30 |
| Finance | Accounting, procurement, budgeting | 15 |
| HR | Talent acquisition, employee relations, payroll | 10 |

### In-Scope Locations

| Location | Type | Status |
|---|---|---|
| Atlanta, GA (HQ) | Office + Data Center (AWS) | In scope |
| Remote Employees (US-based) | Home offices | Partial scope (policies only) |
| AWS us-east-1 (N. Virginia) | Cloud infrastructure | In scope |
| AWS eu-west-1 (Ireland) | Cloud infrastructure | In scope (EU expansion) |

## Technical Scope

### In-Scope Systems

| System | Environment | Classification |
|---|---|---|
| Platform Backend (Django) | Production, Staging, Dev | Critical |
| Frontend Application (React) | Production, Staging | Critical |
| PostgreSQL Databases | Production, Staging | Critical |
| CI/CD Pipeline (GitHub Actions) | All | High |
| Okta SSO | Production | Critical |
| Splunk SIEM | Production | High |
| Datadog Monitoring | Production | Medium |
| Internal File Shares | Corporate | Medium |
| Corporate Endpoints (Mac/Windows) | Corporate | Medium |

### Out of Scope

| Item | Rationale |
|---|---|
| Legacy products (end-of-life) | No longer in active development or support |
| Physical security of remote home offices | Outside organizational control |
| AWS data center physical security | AWS responsibility per shared responsibility model |
| Customer-managed configurations | Outside CloudBridge control boundary |
| Third-party SaaS tools used by individual departments | Low risk, assessed via supplier management process |

## Data Classification Categories

| Classification | Definition | Examples |
|---|---|---|
| Public | Non-sensitive information intended for public consumption | Marketing materials, blog posts, job postings |
| Internal | Information intended for internal use only | Internal policies, org charts, project plans |
| Confidential | Information that could cause harm if disclosed | Customer data, financial records, source code |
| Restricted | Highly sensitive information with legal/regulatory requirements | PII, credentials, audit reports, IP |
