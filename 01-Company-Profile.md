# 01 — Company Profile

## CloudBridge Technologies Inc.

| Field | Detail |
|---|---|
| **Company Name** | CloudBridge Technologies Inc. |
| **Founded** | 2019 |
| **Headquarters** | Atlanta, GA (USA) |
| **Employees** | 250 |
| **Annual Recurring Revenue** | $35M |
| **Customer Base** | 500+ enterprise customers including 3 Fortune 500 |
| **Transaction Volume** | 2M+ transactions/day |
| **Industry** | SaaS — Supply Chain Visibility |
| **Current Certifications** | SOC 2 Type II (since 2022) |

---

## Business Context

CloudBridge Technologies provides a SaaS supply chain visibility platform that enables enterprises to monitor, analyze, and optimize their supply chain operations in real time. The platform aggregates data across suppliers, logistics providers, and internal systems to deliver end-to-end visibility, predictive analytics, and automated workflow orchestration.

The company's 500+ enterprise customers include 3 Fortune 500 organizations, and the platform processes over 2 million transactions daily. With $35M ARR and 250 employees, CloudBridge is positioned as a growth-stage company preparing for expanded EU market operations.

---

## Organizational Structure

CloudBridge operates through 6 departments:

| Department | Key Function |
|---|---|
| **Engineering** | Platform development, infrastructure, security engineering |
| **Product** | Product management, UX, feature roadmap |
| **Sales** | Enterprise sales, customer success, partnerships |
| **Operations** | IT support, facilities, corporate operations |
| **Finance** | Accounting, procurement, budgeting |
| **HR** | Talent acquisition, employee relations, payroll |

---

## Technology Stack

### Cloud Infrastructure
- **AWS (Multi-Account)** — Production, staging, development, and security tooling accounts
- **ECS/EKS** — Container orchestration for microservices
- **RDS PostgreSQL** — Primary data storage
- **ElastiCache Redis** — Caching and session management

### Application Stack
- **Backend:** Python/Django
- **Frontend:** React
- **CI/CD:** GitHub Actions

### Security & Monitoring
- **Identity & Access:** Okta SSO
- **SIEM:** Splunk
- **Monitoring:** Datadog

---

## Regulatory Landscape

| Regulation | Applicability | Status |
|---|---|---|
| **SOC 2 Type II** | Trust Services Criteria (Security, Availability, Confidentiality) | Certified since 2022 |
| **GDPR** | EU data subjects — required for EU market expansion | Partial compliance |
| **CCPA** | California residents | Compliant |
| **EU CSRD** | Corporate Sustainability Reporting Directive — potential future requirement | Under evaluation |

---

## Current Security Posture

CloudBridge has maintained SOC 2 Type II certification since 2022, demonstrating foundational security controls in place. The existing security program includes:

- Documented information security policies
- Role-based access control via Okta SSO
- AWS security groups and network ACLs
- Datadog monitoring and alerting
- Splunk SIEM for log aggregation and incident detection
- GitHub Actions CI/CD with basic security scanning
- Annual SOC 2 Type II audits

While these controls provide a reasonable security baseline, they have been designed primarily for SOC 2 compliance rather than the comprehensive ISMS required by ISO 27001:2022.

---

## ISMS Scope Definition

### In Scope

- SaaS platform (production, staging, development environments)
- Corporate IT systems and endpoints
- AWS infrastructure (all accounts)
- Engineering, Product, Sales, Operations, Finance, and HR departments
- Data processing for customers and internal operations

### Out of Scope

- Physical security of remote employee home offices
- Legacy products no longer in active development or support
- Third-party data centers (AWS responsibility per shared responsibility model)
- Customer environments and customer-managed configurations

---

## Key Stakeholders

| Name | Role | Responsibilities |
|---|---|---|
| **Amanda Foster** | CEO | Executive sponsorship, strategic direction, budget approval |
| **James Mitchell** | CISO | Information security program, risk management, compliance oversight |
| **Raj Patel** | CTO | Technology strategy, engineering, infrastructure |
| **Sarah Kim** | Head of Engineering | Engineering execution, SDLC, DevOps |
| **Lisa Chen** | Compliance Manager | Compliance operations, audit management, policy administration |
| **Michael Torres** | DPO (External) | Data protection advisory, GDPR compliance, DPIAs |

---

## Assessment Objectives

1. Evaluate current security controls against all 93 Annex A controls of ISO 27001:2022
2. Identify gaps between existing SOC 2 Type II controls and ISO 27001 ISMS requirements
3. Assess ISMS maturity using a 4-level maturity model
4. Prioritize findings by risk severity (Critical, High, Medium, Low)
5. Develop a phased remediation roadmap with estimated effort and cost
6. Provide executive recommendation on certification readiness and timeline

---

## Success Criteria

| Criterion | Target |
|---|---|
| ISMS Maturity Score | 3.5/4 (Level 3: Defined/Managed) |
| Fully Implemented Controls | ≥ 85% of applicable Annex A controls |
| Critical/High Findings | All remediated prior to certification audit |
| Statement of Applicability | Complete and approved |
| Risk Treatment Plan | Implemented and evidenced |
| Certification Audit | Pass Stage 1 and Stage 2 audits |
| Target Certification Date | Q3 2027 |
