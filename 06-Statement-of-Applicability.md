# Statement of Applicability

## CloudBridge Technologies Inc. — ISO 27001:2022

| Document Information | |
|---|---|
| Document Owner | James Mitchell, CISO |
| Prepared By | Lisa Chen, Compliance Manager |
| Date | June 20, 2026 |
| Version | 1.0 |
| Classification | Confidential |
| Review Frequency | Annually or upon significant change |

---

## Document Control

| Version | Date | Author | Description of Change |
|---|---|---|---|
| 0.1 | June 10, 2026 | Lisa Chen | Initial draft |
| 0.2 | June 15, 2026 | James Mitchell | CISO review |
| 0.3 | June 18, 2026 | Amanda Foster | Executive review |
| 1.0 | June 20, 2026 | Lisa Chen | Approved version |

---

## 1. ISMS Scope Statement

The Information Security Management System (ISMS) of **CloudBridge Technologies Inc.** covers the design, development, operation, and support of the CloudBridge supply chain visibility platform, including all associated infrastructure, data, personnel, processes, and third-party services that support the delivery of the platform to customers.

**In-scope elements:**
- CloudBridge SaaS platform (production, staging, development environments)
- AWS cloud infrastructure (US East, US West regions)
- Supporting services: Okta (identity), Splunk (SIEM), Datadog (monitoring), GitHub (source control)
- Corporate network and endpoints at Atlanta headquarters
- All employees, contractors, and interns with access to CloudBridge systems
- Customer data processed on behalf of customers (PII, supply chain data)
- Third-party vendors providing services to the platform

**Out-of-scope elements:**
- Customer on-premise systems and networks
- AWS physical data center infrastructure (shared responsibility model)
- Personal devices not used for CloudBridge business
- Legacy systems decommissioned prior to May 2026

**Scope justification:** This scope encompasses all systems, assets, and processes required to deliver the CloudBridge platform to customers and aligns with the existing SOC 2 Type II boundary. The ISMS scope will be reviewed annually and updated as the organization grows.

---

## 2. Applicability Summary

| Control Theme | Total Controls | Applicable | Not Applicable |
|---|---|---|---|
| A.5 — Organizational Controls | 37 | 35 | 2 |
| A.6 — People Controls | 8 | 7 | 1 |
| A.7 — Physical Controls | 14 | 12 | 2 |
| A.8 — Technological Controls | 34 | 34 | 0 |
| **Total** | **93** | **88** | **5** |

| Implementation Status | Count | Percentage |
|---|---|---|
| Fully Implemented (FI) | 35 | 38% |
| Partially Implemented (PI) | 32 | 34% |
| Not Implemented (NI) | 21 | 23% |
| Not Applicable (NA) | 5 | 5% |
| **Total** | **93** | **100%** |

---

## 3. Statement of Applicability — Detailed Control Table

### 3.1 Organizational Controls (A.5)

| Control ID | Control Name | Applicable | Justification (if NA) | Current Status | Target Implementation |
|---|---|---|---|---|---|
| A.5.1 | Policies for information security | Yes | | PI | Month 6 |
| A.5.2 | Information security roles and responsibilities | Yes | | FI | N/A |
| A.5.3 | Segregation of duties | Yes | | PI | Month 6 |
| A.5.4 | Management responsibilities | Yes | | FI | N/A |
| A.5.5 | Contact with authorities | Yes | | NI | Month 4 |
| A.5.6 | Contact with special interest groups | Yes | | NI | Month 5 |
| A.5.7 | Threat intelligence | Yes | | PI | Month 6 |
| A.5.8 | Information security in project management | Yes | | NI | Month 7 |
| A.5.9 | Inventory of information and other associated assets | Yes | | PI | Month 5 |
| A.5.10 | Acceptable use of information and other associated assets | Yes | | PI | Month 4 |
| A.5.11 | Return of assets | **No** | No physical assets exist at CloudBridge. All information assets are digital. Employee offboarding access revocation is handled through automated Okta workflows. Formal asset return procedures are not required as there are no laptops, phones, or physical devices issued to employees (BYOD policy in effect). | NA | N/A |
| A.5.12 | Classification of information | Yes | | PI | Month 6 |
| A.5.13 | Labelling of information | Yes | | NI | Month 7 |
| A.5.14 | Information transfer | Yes | | PI | Month 5 |
| A.5.15 | Access control | Yes | | PI | Month 5 |
| A.5.16 | Identity management | Yes | | FI | N/A |
| A.5.17 | Authentication information | Yes | | FI | N/A |
| A.5.18 | Access rights | Yes | | PI | Month 6 |
| A.5.19 | Information security in supplier relationships | Yes | | NI | Month 6 |
| A.5.20 | Addressing information security within supplier agreements | Yes | | NI | Month 7 |
| A.5.21 | Managing information security in the ICT supply chain | **No** | CloudBridge operates a single-tier SaaS model with direct enterprise customers. There is no ICT supply chain where CloudBridge integrates third-party code, hardware, or sub-processors into products resold to end customers. Standard vendor management (A.5.19/A.5.20) covers supplier risk adequately. | NA | N/A |
| A.5.22 | Monitoring, review and change management of supplier services | Yes | | NI | Month 7 |
| A.5.23 | Information security for use of cloud services | Yes | | PI | Month 5 |
| A.5.24 | Information security incident management planning and preparation | Yes | | PI | Month 6 |
| A.5.25 | Assessment and decision on information security events | Yes | | FI | N/A |
| A.5.26 | Response to information security incidents | Yes | | FI | N/A |
| A.5.27 | Learning from information security incidents | Yes | | PI | Month 7 |
| A.5.28 | Collection of evidence | Yes | | NI | Month 6 |
| A.5.29 | Information security during disruption | Yes | | NI | Month 8 |
| A.5.30 | ICT readiness for business continuity | Yes | | NI | Month 8 |
| A.5.31 | Legal, statutory, regulatory and contractual requirements | Yes | | PI | Month 5 |
| A.5.32 | Intellectual property rights | Yes | | FI | N/A |
| A.5.33 | Protection of records | Yes | | PI | Month 6 |
| A.5.34 | Privacy and protection of PII | Yes | | PI | Month 5 |
| A.5.35 | Independent review of information security | Yes | | NI | Month 9 |
| A.5.36 | Compliance with policies, rules and standards for information security | Yes | | PI | Month 5 |
| A.5.37 | Documented operating procedures | Yes | | NI | Month 5 |

### 3.2 People Controls (A.6)

| Control ID | Control Name | Applicable | Justification (if NA) | Current Status | Target Implementation |
|---|---|---|---|---|---|
| A.6.1 | Screening | Yes | | FI | N/A |
| A.6.2 | Terms and conditions of employment | Yes | | FI | N/A |
| A.6.3 | Information security awareness, education and training | Yes | | PI | Month 5 |
| A.6.4 | Disciplinary process | Yes | | FI | N/A |
| A.6.5 | Responsibilities after termination or change of employment | Yes | | FI | N/A |
| A.6.6 | Confidentiality or non-disclosure agreements | **No** | Confidentiality obligations are governed by CloudBridge's standard legal agreements (employment contracts, customer terms of service, vendor agreements) under a separate legal framework. ISO 27001-specific NDA procedures are not required as existing legal mechanisms provide equivalent protection and are managed by the legal department outside the ISMS. | NA | N/A |
| A.6.7 | Remote working | Yes | | PI | Month 4 |
| A.6.8 | Information security event reporting | Yes | | NI | Month 4 |

### 3.3 Physical Controls (A.7)

| Control ID | Control Name | Applicable | Justification (if NA) | Current Status | Target Implementation |
|---|---|---|---|---|---|
| A.7.1 | Physical security perimeters | Yes | | FI | N/A |
| A.7.2 | Physical entry | Yes | | FI | N/A |
| A.7.3 | Securing offices, rooms and facilities | Yes | | FI | N/A |
| A.7.4 | Physical security monitoring | Yes | | FI | N/A |
| A.7.5 | Protecting against physical and environmental threats | Yes | | FI | N/A |
| A.7.6 | Working in secure areas | Yes | | FI | N/A |
| A.7.7 | Clear desk and clear screen | Yes | | PI | Month 4 |
| A.7.8 | Equipment siting and protection | Yes | | FI | N/A |
| A.7.9 | Security of assets off-premises | Yes | | PI | Month 4 |
| A.7.10 | Storage media | Yes | | NI | Month 6 |
| A.7.11 | Supporting utilities | Yes | | FI | N/A |
| A.7.12 | Cabling security | Yes | | FI | N/A |
| A.7.13 | Equipment maintenance | **No** | CloudBridge operates a cloud-native infrastructure with no on-premise servers, network equipment, or physical hardware requiring maintenance. All infrastructure runs on AWS, which is responsible for equipment maintenance under the shared responsibility model. AWS data center maintenance is covered by AWS's SOC 2 and ISO 27001 certifications. | NA | N/A |
| A.7.14 | Secure disposal or re-use of equipment | **No** | CloudBridge does not own or operate any physical IT equipment requiring disposal. No servers, storage devices, or networking hardware are under CloudBridge's physical control. Employee BYOD devices are not corporately owned and are not subject to equipment disposal procedures. AWS handles secure decommissioning of cloud hardware under its certified programs. | NA | N/A |

### 3.4 Technological Controls (A.8)

| Control ID | Control Name | Applicable | Justification (if NA) | Current Status | Target Implementation |
|---|---|---|---|---|---|
| A.8.1 | User endpoint devices | Yes | | FI | N/A |
| A.8.2 | Privileged access rights | Yes | | PI | Month 5 |
| A.8.3 | Information access restriction | Yes | | PI | Month 5 |
| A.8.4 | Access to source code | Yes | | FI | N/A |
| A.8.5 | Secure authentication | Yes | | FI | N/A |
| A.8.6 | Capacity management | Yes | | PI | Month 6 |
| A.8.7 | Protection against malware | Yes | | FI | N/A |
| A.8.8 | Management of technical vulnerabilities | Yes | | PI | Month 5 |
| A.8.9 | Configuration management | Yes | | PI | Month 6 |
| A.8.10 | Information deletion | Yes | | NI | Month 7 |
| A.8.11 | Data masking | Yes | | NI | Month 8 |
| A.8.12 | Data leakage prevention | Yes | | NI | Month 7 |
| A.8.13 | Information backup | Yes | | FI | N/A |
| A.8.14 | Redundancy of information processing facilities | Yes | | FI | N/A |
| A.8.15 | Logging | Yes | | FI | N/A |
| A.8.16 | Monitoring activities | Yes | | FI | N/A |
| A.8.17 | Clock synchronization | Yes | | FI | N/A |
| A.8.18 | Use of privileged utility programs | Yes | | PI | Month 5 |
| A.8.19 | Installation of software on operational systems | Yes | | PI | Month 6 |
| A.8.20 | Network security | Yes | | FI | N/A |
| A.8.21 | Security of network services | Yes | | FI | N/A |
| A.8.22 | Segregation of networks | Yes | | FI | N/A |
| A.8.23 | Web filtering | Yes | | PI | Month 5 |
| A.8.24 | Use of cryptography | Yes | | PI | Month 5 |
| A.8.25 | Secure development life cycle | Yes | | PI | Month 7 |
| A.8.26 | Application security requirements | Yes | | PI | Month 6 |
| A.8.27 | Secure system architecture and engineering principles | Yes | | FI | N/A |
| A.8.28 | Secure coding | Yes | | PI | Month 6 |
| A.8.29 | Security testing in development and acceptance | Yes | | NI | Month 8 |
| A.8.30 | Outsourced development | Yes | | NI | Month 7 |
| A.8.31 | Separation of development, test and production environments | Yes | | FI | N/A |
| A.8.32 | Change management | Yes | | FI | N/A |
| A.8.33 | Test information | Yes | | NI | Month 6 |
| A.8.34 | Protection of information systems during audit testing | Yes | | NI | Month 7 |

---

## 4. Not Applicable Controls — Detailed Justification

| Control ID | Control Name | Justification for Exclusion |
|---|---|---|
| A.5.11 | Return of assets | CloudBridge operates a BYOD policy and does not issue company-owned laptops, phones, or physical devices. All information assets are digital and cloud-hosted. Employee offboarding procedures in Okta automatically revoke system access, rendering physical asset return procedures unnecessary. |
| A.5.21 | Managing information security in the ICT supply chain | CloudBridge is a single-tier SaaS provider selling directly to enterprise customers. The company does not embed third-party components into products that are resold, nor does it have an ICT supply chain that distributes hardware or software through intermediaries. Vendor management controls (A.5.19, A.5.20, A.5.22) adequately address ICT supplier risk. |
| A.6.6 | Confidentiality or non-disclosure agreements | Confidentiality obligations are fully addressed through CloudBridge's standard employment contracts, customer terms of service, and vendor agreements, all administered by the legal department under a separate governance framework. ISO 27001-specific NDA procedures would create duplication without additional risk reduction. |
| A.7.13 | Equipment maintenance | CloudBridge is a cloud-native company with zero on-premise servers, network equipment, or physical infrastructure. All production infrastructure runs on AWS, which maintains its own ISO 27001-certified data center maintenance program. The shared responsibility model assigns equipment maintenance entirely to AWS. |
| A.7.14 | Secure disposal or re-use of equipment | CloudBridge does not own or control any physical IT equipment requiring secure disposal. No servers, storage media, or networking hardware exist on-premise. Employee personal devices used under BYOD are not corporately owned. AWS manages secure decommissioning under its certified asset disposal program. |

---

## 5. Applicable Controls Summary by Implementation Status

### Fully Implemented (FI) — 35 Controls

| Theme | Count | Control IDs |
|---|---|---|
| A.5 — Organizational | 7 | 5.2, 5.4, 5.16, 5.17, 5.25, 5.26, 5.32 |
| A.6 — People | 4 | 6.1, 6.2, 6.4, 6.5 |
| A.7 — Physical | 9 | 7.1, 7.2, 7.3, 7.4, 7.5, 7.6, 7.8, 7.11, 7.12 |
| A.8 — Technological | 15 | 8.1, 8.4, 8.5, 8.7, 8.13, 8.14, 8.15, 8.16, 8.17, 8.20, 8.21, 8.22, 8.27, 8.31, 8.32 |

### Partially Implemented (PI) — 32 Controls

| Theme | Count | Control IDs |
|---|---|---|
| A.5 — Organizational | 16 | 5.1, 5.3, 5.7, 5.9, 5.10, 5.12, 5.14, 5.15, 5.18, 5.23, 5.24, 5.27, 5.31, 5.33, 5.34, 5.36 |
| A.6 — People | 2 | 6.3, 6.7 |
| A.7 — Physical | 2 | 7.7, 7.9 |
| A.8 — Technological | 12 | 8.2, 8.3, 8.6, 8.8, 8.9, 8.18, 8.19, 8.23, 8.24, 8.25, 8.26, 8.28 |

### Not Implemented (NI) — 21 Controls

| Theme | Count | Control IDs |
|---|---|---|
| A.5 — Organizational | 12 | 5.5, 5.6, 5.8, 5.13, 5.19, 5.20, 5.22, 5.28, 5.29, 5.30, 5.35, 5.37 |
| A.6 — People | 1 | 6.8 |
| A.7 — Physical | 1 | 7.10 |
| A.8 — Technological | 7 | 8.10, 8.11, 8.12, 8.29, 8.30, 8.33, 8.34 |

---

## 6. Sign-Off

This Statement of Applicability has been reviewed and approved by the following:

| Role | Name | Signature | Date |
|---|---|---|---|
| Chief Information Security Officer | James Mitchell | | |
| Chief Executive Officer | Amanda Foster | | |
| Compliance Manager | Lisa Chen | | |

---

## 7. Review Cycle

This SoA will be reviewed:
- **Annually** as part of the ISMS management review process
- **Upon significant change** to the organization, technology stack, or regulatory environment
- **Prior to certification audit** to ensure continued accuracy

The next scheduled review is **June 2027**.
