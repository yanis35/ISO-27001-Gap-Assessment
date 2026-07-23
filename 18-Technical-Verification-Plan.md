# 18 — Technical Verification Plan

## Overview

45+ technical verification procedures were executed to validate security control implementation across network, cloud, endpoint, and application layers. Verification methods included configuration review, log analysis, network scanning, and direct observation.

## Cloud Infrastructure (AWS)

| ID | Procedure | Tool/Method | Expected Finding | Status |
|---|---|---|---|---|
| T-AWS-01 | Review AWS IAM roles and policies for least privilege | AWS IAM Console | Policies follow least privilege | Partial — 3 over-privileged roles |
| T-AWS-02 | Verify MFA enforcement on all AWS accounts | AWS IAM Console | MFA enabled for all users | Fail — 2 users without MFA |
| T-AWS-03 | Review CloudTrail logging configuration | AWS CloudTrail | Enabled in all regions, log file validation enabled | Pass |
| T-AWS-04 | Verify S3 bucket public access blocks | AWS S3 Console | All buckets blocked from public access | Pass |
| T-AWS-05 | Review security group rules for overly permissive access | AWS EC2 Console | No 0.0.0.0/0 for non-HTTP(S) ports | Pass |
| T-AWS-06 | Verify VPC flow logs enabled | AWS VPC Console | Flow logs enabled for all VPCs | Pass |
| T-AWS-07 | Review KMS key rotation policy | AWS KMS Console | Automatic key rotation enabled | Pass |
| T-AWS-08 | Verify network ACLs and subnet segmentation | AWS VPC Console | Public/private subnet segmentation in place | Pass |
| T-AWS-09 | Review RDS encryption and backup configuration | AWS RDS Console | Encryption at rest enabled, automated backups configured | Pass |
| T-AWS-10 | Verify AWS Config rules for compliance monitoring | AWS Config | Config enabled with 15 rules | Partial — rules not comprehensive |

## Application Security

| ID | Procedure | Tool/Method | Expected Finding | Status |
|---|---|---|---|---|
| T-APP-01 | Review SAST integration in CI/CD pipeline | GitHub Actions | SAST runs on every PR | Pass |
| T-APP-02 | Verify dependency scanning in CI/CD pipeline | GitHub Dependabot | Automated dependency scanning active | Pass |
| T-APP-03 | Review secrets scanning in CI/CD pipeline | GitHub Secret Scanning | Enabled for all repos | Pass |
| T-APP-04 | Verify container image scanning | ECR Scan on Push | Container scanning enabled | Partial — not enforced for all images |
| T-APP-05 | Review code review requirements for production deployments | GitHub Branch Protection | PR required, 1 reviewer minimum | Partial — admin overrides possible |
| T-APP-06 | Verify session timeout and idle session termination | Application Testing | 15-minute idle timeout | Pass |
| T-APP-07 | Review API authentication and rate limiting | API Gateway Config | API keys required, rate limiting configured | Pass |
| T-APP-08 | Verify CSRF and XSS protections | Application Testing | CSRF tokens present, Content-Security-Policy header set | Pass |
| T-APP-09 | Review error handling for information leakage | Application Testing | Generic error messages, no stack traces | Pass |

## Endpoint Security

| ID | Procedure | Tool/Method | Expected Finding | Status |
|---|---|---|---|---|
| T-END-01 | Verify full-disk encryption on sample of 8 workstations | Local check | FileVault/BitLocker enabled on all | Pass |
| T-END-02 | Verify antivirus/EDR agent presence | MDM Console | EDR agent installed on all managed devices | Pass |
| T-END-03 | Verify screen lock policy enforcement | MDM Console | 5-minute inactivity lock enforced | Pass |
| T-END-04 | Verify OS patch level on sample endpoints | MDM Console | Patches within 30 days of release | Partial — 2 endpoints behind |
| T-END-05 | Verify local admin rights restrictions | MDM Console | Standard user accounts for daily use | Pass |
| T-END-06 | Verify corporate VPN configuration | MDM Console | VPN profile deployed to all corporate devices | Pass |
| T-END-07 | Verify disk encryption recovery key storage | MDM Console | Keys stored in escrow | Pass |

## Identity & Access Management

| ID | Procedure | Tool/Method | Expected Finding | Status |
|---|---|---|---|---|
| T-ID-01 | Verify Okta SSO configuration and MFA enforcement | Okta Admin Console | MFA enforced for all applications | Pass |
| T-ID-02 | Review user access review process evidence | Okta + HR System | Quarterly access reviews conducted | Partial — last review 7 months ago |
| T-ID-03 | Verify privileged access management | Okta + AWS IAM | Privileged access requires approval + MFA | Pass |
| T-ID-04 | Review service account management | AWS IAM + GitHub | Service accounts documented with owners | Partial — 3 undocumented service accounts |
| T-ID-05 | Verify off-boarding access revocation | HR System + Okta | Access revoked within 24 hours of termination | Pass |
| T-ID-06 | Review password policy configuration | Okta Admin Console | 12-character minimum, complexity enabled | Pass |

## Security Monitoring & Logging

| ID | Procedure | Tool/Method | Expected Finding | Status |
|---|---|---|---|---|
| T-SEC-01 | Review Splunk log coverage | Splunk Admin | All critical systems sending logs | Partial — no container logs |
| T-SEC-02 | Verify log retention duration | Splunk Admin | 12-month retention for security logs | Pass |
| T-SEC-03 | Review SIEM correlation rules | Splunk Admin | 15 active correlation rules | Partial — rules need tuning |
| T-SEC-04 | Verify alerting and notification configuration | Splunk + PagerDuty | Critical alerts routed to on-call | Pass |
| T-SEC-05 | Review vulnerability scan results | Splunk + Qualys | Monthly internal scans configured | Pass |
| T-SEC-06 | Verify log integrity protections | Splunk Admin | Logs cannot be modified after ingestion | Pass |

## Data Protection

| ID | Procedure | Tool/Method | Expected Finding | Status |
|---|---|---|---|---|
| T-DATA-01 | Verify encryption at rest for all databases | AWS RDS + KMS | AES-256 encryption enabled | Pass |
| T-DATA-02 | Verify TLS configuration for data in transit | SSL Labs + Internal | TLS 1.2 minimum enforced | Pass |
| T-DATA-03 | Review database backup encryption | AWS RDS + KMS | Backups encrypted with KMS | Pass |
| T-DATA-04 | Verify PII data handling controls | Application Review | PII fields identified, no additional controls | Fail — no column-level encryption |
| T-DATA-05 | Review data retention and disposal procedures | Policy + Technical | Retention schedules defined for data categories | Partial — not automated |

## Physical Security (Atlanta HQ)

| ID | Procedure | Tool/Method | Expected Finding | Status |
|---|---|---|---|---|
| T-PHY-01 | Verify badge access system logs | Physical Observation | Badge logs retained for 12 months | Pass |
| T-PHY-02 | Verify visitor management process | Physical Observation | Visitors signed in and escorted | Pass |
| T-PHY-03 | Verify server room access controls | Physical Observation | Badge + PIN access, access logged | Pass |
| T-PHY-04 | Verify CCTV coverage and retention | Physical Observation | Cameras cover entry points, 90-day retention | Pass |
| T-PHY-05 | Verify clean desk policy adherence | Physical Observation | Mostly compliant, 2 desks with sensitive documents | Partial |
