# Risk Assessment and Treatment Report

## CloudBridge Technologies Inc.

| Document Information | |
|---|---|
| Document Owner | James Mitchell, CISO |
| Prepared By | Lisa Chen, Compliance Manager |
| Date | May 12, 2026 |
| Version | 1.0 |
| Classification | Confidential |

---

## 1. Executive Summary

This risk assessment evaluates information security risks facing CloudBridge Technologies Inc. as part of the ISO 27001:2022 certification readiness program. The assessment was conducted between May 12 and June 20, 2026, covering all ISMS-scoped assets, processes, and third-party dependencies. A total of 27 discrete risks were identified and evaluated. The top 10 risks are presented in detail with treatment plans.

---

## 2. Risk Assessment Methodology

CloudBridge's risk assessment methodology aligns with ISO 27005 (Information security risk management) and NIST SP 800-30 (Guide for conducting risk assessments). The process follows five phases:

1. **Context Establishment** — Define risk criteria, scope, and asset inventory
2. **Risk Identification** — Identify threats, vulnerabilities, existing controls, and consequences
3. **Risk Analysis** — Assign likelihood and impact ratings to determine inherent risk scores
4. **Risk Evaluation** — Compare results against risk acceptance criteria to prioritize treatment
5. **Risk Treatment** — Select treatment options (mitigate, transfer, accept, avoid) and define action plans

### 2.1 Risk Scoring Model

Risk is calculated using the formula:

```
Risk Score = Likelihood × Impact
```

Where both likelihood and impact are rated on a 1–5 scale.

#### Likelihood Ratings

| Rating | Level | Description |
|---|---|---|
| 1 | Very Low | Highly unlikely to occur within 12 months (<5% probability) |
| 2 | Low | Unlikely but possible (5–20% probability) |
| 3 | Medium | Reasonably likely to occur (20–50% probability) |
| 4 | High | Likely to occur (50–80% probability) |
| 5 | Very High | Almost certain to occur (>80% probability) |

#### Impact Ratings

| Rating | Level | Description |
|---|---|---|
| 1 | Very Low | Negligible financial/reputational impact (<$10K) |
| 2 | Low | Minor operational disruption or financial impact ($10K–$50K) |
| 3 | Medium | Moderate disruption or financial impact ($50K–$250K) |
| 4 | High | Significant business impact ($250K–$1M) |
| 5 | Very High | Severe business or regulatory impact (>$1M) |

#### Risk Score Matrix and Severity Levels

| Risk Level | Score Range | Definition |
|---|---|---|
| Critical | 20–25 | Unacceptable risk requiring immediate remediation |
| High | 15–19 | Requires urgent treatment within 30 days |
| Medium | 10–14 | Requires planned treatment within 90 days |
| Low | 5–9 | Acceptable risk; monitor periodically |
| Very Low | 1–4 | No action required |

---

## 3. Risk Appetite Statement

CloudBridge Technologies Inc. maintains a **moderate risk appetite** consistent with its position as a mature SaaS platform serving enterprise supply chain customers. The organization:

- **Accepts** low and very low risks (score <10) without formal treatment, subject to annual review.
- **Accepts** medium risks (score 10–14) only when mitigation cost exceeds expected loss and residual risk is documented and approved by the CISO.
- **Does not accept** high or critical risks (score ≥15) without documented treatment plans and explicit approval from the CISO and CEO.
- **Transfers** risks where cost-effective insurance or contractual mechanisms exist (e.g., cyber liability, cloud provider SLAs).
- **Avoids** risks that exceed regulatory compliance thresholds or could result in criminal liability.

CloudBridge's risk tolerance is influenced by its SOC 2 Type II maturity, contractual obligations with Fortune 500 customers, and regulatory requirements under GDPR/CCPA for EU and California markets.

---

## 4. Asset Inventory Summary

| Asset Category | Count | Examples |
|---|---|---|
| Information Assets | 18 | Customer PII, supply chain data, source code, financial records |
| Software Applications | 12 | Platform application, APIs, internal tools |
| Infrastructure | 8 | AWS EC2/EKS, RDS PostgreSQL, Redis clusters |
| Network & Security | 6 | VPCs, WAF, SIEM, VPN |
| Personnel | 250 | Employees, contractors |
| Third-Party Services | 14 | Okta, Splunk, Datadog, GitHub, AWS, Stripe |
| Facilities | 1 | Atlanta HQ (leased office) |
| Hardware | 0 | No on-premise servers; cloud-native |

---

## 5. Top 10 Identified Risks

| Risk ID | Risk Description | Threat Source | Likelihood | Impact | Inherent Score | Inherent Level | Existing Controls | Residual Likelihood | Residual Impact | Residual Score | Residual Level | Treatment |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| R-01 | Data breach via compromised customer credentials | External attacker | 4 | 5 | 20 | Critical | MFA enforced, Okta SSO, session timeout, anomaly detection | 3 | 4 | 12 | Medium | Mitigate |
| R-02 | Supply chain attack via third-party vendor | Third-party vendor | 4 | 5 | 20 | Critical | Vendor risk assessments, SOC 2 reviews, contractual SLAs | 4 | 3.5 | 14 | Medium | Mitigate |
| R-03 | Ransomware targeting production systems | External attacker | 4 | 5 | 20 | Critical | EDR on endpoints, immutable backups, network segmentation | 3 | 3.5 | 10.5 | Medium | Mitigate |
| R-04 | Insider threat / data exfiltration by employee | Malicious insider | 3 | 5 | 16 | High | DLP alerts, least-privilege access, termination reviews | 3 | 4 | 12 | Medium | Mitigate |
| R-05 | Cloud misconfiguration leading to data exposure | Human error | 4 | 4 | 16 | High | IaC templates, AWS Config rules, periodic audits | 2 | 4 | 8 | Low | Mitigate |
| R-06 | Compliance violation (GDPR/CCPA) due to missing controls | Regulatory | 3 | 5 | 15 | High | Data mapping, privacy notices, DPO engagement | 2 | 5 | 10 | Medium | Mitigate |
| R-07 | Service downtime due to insufficient BC/DR | Natural disaster / technical failure | 3 | 5 | 15 | High | Multi-AZ deployment, RDS replicas, backup policy | 2 | 4.5 | 9 | Low | Mitigate |
| R-08 | API abuse / DDoS attack on platform | External attacker | 3 | 4 | 12 | Medium | Rate limiting, WAF, CloudFront, AWS Shield | 2 | 3 | 6 | Low | Mitigate |
| R-09 | Privilege misuse by IT administrator | Malicious insider | 3 | 4 | 12 | Medium | PAM solution, session recording, approval workflows | 2 | 4 | 8 | Low | Mitigate |
| R-10 | Physical security breach at AWS data center | External attacker | 2 | 4 | 9 | Low | AWS shared responsibility, SOC reports, ISO certs | 1 | 4 | 4 | Very Low | Transfer |

---

## 6. Inherent vs. Residual Risk Summary

| Risk ID | Inherent Score | Residual Score | Reduction | Risk Level Change |
|---|---|---|---|---|
| R-01 | 20 | 12 | 8 | Critical → Medium |
| R-02 | 20 | 14 | 6 | Critical → Medium |
| R-03 | 20 | 10 | 10 | Critical → Medium |
| R-04 | 16 | 12 | 4 | High → Medium |
| R-05 | 16 | 8 | 8 | High → Low |
| R-06 | 15 | 10 | 5 | High → Medium |
| R-07 | 15 | 9 | 6 | High → Low |
| R-08 | 12 | 6 | 6 | Medium → Low |
| R-09 | 12 | 8 | 4 | Medium → Low |
| R-10 | 9 | 4 | 5 | Low → Very Low |

---

## 7. Risk Treatment Plan

### 7.1 Treatment Approach

For each identified risk, CloudBridge applies one of four treatment options:

| Treatment | Description | Count |
|---|---|---|
| **Mitigate** | Implement controls to reduce likelihood and/or impact | 22 |
| **Transfer** | Shift financial risk via insurance or contractual agreements | 3 |
| **Accept** | Acknowledge and monitor (residual risk within appetite) | 2 |
| **Avoid** | Eliminate the activity giving rise to the risk | 0 |

### 7.2 Treatment Details

#### R-01: Data Breach via Compromised Customer Credentials
- **Treatment:** Mitigate
- **Current controls:** MFA, Okta SSO, session timeout, behavioral anomaly detection
- **Additional controls planned:** Implement FIDO2/WebAuthn passwordless authentication, deploy user behavior analytics (UBA), enforce session risk scoring
- **Target residual score:** 10
- **Owner:** Raj Patel, CTO
- **Timeline:** Q4 2026

#### R-02: Supply Chain Attack via Third-Party Vendor
- **Treatment:** Mitigate
- **Current controls:** Annual vendor risk assessments, SOC 2 report reviews, contractual SLAs
- **Additional controls planned:** Implement continuous vendor monitoring platform, establish vendor security scorecard program, require penetration testing reports from critical vendors
- **Target residual score:** 12
- **Owner:** James Mitchell, CISO
- **Timeline:** Q1 2027

#### R-03: Ransomware Targeting Production Systems
- **Treatment:** Mitigate
- **Current controls:** Endpoint EDR, immutable backups, network segmentation
- **Additional controls planned:** Deploy air-gapped backup solution, implement tabletop exercise program, deploy anti-ransomware on critical servers
- **Target residual score:** 10
- **Owner:** Sarah Kim, Head of Engineering
- **Timeline:** Q4 2026

#### R-04: Insider Threat / Data Exfiltration by Employee
- **Treatment:** Mitigate
- **Current controls:** DLP alerts, least-privilege access, termination access reviews
- **Additional controls planned:** Deploy UEBA solution, implement data classification labeling, establish insider threat program with cross-functional team
- **Target residual score:** 10
- **Owner:** James Mitchell, CISO
- **Timeline:** Q1 2027

#### R-05: Cloud Misconfiguration Leading to Data Exposure
- **Treatment:** Mitigate
- **Current controls:** Infrastructure as Code (Terraform), AWS Config rules, periodic security audits
- **Additional controls planned:** Implement CSPM tool with real-time monitoring, automate compliance checks in CI/CD pipeline, deploy cloud security posture management
- **Target residual score:** 8
- **Owner:** Sarah Kim, Head of Engineering
- **Timeline:** Q4 2026

#### R-06: Compliance Violation (GDPR/CCPA)
- **Treatment:** Mitigate
- **Current controls:** Data mapping register, privacy notice, DPO engagement
- **Additional controls planned:** Deploy privacy management platform, implement automated consent management, conduct DPIA for all high-risk processing
- **Target residual score:** 8
- **Owner:** Lisa Chen, Compliance Manager
- **Timeline:** Q1 2027

#### R-07: Service Downtime Due to Insufficient BC/DR
- **Treatment:** Mitigate
- **Current controls:** Multi-AZ deployment, RDS read replicas, automated backup policy
- **Additional controls planned:** Develop and test formal BCP/DRP document, conduct bi-annual tabletop exercises, implement cross-region failover
- **Target residual score:** 9
- **Owner:** Sarah Kim, Head of Engineering
- **Timeline:** Q2 2027

#### R-08: API Abuse / DDoS Attack
- **Treatment:** Mitigate
- **Current controls:** Rate limiting, AWS WAF, CloudFront CDN, AWS Shield Standard
- **Additional controls planned:** Upgrade to AWS Shield Advanced, implement API gateway with throttling policies, deploy bot detection
- **Target residual score:** 6
- **Owner:** Raj Patel, CTO
- **Timeline:** Q4 2026

#### R-09: Privilege Misuse by IT Administrator
- **Treatment:** Mitigate
- **Current controls:** PAM solution (CyberArk), session recording, approval workflows
- **Additional controls planned:** Implement just-in-time (JIT) privileged access, enforce separation of duties for critical systems, deploy privileged access analytics
- **Target residual score:** 6
- **Owner:** Raj Patel, CTO
- **Timeline:** Q1 2027

#### R-10: Physical Security Breach at AWS Data Center
- **Treatment:** Transfer
- **Current controls:** AWS shared responsibility model, AWS SOC 2/ISO reports
- **Additional controls planned:** Verify AWS compliance certifications annually, review AWS security whitepapers, include AWS in vendor management program
- **Target residual score:** 4
- **Owner:** James Mitchell, CISO
- **Timeline:** Ongoing

---

## 8. Risk Register Summary

| Risk Level | Inherent Count | Residual Count |
|---|---|---|
| Critical (20–25) | 3 | 0 |
| High (15–19) | 4 | 0 |
| Medium (10–14) | 2 | 5 |
| Low (5–9) | 1 | 4 |
| Very Low (1–4) | 0 | 1 |
| **Total** | **10** | **10** |

### Risk Distribution by Category

| Risk Category | Count | Percentage |
|---|---|---|
| Technical / Cybersecurity | 5 | 50% |
| Third-Party / Supply Chain | 1 | 10% |
| Compliance / Regulatory | 1 | 10% |
| Operational / Resilience | 1 | 10% |
| Insider / Human | 2 | 20% |
| Physical / Environmental | 0 | 0% |

---

## 9. Risk Acceptance

The following residual risks have been formally accepted by the CISO within CloudBridge's risk appetite:

| Risk ID | Residual Score | Rationale | Approved By | Review Date |
|---|---|---|---|---|
| R-10 | 4 | Physical security is AWS responsibility; risk covered by shared responsibility model and AWS certifications | James Mitchell | June 20, 2026 |
| (Various low risks) | <10 | Below risk appetite threshold; subject to annual review | James Mitchell | June 20, 2026 |

---

## 10. Next Steps

1. **Approve treatment plans** — CISO and CEO sign off on risk treatment approach
2. **Assign owners** — Each treatment action assigned to responsible party
3. **Implement controls** — Phase 1 and Phase 2 controls per remediation roadmap
4. **Review quarterly** — Risk register reviewed by Security Committee every quarter
5. **Reassessment** — Full risk assessment to be repeated annually or upon significant change

---

## Document Approvals

| Role | Name | Signature | Date |
|---|---|---|---|
| CISO | James Mitchell | | |
| CEO | Amanda Foster | | |
| Compliance Manager | Lisa Chen | | |
