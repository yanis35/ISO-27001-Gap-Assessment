# ISO 27001 Gap Assessment — Findings Register

**Company:** CloudBridge Technologies Inc.
**Assessment Period:** May 12 – June 20, 2026
**Version:** 1.0
**Date:** June 20, 2026

## Findings Summary

| Metric | Value |
|---|---|
| Total Findings | 48 |
| Critical (Score 20-25) | 5 |
| High (Score 15-19) | 14 |
| Medium (Score 10-14) | 18 |
| Low (Score 5-9) | 11 |

## Risk Rating Scale

| Rating | Score Range | Definition |
|---|---|---|
| Critical | 20-25 | Immediate threat to ISMS viability. Requires urgent remediation within 30 days. |
| High | 15-19 | Significant gap that undermines multiple controls. Remediation within 60 days. |
| Medium | 10-14 | Moderate gap requiring attention. Remediation within 90 days. |
| Low | 5-9 | Minor improvement opportunity. Remediation within 120 days. |

## Risk Score Formula

Risk Score = Likelihood (1-5) x Impact (1-5)

---

## Critical Findings (5)

### ISO-F-001: No Formal ISMS Policy Framework
| Field | Value |
|---|---|
| **Clause** | A.5.1.1, A.6.1.1 |
| **Risk Rating** | Critical |
| **Risk Score** | 25 |
| **Status** | Open |
| **Description** | CloudBridge has not established an ISMS-level policy framework aligned with ISO 27001 requirements. The existing information security policy is a standalone document that lacks ISMS scope definition, documented security objectives, and management commitment to continual improvement. No top-level ISMS policy exists to govern the overall information security management system, and information security roles and responsibilities are not formally defined in the context of ISMS governance. |
| **Recommendation** | Develop and approve an ISMS policy framework that includes: ISMS scope and boundaries, information security objectives, management commitment statement, roles and responsibilities for ISMS governance, and alignment with ISO 27001 Clause 5 requirements. Establish a policy review cadence and assign ownership to the CISO. |

### ISO-F-002: No Comprehensive Asset Inventory or Classification
| Field | Value |
|---|---|
| **Clause** | A.8.1.1, A.8.2.1 |
| **Risk Rating** | Critical |
| **Risk Score** | 23 |
| **Status** | Open |
| **Description** | CloudBridge does not maintain a comprehensive, up-to-date inventory of information assets. While AWS resource tagging provides partial visibility into cloud infrastructure, there is no centralized asset register covering data assets, software licenses, intellectual property, and business information. Information assets are not classified according to confidentiality, integrity, and availability requirements. This absence undermines risk assessment, access control, and business continuity planning. |
| **Recommendation** | Implement an asset management program with a formal asset register identifying all information assets, owners, classifications, and retention requirements. Establish asset classification criteria (confidential, internal, public) and align classification labels with data handling procedures. Assign asset ownership to business process owners. |

### ISO-F-003: No Formal Access Review Process
| Field | Value |
|---|---|
| **Clause** | A.9.2.5 |
| **Risk Rating** | Critical |
| **Risk Score** | 22 |
| **Status** | Open |
| **Description** | CloudBridge has no recurring access review process to validate that user access rights remain appropriate. User provisioning occurs through Okta and AWS IAM, but there is no scheduled review of user entitlements, no attestation process for managers, and no formal removal of orphaned or excessive permissions. The last ad-hoc review of AWS IAM roles identified 47 stale accounts and 12 users with administrative privileges inconsistent with their job functions. |
| **Recommendation** | Establish a quarterly access review process covering all critical systems (AWS, GitHub, Okta, Datadog, PostgreSQL, production environments). Define review workflows with manager attestation, document review results, and remediate excessive privileges within agreed timelines. Automate access reviews where possible using identity governance tools. |

### ISO-F-004: No Formal Access Control Policy
| Field | Value |
|---|---|
| **Clause** | A.9.1.1, A.9.1.2 |
| **Risk Rating** | Critical |
| **Risk Score** | 21 |
| **Status** | Open |
| **Description** | CloudBridge has not documented an access control policy that defines access control rules, rights, and restrictions. While technical access controls exist through Okta SSO, AWS IAM, and application-level RBAC, there is no overarching policy document covering user registration, privileged access management, password standards, remote access requirements, and network access restrictions. This creates inconsistent access management practices across different systems and teams. |
| **Recommendation** | Develop and implement an access control policy aligned with ISO 27001 A.9 requirements. Define user lifecycle management procedures including registration, provisioning, authentication, review, and revocation. Establish privileged access management requirements and document network access control rules. |

### ISO-F-005: Business Continuity Plans Not Tested
| Field | Value |
|---|---|
| **Clause** | A.17.1.2, A.17.1.3 |
| **Risk Rating** | Critical |
| **Risk Score** | 20 |
| **Status** | Open |
| **Description** | CloudBridge has developed a business continuity plan covering major disaster scenarios, but the plan has never been tested or exercised. There are no documented tabletop exercises, simulation tests, or full-scale recovery drills. Key personnel are unfamiliar with their BC roles, and the plan's assumptions about recovery time objectives and recovery point objectives have not been validated. Dependencies on AWS availability zones and third-party services have not been tested for continuity. |
| **Recommendation** | Schedule and execute a tabletop exercise within 30 days, followed by a technical recovery test within 90 days. Document test results, identify gaps, and update the BC plan accordingly. Establish an annual BC testing calendar with defined scenarios, success criteria, and post-exercise remediation tracking. |

---

## High Findings (14)

### ISO-F-006: No Policy Review or Version Control Process
| Field | Value |
|---|---|
| **Clause** | A.5.1.2 |
| **Risk Rating** | High |
| **Risk Score** | 19 |
| **Status** | Open |
| **Description** | CloudBridge's information security policies lack a formal review schedule and version control process. The Information Security Policy has not been reviewed since its initial publication in 2023. There is no documented process for evaluating policy effectiveness, incorporating regulatory changes, or retiring obsolete policies. This increases the risk that policies become outdated and misaligned with operational realities. |
| **Recommendation** | Establish a policy management framework with a 12-month review cycle for all security policies. Document review criteria, approval workflows, and version histories. Assign policy ownership to functional leaders and maintain a policy register with effective dates and next review dates. |

### ISO-F-007: Information Security Not Integrated Into Project Management
| Field | Value |
|---|---|
| **Clause** | A.6.1.5 |
| **Risk Rating** | High |
| **Risk Score** | 18 |
| **Status** | Open |
| **Description** | Information security requirements are not systematically addressed within CloudBridge's project management lifecycle. Engineering projects managed in Jira do not include security review gates, threat modeling requirements, or security acceptance criteria. Security is engaged reactively rather than as a stakeholder in project planning and design phases. This leads to security controls being retrofitted after deployment. |
| **Recommendation** | Integrate information security into the project management methodology. Define security review checkpoints at project initiation, design, development, and go-live phases. Provide project managers with security requirements checklists and establish security representation in project steering committees. |

### ISO-F-008: Inconsistent Background Screening Process
| Field | Value |
|---|---|
| **Clause** | A.7.1.1 |
| **Risk Rating** | High |
| **Risk Score** | 17 |
| **Status** | Open |
| **Description** | Background screening at CloudBridge is applied inconsistently across the workforce. Full-time US-based employees undergo background checks, but international contractors, remote workers, and temporary staff are not consistently screened. There is no documented screening policy defining the scope, frequency, and type of checks based on role risk levels. The screening process is not linked to the onboarding workflow, and results are not systematically documented. |
| **Recommendation** | Develop a risk-based background screening policy covering all employee and contractor types. Define screening levels based on role sensitivity and data access. Integrate screening completion into the onboarding gating process and maintain screening records in HR systems. Review and update screening criteria annually. |

### ISO-F-009: No Information Classification Scheme
| Field | Value |
|---|---|
| **Clause** | A.8.2.1 |
| **Risk Rating** | High |
| **Risk Score** | 16 |
| **Status** | Open |
| **Description** | CloudBridge lacks a formal information classification scheme to categorize data assets by sensitivity and criticality. Data is stored across AWS S3 buckets, PostgreSQL databases, and collaboration tools without consistent classification labels. There are no documented classification levels (e.g., public, internal, confidential, restricted) or associated handling requirements. This prevents the application of proportional security controls based on data sensitivity. |
| **Recommendation** | Implement an information classification policy defining classification levels, criteria, and handling procedures. Label data assets according to classification at creation. Train employees on classification requirements and integrate classification labels into data loss prevention and access control mechanisms. |

### ISO-F-010: No Documented Access Control Policy
| Field | Value |
|---|---|
| **Clause** | A.9.1.1 |
| **Risk Rating** | High |
| **Risk Score** | 19 |
| **Status** | Open |
| **Description** | While CloudBridge enforces technical access controls through Okta SSO and AWS IAM, there is no formal access control policy document governing how access rights are granted, modified, and revoked across the organization. User access is provisioned inconsistently between systems, and there are no documented rules for role-based access, network access restrictions, or segregation of duties. This creates compliance gaps and operational risk. |
| **Recommendation** | Create an access control policy that defines access principles, user registration and de-registration procedures, privileged access management, password requirements, and network access controls. Align the policy with business requirements and ISO 27001 A.9 control objectives. |

### ISO-F-011: Privileged Access Not Adequately Managed
| Field | Value |
|---|---|
| **Clause** | A.9.2.3 |
| **Risk Rating** | High |
| **Risk Score** | 18 |
| **Status** | Open |
| **Description** | Privileged access at CloudBridge is not managed according to the principle of least privilege. Several engineering team members retain AWS console administrative access, and 23 IAM users have policies that grant broad permissions beyond their functional requirements. There is no documented privileged access management process, no regular review of administrative accounts, and no use of just-in-time privileged access mechanisms for critical systems. |
| **Recommendation** | Implement a privileged access management program including: inventory of all privileged accounts, role-based privilege assignment, just-in-time access for administrative functions, quarterly privileged access reviews, and monitoring of privileged account activity. Consider deploying a PAM solution for AWS and production environments. |

### ISO-F-012: No Cryptographic Policy
| Field | Value |
|---|---|
| **Clause** | A.10.1.1 |
| **Risk Rating** | High |
| **Risk Score** | 17 |
| **Status** | Open |
| **Description** | CloudBridge uses encryption extensively (TLS 1.3 for data in transit, AES-256 for data at rest in AWS and PostgreSQL), but there is no documented cryptographic policy governing algorithm selection, key strengths, encryption scope, and use cases. Cryptographic controls are implemented ad hoc by engineering teams without centralized guidance. There is no process for monitoring cryptographic deprecation or ensuring compliance with industry standards. |
| **Recommendation** | Develop and implement a cryptographic policy that defines approved algorithms, key lengths, cryptographic protocol requirements, and encryption requirements for different data classifications. Establish a cryptographic review process to track algorithm deprecation timelines and ensure compliance with industry standards such as NIST SP 800-175. |

### ISO-F-013: Change Management Not Formalized
| Field | Value |
|---|---|
| **Clause** | A.12.1.2 |
| **Risk Rating** | High |
| **Risk Score** | 16 |
| **Status** | Open |
| **Description** | CloudBridge's change management process relies primarily on GitHub pull requests and informal team coordination rather than a formalized change management procedure. There is no documented change management policy, no change advisory board, and no consistent change categorization (standard, normal, emergency). Changes to production infrastructure and applications lack standardized risk assessment, testing, approval, and post-implementation review steps. |
| **Recommendation** | Implement a formal change management process with defined change types, risk assessment criteria, approval workflows, and post-implementation review requirements. Establish a Change Advisory Board with representatives from engineering, security, and operations. Integrate change management with the existing GitHub Actions CI/CD pipeline. |

### ISO-F-014: No Network Segregation Controls
| Field | Value |
|---|---|
| **Clause** | A.13.1.3 |
| **Risk Rating** | High |
| **Risk Score** | 18 |
| **Status** | Open |
| **Description** | CloudBridge operates its application and data infrastructure within AWS VPCs but has not implemented formal network segmentation between environments. Development, staging, and production workloads share network connectivity without isolation controls. There is no documented network segmentation policy, and network access control lists are not maintained consistently. This increases the risk of lateral movement in the event of a compromise and complicates compliance with data isolation requirements. |
| **Recommendation** | Design and implement network segmentation between development, staging, and production environments. Enforce network access controls using security groups, network ACLs, and separate VPCs or AWS accounts. Document the network architecture and segmentation rules. Implement network monitoring to detect unauthorized traffic flows. |

### ISO-F-015: No Secure Development Policy
| Field | Value |
|---|---|
| **Clause** | A.14.2.1 |
| **Risk Rating** | High |
| **Risk Score** | 17 |
| **Status** | Open |
| **Description** | CloudBridge's software development lifecycle does not include a formal secure development policy. While the engineering team follows general coding standards and uses GitHub Actions for CI/CD, there are no mandatory security requirements for code development, no security coding guidelines, and no consistent security testing gates in the deployment pipeline. Security vulnerabilities are addressed reactively rather than prevented during development. |
| **Recommendation** | Develop and implement a secure development policy covering security requirements gathering, secure coding standards, static and dynamic application security testing, dependency vulnerability scanning, and security acceptance criteria. Integrate security testing tools (SAST, DAST, SCA) into the CI/CD pipeline and establish a policy for addressing identified vulnerabilities before deployment. |

### ISO-F-016: Supplier Security Not Standardized
| Field | Value |
|---|---|
| **Clause** | A.15.1.1, A.15.1.2 |
| **Risk Rating** | High |
| **Risk Score** | 16 |
| **Status** | Open |
| **Description** | CloudBridge engages with approximately 40 third-party vendors and service providers, including AWS, Datadog, Splunk, Okta, and GitHub. Security assessments are not consistently performed during vendor onboarding, and supplier agreements do not uniformly include information security requirements. There is no centralized supplier register, no tiered classification of suppliers based on risk, and no ongoing monitoring of supplier security posture. |
| **Recommendation** | Establish a supplier security program with vendor risk classification (critical, high, medium, low), standardized security assessment questionnaires, contractual security requirements, and periodic reassessment cycles. Create a supplier register and assign ownership for supplier relationship management. Review existing contracts for security clause adequacy. |

### ISO-F-017: Incident Response Not Aligned With ISMS
| Field | Value |
|---|---|
| **Clause** | A.16.1.1 |
| **Risk Rating** | High |
| **Risk Score** | 18 |
| **Status** | Open |
| **Description** | CloudBridge has a SOC 2-aligned incident response plan that covers security event detection, analysis, containment, and eradication. However, the plan is not structured to meet ISO 27001 ISMS requirements. It lacks defined incident classification criteria aligned with information security objectives, does not specify reporting timelines to management, and does not include a process for post-incident reviews that feed into ISMS continual improvement. Incident documentation is inconsistent. |
| **Recommendation** | Update the incident response plan to align with ISO 27001 A.16 requirements. Define incident classification levels based on business impact. Establish reporting requirements to ISMS management and the CISO. Implement a formal lessons-learned process that feeds findings into the risk assessment and corrective action workflows. |

### ISO-F-018: No Business Continuity Strategy Alignment
| Field | Value |
|---|---|
| **Clause** | A.17.1.1 |
| **Risk Rating** | High |
| **Risk Score** | 15 |
| **Status** | Open |
| **Description** | The business continuity plan at CloudBridge was developed independently of the ISMS and is not aligned with information security continuity requirements. Business impact analysis has not been conducted for information security incidents, and continuity requirements for security functions such as identity management, logging, and access control are not documented. The BC plan assumes infrastructure continuity but does not address continuity of information security controls. |
| **Recommendation** | Conduct a business impact analysis that includes information security functions and identifies critical security processes, dependencies, and continuity requirements. Update the business continuity plan to incorporate ISMS continuity, including security monitoring, incident response, and access management during disruption scenarios. |

### ISO-F-019: No Regulatory Compliance Framework
| Field | Value |
|---|---|
| **Clause** | A.18.1.1 |
| **Risk Rating** | High |
| **Risk Score** | 15 |
| **Status** | Open |
| **Description** | CloudBridge has no systematic process for identifying, monitoring, and tracking applicable legal, regulatory, and contractual obligations. While the company is aware of SOC 2 requirements and GDPR implications for EU customers, there is no compliance register or legal obligations database. Changes to relevant regulations are not tracked, and there is no process for assessing the impact of new or amended legislation on the ISMS. |
| **Recommendation** | Establish a regulatory compliance management process. Create a legal and regulatory obligations register identifying all applicable laws, regulations, and contractual requirements. Assign ownership for monitoring regulatory changes and assessing ISMS impact. Integrate compliance review into the policy management cycle. |

---

## Medium Findings (18)

### ISO-F-020: No Participation in Security Interest Groups
| Field | Value |
|---|---|
| **Clause** | A.6.1.4 |
| **Risk Rating** | Medium |
| **Risk Score** | 14 |
| **Status** | Open |
| **Description** | CloudBridge does not participate in any information security interest groups, industry forums, or threat intelligence sharing communities. The organization has no memberships in ISACAs, FIRST, Cloud Security Alliance, or similar organizations. This limits the organization's visibility into emerging threats, industry best practices, and peer benchmark data that could inform security strategy and control improvements. |
| **Recommendation** | Evaluate and join relevant information security interest groups and threat intelligence sharing communities such as FS-ISAC, IT-ISAC, or sector-specific information sharing organizations. Assign security team members to participate in forums and establish a process for incorporating threat intelligence into security operations. |

### ISO-F-021: No Security Violation Disciplinary Process
| Field | Value |
|---|---|
| **Clause** | A.7.2.3 |
| **Risk Rating** | Medium |
| **Risk Score** | 13 |
| **Status** | Open |
| **Description** | CloudBridge's employee handbook includes general disciplinary procedures but does not address information security violations specifically. There is no documented disciplinary process for security policy breaches, data handling violations, or negligent behavior that results in security incidents. Employees and contractors are not clearly informed of the consequences of security violations, which weakens the deterrent effect of security policies. |
| **Recommendation** | Develop a security-specific disciplinary policy that defines violation categories, investigation procedures, escalation paths, and consequence ranges. Communicate the policy to all employees and contractors. Document all security-related disciplinary actions and track trends for management reporting. |

### ISO-F-022: No Asset Handling Procedures
| Field | Value |
|---|---|
| **Clause** | A.8.2.3 |
| **Risk Rating** | Medium |
| **Risk Score** | 12 |
| **Status** | Open |
| **Description** | CloudBridge does not have documented procedures for handling information assets throughout their lifecycle. There are no formal rules for asset labeling, storage, transmission, or disposal based on classification. Employees handle sensitive data in spreadsheets, collaboration tools, and local storage without consistent guidance on secure handling practices. This increases the risk of inadvertent data exposure or unauthorized disclosure. |
| **Recommendation** | Develop information asset handling procedures aligned with the classification scheme. Define secure handling requirements for each classification level covering storage, transmission, printing, copying, sharing, and disposal. Provide employee training on handling procedures and enforce through technical controls where feasible. |

### ISO-F-023: No Formal Access Removal Process
| Field | Value |
|---|---|
| **Clause** | A.9.2.6 |
| **Risk Rating** | Medium |
| **Risk Score** | 14 |
| **Status** | Open |
| **Description** | When employees or contractors leave CloudBridge or change roles, access revocation is performed manually and inconsistently. There is no automated offboarding workflow integrated with the HR system and identity provider. Access removal from downstream systems (PostgreSQL, Datadog, Splunk, GitHub) relies on manual notifications from managers, leading to delays and orphaned accounts. The average access revocation time is estimated at 5-7 business days. |
| **Recommendation** | Implement an automated user offboarding process integrated with BambooHR and Okta that triggers access revocation across all systems upon termination or role change. Define service-level targets for access removal (same-day for critical systems). Conduct periodic audits of active accounts against the employee roster to identify and remediate orphaned accounts. |

### ISO-F-024: Weak Password Policy
| Field | Value |
|---|---|
| **Clause** | A.9.3.1, A.9.4.3 |
| **Risk Rating** | Medium |
| **Risk Score** | 13 |
| **Status** | Open |
| **Description** | CloudBridge enforces basic password complexity requirements through Okta but does not have a documented password policy aligned with current best practices. Password length requirements are below recommended thresholds, there is no multi-factor authentication enforcement for all users, and service account credentials are managed without a formal secrets management process. Password reuse across non-production systems has been observed. |
| **Recommendation** | Update the password policy to require minimum 12-character passwords, enforce multi-factor authentication for all user accounts including administration, implement a secrets management solution for service accounts and API keys, and disable legacy authentication protocols. Align password requirements with NIST SP 800-63B guidance. |

### ISO-F-025: No Key Management Process
| Field | Value |
|---|---|
| **Clause** | A.10.1.2 |
| **Risk Rating** | Medium |
| **Risk Score** | 12 |
| **Status** | Open |
| **Description** | CloudBridge uses AWS KMS for encryption key management but has no documented key management policy or procedures. Key rotation schedules are not defined, access to cryptographic keys is not regularly audited, and there is no documented process for key generation, distribution, storage, recovery, and destruction. The organization lacks a clear understanding of where encryption keys are used across the technology stack. |
| **Recommendation** | Develop a key management policy covering key generation algorithms, key lengths, rotation schedules, access controls, storage, backup, recovery, and destruction procedures. Document all cryptographic keys used across the organization including their purpose, location, and custodians. Implement automated key rotation where supported. |

### ISO-F-026: Physical Security Not Documented
| Field | Value |
|---|---|
| **Clause** | A.11.1.1, A.11.1.2 |
| **Risk Rating** | Medium |
| **Risk Score** | 11 |
| **Status** | Open |
| **Description** | CloudBridge operates from a shared office space in Atlanta with basic physical security controls including badge access and visitor logs. However, these controls are not formally documented, and there is no physical security policy or procedure manual. Physical security perimeters are not defined on paper, visitor management processes are not standardized, and there is no documented process for granting, modifying, or revoking physical access. |
| **Recommendation** | Document physical security controls in a physical security policy. Define the physical security perimeter, access control procedures, visitor management process, and incident reporting for physical security events. Assign responsibility for physical security management and conduct periodic reviews of physical access rights. |

### ISO-F-027: Log Protection Not Adequate
| Field | Value |
|---|---|
| **Clause** | A.12.4.2 |
| **Risk Rating** | Medium |
| **Risk Score** | 14 |
| **Status** | Open |
| **Description** | CloudBridge sends application and infrastructure logs to Splunk and Datadog, but log integrity protections are not consistently applied. Log sources do not all use tamper-resistant transport, log retention periods are not uniformly defined based on regulatory requirements, and access to log repositories is not restricted based on the principle of least privilege. There is no documented log retention schedule or log protection policy. |
| **Recommendation** | Implement log integrity controls including signed or hashed log transmission, restricted access to log repositories, and immutable log storage for security-relevant logs. Define log retention requirements based on regulatory obligations and business needs. Document the log protection policy and audit log access quarterly. |

### ISO-F-028: No Software Installation Policy
| Field | Value |
|---|---|
| **Clause** | A.12.5.1 |
| **Risk Rating** | Medium |
| **Risk Score** | 13 |
| **Status** | Open |
| **Description** | CloudBridge does not have a documented policy governing software installation on operational systems. Engineering workstations are managed through MDM policies that allow self-service software installation without security review. There is no approved software list, no process for evaluating software security before deployment, and no controls to prevent installation of unauthorized or unlicensed software on production and development systems. |
| **Recommendation** | Develop a software installation policy that defines approved software categories, evaluation criteria, installation authorization procedures, and inventory tracking. Implement application whitelisting or approval-based software deployment for managed endpoints. Establish a process for reviewing and updating the approved software catalog. |

### ISO-F-029: No Restrictions on Software Installation
| Field | Value |
|---|---|
| **Clause** | A.12.6.2 |
| **Risk Rating** | Medium |
| **Risk Score** | 12 |
| **Status** | Open |
| **Description** | CloudBridge does not enforce restrictions on which users can install software on workstations or production systems. Developer workstations have local administrator privileges, allowing installation of arbitrary software packages and tools. There are no technical controls preventing installation of unsigned or untrusted software, and no monitoring of software installation events on endpoints. This expands the attack surface and increases malware risk. |
| **Recommendation** | Restrict software installation privileges to authorized personnel only. Implement endpoint management controls that allow software installation only from approved sources and with proper authorization. Enable monitoring and alerting for software installation events on endpoints and servers. Conduct periodic audits of installed software. |

### ISO-F-030: No Information Transfer Policy
| Field | Value |
|---|---|
| **Clause** | A.13.2.1 |
| **Risk Rating** | Medium |
| **Risk Score** | 14 |
| **Status** | Open |
| **Description** | CloudBridge has no formal policy governing the transfer of information between the organization and external parties. Employees share data through email, Slack, Google Drive, and third-party platforms without consistent guidance on secure transmission methods. There are no restrictions on data transfer based on classification, no approved secure file transfer mechanisms, and no process for obtaining authorization before transferring sensitive data externally. |
| **Recommendation** | Develop an information transfer policy that defines authorized data transfer methods based on data classification, approval requirements for external data sharing, encryption requirements for data in transit, and acceptable use of collaboration tools. Train employees on secure data sharing practices and implement technical controls where feasible. |

### ISO-F-031: No Electronic Messaging Security Policy
| Field | Value |
|---|---|
| **Clause** | A.13.2.3 |
| **Risk Rating** | Medium |
| **Risk Score** | 13 |
| **Status** | Open |
| **Description** | CloudBridge does not have a specific policy governing the security of electronic messaging, including email, Slack, and other collaboration platforms. While email is protected through Google Workspace security features, there are no documented requirements for message encryption, digital signatures, or acceptable use of messaging platforms for business communications. Sensitive business information is regularly shared through unencrypted messaging channels. |
| **Recommendation** | Develop an electronic messaging security policy covering email, instant messaging, and collaboration platforms. Define encryption requirements for messaging, acceptable use guidelines, data retention rules, and prohibitions on sharing certain data types through messaging platforms. Enable email encryption for external communications containing sensitive data. |

### ISO-F-032: No Security Requirements in System Acquisition
| Field | Value |
|---|---|
| **Clause** | A.14.1.1 |
| **Risk Rating** | Medium |
| **Risk Score** | 14 |
| **Status** | Open |
| **Description** | When CloudBridge acquires new systems, applications, or services, information security requirements are not formally defined or included in the procurement or development process. Security considerations are typically addressed after the system is selected or developed, leading to retrofitted controls. There is no security requirements checklist, no security architecture review process for new systems, and no standard security requirements language for RFPs and contracts. |
| **Recommendation** | Establish a process for defining and documenting information security requirements during the system acquisition and development lifecycle. Create a security requirements checklist aligned with data classification and regulatory obligations. Integrate security review into the procurement approval workflow and include security requirements in vendor contracts and SOWs. |

### ISO-F-033: No Acceptance Testing Criteria
| Field | Value |
|---|---|
| **Clause** | A.14.2.9 |
| **Risk Rating** | Medium |
| **Risk Score** | 13 |
| **Status** | Open |
| **Description** | CloudBridge does not have defined acceptance testing criteria for new information systems, upgrades, or major releases. While engineering teams conduct functional testing and code reviews, there are no formal security acceptance tests, no defined pass/fail criteria for security controls, and no documented sign-off process before systems are promoted to production. Security testing results are not systematically documented or tracked. |
| **Recommendation** | Develop acceptance testing criteria that include security control validation, vulnerability testing results, and compliance requirements. Define a formal acceptance process with documented test results, sign-off from security and business stakeholders, and a go/no-go decision framework for production deployment. |

### ISO-F-034: No Supplier Change Management Process
| Field | Value |
|---|---|
| **Clause** | A.15.2.2 |
| **Risk Rating** | Medium |
| **Risk Score** | 12 |
| **Status** | Open |
| **Description** | CloudBridge does not have a formal process for managing changes to supplier services that may impact information security. When suppliers such as AWS, Datadog, or Splunk change their service offerings, terms, or security controls, there is no structured process to assess the information security impact. Supplier change notifications are not systematically reviewed, and service level agreement changes are not tracked against security requirements. |
| **Recommendation** | Establish a supplier change management process that requires assessment of information security impact for any material change to supplier services. Define notification requirements in supplier agreements, assign responsibility for reviewing supplier change communications, and maintain a log of supplier changes and their assessed impact. |

### ISO-F-035: No Incident Classification Criteria
| Field | Value |
|---|---|
| **Clause** | A.16.1.4 |
| **Risk Rating** | Medium |
| **Risk Score** | 14 |
| **Status** | Open |
| **Description** | CloudBridge's incident response process does not include defined criteria for assessing and classifying information security events. Incidents are handled based on the responder's judgment rather than standardized classification criteria, leading to inconsistent prioritization and response. There is no defined severity matrix, no impact assessment framework, and no documented decision criteria for escalation to management or regulatory reporting. |
| **Recommendation** | Define incident classification criteria based on confidentiality, integrity, and availability impact. Create a severity matrix with clear definitions for each level (e.g., critical, high, medium, low). Establish decision criteria for escalation, management notification, and regulatory reporting requirements. Train the incident response team on the classification framework. |

### ISO-F-036: No BC Plan Testing Schedule
| Field | Value |
|---|---|
| **Clause** | A.17.1.3 |
| **Risk Rating** | Medium |
| **Risk Score** | 13 |
| **Status** | Open |
| **Description** | While CloudBridge has a business continuity plan, there is no scheduled testing program to validate its effectiveness. There are no documented test scenarios, testing frequencies, or success criteria for BC exercises. Key assumptions about recovery capabilities, alternative processing arrangements, and personnel availability remain unvalidated. The organization has no process for learning from tests and updating the BC plan based on test results. |
| **Recommendation** | Establish a BC testing program with at least annual exercises including tabletop simulations and technical recovery tests. Define test scenarios that cover realistic disruption events, document test results and lessons learned, and track remediation actions. Increase testing frequency for critical systems. |

### ISO-F-037: No Independent ISMS Review
| Field | Value |
|---|---|
| **Clause** | A.18.2.1 |
| **Risk Rating** | Medium |
| **Risk Score** | 12 |
| **Status** | Open |
| **Description** | CloudBridge has not conducted an independent review of its information security management system. While SOC 2 audits provide external assessment of controls, no review has been performed specifically against ISO 27001 ISMS requirements. Management review of the ISMS is not scheduled, and there is no internal audit program covering ISMS processes and controls. Objective evidence of ISMS performance monitoring is limited. |
| **Recommendation** | Establish an ISMS internal audit program with qualified internal or external auditors. Schedule an initial ISMS management review meeting within 90 days to review ISMS performance, findings, and improvement opportunities. Develop an audit schedule covering all ISMS processes and Annex A controls over a defined audit cycle. |

---

## Low Findings (11)

### ISO-F-038: Employment Terms Not Formalized for Remote Staff
| Field | Value |
|---|---|
| **Clause** | A.7.1.2 |
| **Risk Rating** | Low |
| **Risk Score** | 9 |
| **Status** | Open |
| **Description** | Information security responsibilities are documented in the employee handbook but are not individually acknowledged by remote employees and contractors. Offer letters and employment contracts for remote staff do not consistently include information security clauses covering confidentiality, data handling, and acceptable use. Documentation of employee acknowledgment of security policies is incomplete for approximately 15% of the workforce. |
| **Recommendation** | Update employment agreements and contractor contracts to include information security responsibilities and confidentiality obligations. Implement a policy acknowledgment workflow in the HR system requiring all employees and contractors to acknowledge security policies at onboarding and annually thereafter. Maintain records of acknowledgments. |

### ISO-F-039: Asset Ownership Not Formally Assigned
| Field | Value |
|---|---|
| **Clause** | A.8.1.2 |
| **Risk Rating** | Low |
| **Risk Score** | 8 |
| **Status** | Open |
| **Description** | CloudBridge's information assets, while partially tracked through AWS resource tags and software asset management tools, do not have formally assigned owners responsible for their classification, access management, and lifecycle management. Asset ownership is implicit based on the team that created or manages the resource, but this is not documented or enforceable. When team members leave, asset ownership becomes unclear. |
| **Recommendation** | Assign ownership for all information assets in the asset register. Define owner responsibilities including classification, access authorization, review, and disposal. Establish a process for transferring asset ownership during role changes or departures. Include asset ownership as a field in the asset management system. |

### ISO-F-040: No Secure Logon Procedures
| Field | Value |
|---|---|
| **Clause** | A.9.4.2 |
| **Risk Rating** | Low |
| **Risk Score** | 7 |
| **Status** | Open |
| **Description** | CloudBridge does not have documented secure logon procedures for its systems and applications. While Okta SSO provides centralized authentication, individual systems may have varying logon requirements. There is no documented standard for session timeouts, failed login attempt limits, account lockout thresholds, or concurrent session controls. System-specific authentication configurations are inconsistently applied. |
| **Recommendation** | Define and document secure logon procedures covering session timeout, failed login attempt limits, account lockout duration, concurrent session management, and logon notification. Apply these standards consistently across all systems. Implement monitoring for failed login attempts and anomalous authentication patterns. |

### ISO-F-041: Equipment Disposal Not Tracked
| Field | Value |
|---|---|
| **Clause** | A.11.2.5 |
| **Risk Rating** | Low |
| **Risk Score** | 6 |
| **Status** | Open |
| **Description** | CloudBridge does not have a documented process for secure equipment disposal or re-use. When laptops, servers, or storage media reach end of life, there are no consistent procedures for data sanitization, secure erasure, or destruction. Equipment disposal records are not maintained, and there is no verification process to confirm that data has been properly removed before equipment is transferred or decommissioned. |
| **Recommendation** | Develop an equipment disposal policy and procedure that specifies sanitization methods based on media type and data classification. Maintain disposal records including asset identification, sanitization method, date, and responsible party. Implement verification procedures to confirm data removal before equipment disposition. |

### ISO-F-042: No Capacity Management Process
| Field | Value |
|---|---|
| **Clause** | A.12.1.3 |
| **Risk Rating** | Low |
| **Risk Score** | 9 |
| **Status** | Open |
| **Description** | CloudBridge relies on AWS auto-scaling and Datadog monitoring for reactive capacity management but has no proactive capacity management process. There are no documented capacity plans, no capacity forecasting based on business growth projections, and no defined capacity thresholds that trigger review. Resource utilization is monitored but not formally analyzed against business requirements or committed SLAs. |
| **Recommendation** | Establish a capacity management process that includes capacity planning, demand forecasting, monitoring thresholds, and periodic capacity reviews. Document current and projected capacity requirements for critical systems. Integrate capacity reviews into the change management and business planning cycles. |

### ISO-F-043: Logging Not Comprehensive
| Field | Value |
|---|---|
| **Clause** | A.12.4.1 |
| **Risk Rating** | Low |
| **Risk Score** | 8 |
| **Status** | Open |
| **Description** | CloudBridge collects logs from AWS CloudTrail, application servers, and selected infrastructure components in Splunk and Datadog. However, not all systems are configured to log security-relevant events consistently. Database audit logging is not fully enabled, network device logs are not collected, and operating system audit logs are not retained for all environments. There is no documented logging standard defining which events must be logged across system types. |
| **Recommendation** | Develop a logging standard that defines the minimum set of events to be logged for each system type (servers, databases, network devices, applications, cloud services). Identify and remediate logging gaps in database systems and network infrastructure. Ensure log sources are configured with appropriate verbosity and timestamps. |

### ISO-F-044: Vulnerability Management Ad Hoc
| Field | Value |
|---|---|
| **Clause** | A.12.6.1 |
| **Risk Rating** | Low |
| **Risk Score** | 7 |
| **Status** | Open |
| **Description** | Vulnerability management at CloudBridge is performed on an ad-hoc basis without a formal program. AWS Inspector provides automated scanning for cloud infrastructure, and Dependabot alerts on GitHub identify dependency vulnerabilities, but there is no formal vulnerability management policy, no defined remediation SLAs, and no structured vulnerability tracking and reporting process. Scan schedules are not defined, and vulnerability exceptions are not formally managed. |
| **Recommendation** | Implement a formal vulnerability management program with defined scanning schedules, vulnerability severity classification, remediation timelines, exception management procedures, and reporting requirements. Centralize vulnerability tracking in a dedicated tool and establish a vulnerability review cadence with engineering and security teams. |

### ISO-F-045: Network Controls Not Documented
| Field | Value |
|---|---|
| **Clause** | A.13.1.1 |
| **Risk Rating** | Low |
| **Risk Score** | 9 |
| **Status** | Open |
| **Description** | CloudBridge implements network security controls through AWS security groups, network ACLs, and WAF rules, but these controls are not documented in a network security architecture or policy. There is no network diagram showing security perimeters, no documented firewall rule set, and no process for reviewing and approving network rule changes. Network security configurations are managed by individual engineers without standardized review. |
| **Recommendation** | Document the network architecture including security perimeters, network segmentation, firewall rules, and access control lists. Create a network security policy that defines network control standards, change approval processes, and periodic review requirements. Maintain up-to-date network diagrams and configuration documentation. |

### ISO-F-046: No Security Testing Methodology
| Field | Value |
|---|---|
| **Clause** | A.14.2.5 |
| **Risk Rating** | Low |
| **Risk Score** | 8 |
| **Status** | Open |
| **Description** | CloudBridge does not have a defined system security testing methodology. While developers conduct unit tests and integration tests, there are no mandatory security testing requirements such as SAST, DAST, or penetration testing as part of the development lifecycle. Security testing, when performed, is project-specific and not standardized. Test results are not consistently documented, tracked, or reviewed by security leadership. |
| **Recommendation** | Define a system security testing methodology that specifies testing types, frequency, scope, and acceptance criteria for each development phase. Integrate automated security testing tools into the CI/CD pipeline. Establish a penetration testing program with at least annual assessments by qualified third parties. |

### ISO-F-047: Supply Chain Risk Not Assessed
| Field | Value |
|---|---|
| **Clause** | A.15.1.3 |
| **Risk Rating** | Low |
| **Risk Score** | 7 |
| **Status** | Open |
| **Description** | CloudBridge has not assessed information security risks associated with its supply chain. The organization relies on third-party services for critical functions including cloud infrastructure (AWS), identity management (Okta), monitoring (Datadog, Splunk), and code hosting (GitHub), but has not performed a supply chain risk assessment. Third-party dependencies have not been mapped, and supplier concentration risk has not been evaluated. |
| **Recommendation** | Conduct a supply chain risk assessment to identify and evaluate information security risks from third-party dependencies. Document the supply chain map including sub-processors, assess supplier concentration risk, and identify single points of failure. Include supply chain risk in the organizational risk assessment process. |

### ISO-F-048: Incident Response Procedures Incomplete
| Field | Value |
|---|---|
| **Clause** | A.16.1.5 |
| **Risk Rating** | Low |
| **Risk Score** | 5 |
| **Status** | Open |
| **Description** | CloudBridge's incident response procedures are documented but lack detailed response playbooks for specific incident types. The existing procedures cover general detection, analysis, containment, and recovery steps but do not include specific guidance for common scenarios such as ransomware, data breach, account compromise, or denial of service. The incident response team has not conducted a tabletop exercise to validate the procedures. |
| **Recommendation** | Develop incident-specific response playbooks for common scenarios (ransomware, data breach, account compromise, DDoS, insider threat). Conduct tabletop exercises to validate procedures and identify improvement areas. Assign specific roles and responsibilities for each playbook and document communication templates for stakeholder notification. |

---

## Findings Distribution Summary

### By Clause

| Clause | Critical | High | Medium | Low | Total |
|---|---|---|---|---|---|
| A.5 Information Security Policies | 1 | 1 | 0 | 0 | 2 |
| A.6 Organization | 1 | 1 | 1 | 0 | 3 |
| A.7 HR Security | 0 | 1 | 1 | 1 | 3 |
| A.8 Asset Management | 1 | 1 | 1 | 1 | 4 |
| A.9 Access Control | 1 | 2 | 2 | 1 | 6 |
| A.10 Cryptography | 0 | 1 | 1 | 0 | 2 |
| A.11 Physical Security | 0 | 0 | 1 | 1 | 2 |
| A.12 Operations Security | 0 | 1 | 3 | 3 | 7 |
| A.13 Communications Security | 0 | 1 | 2 | 0 | 3 |
| A.14 System Acquisition | 0 | 1 | 2 | 1 | 4 |
| A.15 Supplier Relationships | 0 | 1 | 1 | 1 | 3 |
| A.16 Incident Management | 0 | 1 | 1 | 1 | 3 |
| A.17 Business Continuity | 1 | 1 | 1 | 0 | 3 |
| A.18 Compliance | 0 | 1 | 1 | 1 | 3 |
| **Total** | **5** | **14** | **18** | **11** | **48** |

### By Risk Rating

| Rating | Count | Percentage |
|---|---|---|
| Critical | 5 | 10% |
| High | 14 | 29% |
| Medium | 18 | 38% |
| Low | 11 | 23% |
| **Total** | **48** | **100%** |
