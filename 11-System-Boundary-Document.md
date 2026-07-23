# 11 — System Boundary Document

## Security Protection Asset (SPA) Boundary

The SPA for CloudBridge's ISMS includes all people, processes, and technology that support the SaaS supply chain visibility platform and its associated data processing.

## Logical Architecture

```
┌─────────────────────────────────────────────────────┐
│                 CloudBridge SPA Boundary              │
│                                                       │
│  ┌──────────┐  ┌──────────┐  ┌──────────────────┐   │
│  │ Internet  │  │ CloudFront│  │   AWS WAF       │   │
│  └────┬─────┘  └────┬─────┘  └────────┬─────────┘   │
│       │              │                  │             │
│  ┌────▼──────────────▼──────────────────▼─────────┐  │
│  │           Application Load Balancer             │  │
│  └─────────────────────┬──────────────────────────┘  │
│                        │                             │
│  ┌─────────────────────▼──────────────────────────┐  │
│  │         ECS/EKS Container Cluster              │  │
│  │  ┌─────────┐ ┌─────────┐ ┌──────────────────┐  │  │
│  │  │ API     │ │ Worker  │ │ Background Jobs  │  │  │
│  │  │ Service │ │ Service │ │ (Celery)        │  │  │
│  │  └────┬────┘ └────┬────┘ └────────┬─────────┘  │  │
│  └────────┼───────────┼───────────────┼────────────┘  │
│           │           │               │               │
│  ┌────────▼───────────▼───────────────▼────────────┐  │
│  │              RDS PostgreSQL (Multi-AZ)           │  │
│  └─────────────────────┬──────────────────────────┘  │
│                        │                             │
│  ┌─────────────────────▼──────────────────────────┐  │
│  │           ElastiCache Redis Cluster             │  │
│  └────────────────────────────────────────────────┘  │
│                                                       │
│  ┌────────────────────────────────────────────────┐  │
│  │              Supporting Services               │  │
│  │  ┌─────────┐ ┌─────────┐ ┌────────┐ ┌───────┐ │  │
│  │  │ Okta   │ │ Splunk  │ │Datadog │ │GitHub │ │  │
│  │  │ SSO   │ │ SIEM   │ │Monitor │ │Actions│ │  │
│  │  └─────────┘ └─────────┘ └────────┘ └───────┘ │  │
│  └────────────────────────────────────────────────┘  │
└─────────────────────────────────────────────────────┘
```

## Boundary Components

| Component | Type | Location | Classification |
|---|---|---|---|
| Application Load Balancer | Network | AWS (us-east-1) | Critical |
| ECS/EKS Containers | Compute | AWS (us-east-1) | Critical |
| RDS PostgreSQL | Database | AWS (us-east-1, Multi-AZ) | Critical |
| ElastiCache Redis | Cache | AWS (us-east-1) | High |
| CloudFront CDN | Network | AWS (Global) | High |
| Okta SSO | Identity | SaaS (Okta) | Critical |
| Splunk SIEM | Security | SaaS (Splunk) | High |
| Datadog | Monitoring | SaaS (Datadog) | Medium |
| GitHub Actions | CI/CD | SaaS (GitHub) | Medium |

## User Access Paths

| User Type | Access Method | Authentication | Systems Accessed |
|---|---|---|---|
| External Customer | HTTPS (Browser) | Session + MFA | Frontend, API |
| Internal Engineer | HTTPS + SSH | Okta SSO + MFA | AWS Console, GitHub, Servers |
| Internal Employee | HTTPS (Corporate) | Okta SSO | M365, Internal Apps |
| Administrator | HTTPS + SSH | Okta + Privileged Access | AWS, Databases, Production |

## Trust Boundary Analysis

| Trust Boundary | Description | Risk Level |
|---|---|---|
| TB0 — Internet to CloudFront | External user access, DDoS protected by AWS WAF | Low |
| TB1 — ALB to ECS | Internal network within AWS VPC | Low |
| TB2 — Application to Database | Service-to-service within VPC, encrypted at transit | Medium |
| TB3 — Corporate to Cloud | Employee access via VPN/Internet for management | High |
| TB4 — Third-Party SaaS | API integrations with Okta, Splunk, Datadog | Medium |
