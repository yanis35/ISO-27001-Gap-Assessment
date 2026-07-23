# 12 — Asset Inventory

## Asset Classification Legend

| Tag | Classification | Handling Requirements |
|---|---|---|
| C | Critical | Highest protection — encryption, MFA, logging, backup |
| H | High | Strong protection — access control, monitoring |
| M | Medium | Standard protection — corporate policies apply |
| L | Low | Minimal protection — publicly disclosable |

## Hardware Assets

| ID | Asset | Type | Location | Owner | Class |
|---|---|---|---|---|---|
| HW-HQ-SRV-001 | Production App Server (ECS) | Compute | AWS us-east-1 | Engineering | C |
| HW-HQ-SRV-002 | Production DB Server (RDS) | Database | AWS us-east-1 | Engineering | C |
| HW-HQ-SRV-003 | Staging Server (ECS) | Compute | AWS us-east-1 | Engineering | H |
| HW-HQ-SRV-004 | CI/CD Runner (GitHub) | Compute | GitHub SaaS | Engineering | H |
| HW-HQ-SRV-005 | Development Server (ECS) | Compute | AWS us-east-1 | Engineering | M |
| HW-HQ-NAS-001 | NAS File Server | Storage | Atlanta HQ | Operations | H |
| HW-HQ-NET-001 | Corporate Firewall | Network | Atlanta HQ | Operations | H |
| HW-HQ-SW-001 | Managed Switch | Network | Atlanta HQ | Operations | M |
| HW-HQ-AP-001 | Wireless AP | Network | Atlanta HQ | Operations | M |
| HW-HQ-WKS-001 | CEO Workstation | Endpoint | Atlanta HQ | CEO | H |
| HW-HQ-WKS-002 | CISO Workstation | Endpoint | Atlanta HQ | CISO | C |
| HW-HQ-WKS-003 | CTO Workstation | Endpoint | Atlanta HQ | CTO | H |

## Software Assets

| ID | Asset | Version | License Type | Owner | Class |
|---|---|---|---|---|---|
| SW-PROD-001 | Platform Backend | v3.2 | Proprietary | Engineering | C |
| SW-PROD-002 | Platform Frontend | v4.1 | Proprietary | Engineering | C |
| SW-PROD-003 | Database Schema | v3.2 | Proprietary | Engineering | C |
| SW-INFRA-001 | AWS Organization | N/A | Enterprise | Engineering | C |
| SW-INFRA-002 | Terraform State | N/A | Open Source | Engineering | H |
| SW-CICD-001 | GitHub Actions Workflows | N/A | SaaS | Engineering | H |
| SW-SEC-001 | Splunk SIEM | Enterprise | SaaS | CISO | H |
| SW-SEC-002 | Datadog Monitoring | Enterprise | SaaS | Engineering | H |
| SW-ID-001 | Okta SSO | Enterprise | SaaS | Operations | C |
| SW-OFFICE-001 | Microsoft 365 | E5 | SaaS | Operations | H |

## Data Assets

| ID | Asset | Format | Retention | Owner | Class |
|---|---|---|---|---|---|
| DATA-CUST-001 | Customer Transaction Data | Database | 7 years | Product | C |
| DATA-CUST-002 | Customer PII | Database | 7 years | Product | C |
| DATA-CORP-001 | Employee Records | HR System | 5 years post-termination | HR | H |
| DATA-CORP-002 | Financial Records | Accounting System | 7 years | Finance | H |
| DATA-SEC-001 | Audit Logs | Splunk | 1 year | CISO | H |
| DATA-SEC-002 | Vulnerability Reports | Splunk | 2 years | CISO | H |
| DATA-SEC-003 | Security Policies | File Share | Current + 3 prior versions | CISO | H |
| DATA-IP-001 | Source Code | GitHub | Indefinite | Engineering | C |
| DATA-IP-002 | Architecture Diagrams | Confluence | Current version | Engineering | M |

## Asset Inventory Summary

| Category | Count |
|---|---|
| Hardware Assets | 12 |
| Software Assets | 10 |
| Data Assets | 10 |
| **Total** | **32** |
| **Critical Assets** | **8** |
| **High Assets** | **15** |
| **Medium Assets** | **7** |
| **Low Assets** | **2** |
