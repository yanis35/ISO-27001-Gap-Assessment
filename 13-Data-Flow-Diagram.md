# 13 — Data Flow Diagram

## Data Flow Narrative 1: Customer Transaction Processing

```
Customer ──HTTPS──▶ CloudFront ──▶ ALB ──▶ API Service ──▶ PostgreSQL
                    (TLS 1.3)                              (TLS 1.3)
                       │
                       └── WAF (Rate limiting, SQLi/XSS blocking)
```

| Step | Description | Protocol | Encryption | Trust Boundary |
|---|---|---|---|---|
| 1 | Customer submits data via browser | HTTPS/TLS 1.3 | In transit | TB0 → TB1 |
| 2 | CloudFront terminates TLS, forwards to ALB | HTTPS/TLS 1.3 | In transit | TB1 |
| 3 | ALB routes to API service in ECS | HTTP (internal VPC) | Internal | TB1 → TB2 |
| 4 | API service validates and writes to PostgreSQL | PostgreSQL wire protocol | In transit (TLS) | TB2 |

## Data Flow Narrative 2: Employee Access to Production

```
Employee ──Okta SSO──▶ AWS Console ──▶ ECS Exec ──▶ Database
            (MFA)      (Session)        (SSM)        (TLS)
```

| Step | Description | Protocol | Encryption | Trust Boundary |
|---|---|---|---|---|
| 1 | Employee authenticates via Okta SSO with MFA | HTTPS/TLS 1.3 | In transit | TB3 |
| 2 | AWS Console authenticates with SAML assertion | HTTPS/TLS 1.3 | In transit | TB3 → TB1 |
| 3 | Employee uses SSM Session Manager for shell access | AWS SSM tunnel | Encrypted | TB1 → TB2 |
| 4 | Database queries execute over TLS connection | PostgreSQL/TLS | In transit | TB2 |

## Data Flow Narrative 3: CI/CD Pipeline

```
Developer ──git push──▶ GitHub ──▶ GitHub Actions ──▶ ECR ──▶ ECS
                          │                              │
                          └── Secret Scanning ────────────┘
```

| Step | Description | Protocol | Encryption | Trust Boundary |
|---|---|---|---|---|
| 1 | Developer pushes code to GitHub | HTTPS/TLS 1.3 | In transit | TB3 |
| 2 | GitHub Actions triggers workflow | Internal | Encrypted | TB3 |
| 3 | SAST scanning, build, test execution | Internal | N/A | TB3 |
| 4 | Docker image pushed to ECR | HTTPS/TLS 1.3 | In transit | TB3 → TB1 |
| 5 | ECS deploys new task definition | AWS API | Encrypted | TB1 |

## Data Flow Narrative 4: SIEM Log Collection

```
┌──────────┐    ┌──────────┐    ┌──────────┐
│ AWS      │───▶│ Splunk   │───▶│ Security │
│ CloudTrail│   │ Forwarder│    │ Dashboard│
├──────────┤    ├──────────┤    ├──────────┤
│ ECS Logs │───▶│ Splunk   │───▶│ Alerting │
└──────────┘    │ HEC     │    └──────────┘
                └──────────┘
```

## Data Flow Narrative 5: Third-Party API Integrations

```
Platform ──▶ Okta (SCIM provisioning)
Platform ──▶ Datadog (Metrics + traces)
Platform ──▶ Customer Webhooks (outbound)
```

## Trust Boundary Risk Observations

| ID | Observation | Boundary | Risk | Recommendation |
|---|---|---|---|---|
| O-01 | No network segmentation between staging and production in AWS VPC | TB1 | Medium | Implement separate VPCs or NACL-based segmentation |
| O-02 | Employee VPN not enforced for production access | TB3 | High | Mandate full-tunnel VPN for all production access |
| O-03 | Third-party API keys stored in environment variables, not secrets manager | TB4 | High | Migrate to AWS Secrets Manager |
| O-04 | No data classified at rest in PostgreSQL — all data in same schema | TB2 | Medium | Implement column-level encryption for PII fields |
| O-05 | No regular review of IAM roles and permissions | TB1 | Medium | Implement quarterly IAM access review |
