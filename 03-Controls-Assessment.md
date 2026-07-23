# ISO 27001 Gap Assessment — Controls Assessment

**Company:** CloudBridge Technologies Inc.
**Assessment Period:** May 12 – June 20, 2026
**Version:** 1.0
**Date:** June 20, 2026

## Assessment Summary

| Metric | Value |
|---|---|
| Total Annex A Controls Assessed | 93 |
| Fully Implemented (FI) | 35 (38%) |
| Partially Implemented (PI) | 32 (34%) |
| Not Implemented (NI) | 21 (23%) |
| Not Applicable (NA) | 5 (5%) |
| ISMS Maturity Score | 1.9 / 4.0 |
| Target Maturity Score | 3.5 / 4.0 |

## Rating Scale

| Rating | Description |
|---|---|
| **FI** — Fully Implemented | Control is fully operational and effective. Evidence confirms consistent application. |
| **PI** — Partially Implemented | Control exists but has gaps, inconsistencies, or documentation deficiencies. |
| **NI** — Not Implemented | Control is absent, not operational, or lacks any evidence of implementation. |
| **NA** — Not Applicable | Control does not apply to the organization's context, systems, or operating environment. |

## Maturity Scale

| Level | Description |
|---|---|
| **0** — Nonexistent | No evidence of capability. Process is absent or completely ad hoc. |
| **1** — Initial | Process is ad hoc, informal, and dependent on individual effort. |
| **2** — Repeatable | Process is planned, documented, monitored, and consistently applied. |
| **3** — Defined | Process is standardized, measured, and continually improved with management oversight. |

---

## A.5 — Information Security Policies

**Objective:** Provide management direction and support for information security in accordance with business requirements and relevant laws and regulations.

**Controls Assessed: 2 | FI: 0 | PI: 1 | NI: 1 | NA: 0**

### A.5.1.1 Information Security Policy
| Field | Assessment |
|---|---|
| **Rating** | PI |
| **Maturity** | 1 / 3 |
| **Evidence Reviewed** | Information Security Policy v2.3 (dated 2024); policy acknowledgment records in BambooHR (87% completion) |
| **Gap Description** | The existing information security policy documents basic security principles but is not structured to meet ISO 27001 requirements. The policy lacks ISMS scope definition, documented information security objectives, management commitment to continual improvement, and alignment with the organization's risk appetite. The policy does not reference ISO 27001 or establish the ISMS framework foundation. |

### A.5.1.2 Review of Information Security Policy
| Field | Assessment |
|---|---|
| **Rating** | NI |
| **Maturity** | 0 / 3 |
| **Evidence Reviewed** | No policy review records, meeting minutes, or revision history available |
| **Gap Description** | The organization has not established a formal policy review cycle. The information security policy has not been reviewed since its initial publication in 2024. There is no scheduled process for evaluating policy relevance, adequacy, or effectiveness in response to organizational changes, regulatory updates, or lessons learned from incidents. |

---

## A.6 — Organization of Information Security

**Objective:** Establish a management framework to initiate and control the implementation of information security within the organization.

**Controls Assessed: 7 | FI: 3 | PI: 2 | NI: 2 | NA: 0**

### A.6.1.1 Information Security Roles and Responsibilities
| Field | Assessment |
|---|---|
| **Rating** | FI |
| **Maturity** | 2 / 3 |
| **Evidence Reviewed** | Job descriptions for CISO, Compliance Manager, Security Engineer; organizational chart; board-level security reporting charter |
| **Gap Description** | Information security roles are defined at the individual level with the CISO reporting to the CTO. However, ISMS-specific responsibilities are not formally documented for each role. There is no RACI matrix for ISMS processes, and the ISMS management representative role has not been formally assigned. Security role descriptions lack reference to ISO 27001-specific duties. |

### A.6.1.2 Segregation of Duties
| Field | Assessment |
|---|---|
| **Rating** | FI |
| **Maturity** | 2 / 3 |
| **Evidence Reviewed** | AWS IAM policies enforcing separation of duties; GitHub branch protection requiring PR approvals; deployment approval workflows |
| **Gap Description** | Technical segregation of duties is implemented for production environments through AWS IAM and GitHub branch protection rules. However, no formal segregation of duties matrix has been documented for business processes. Some developer roles retain permissions that combine development, testing, and deployment capabilities without independent review. |

### A.6.1.3 Contact With Authorities
| Field | Assessment |
|---|---|
| **Rating** | PI |
| **Maturity** | 1 / 3 |
| **Evidence Reviewed** | Incident response plan section 7 references law enforcement contact; CISO maintains informal regulator relationships |
| **Gap Description** | The incident response plan includes basic guidance for contacting law enforcement in case of criminal incidents, but there is no documented procedure for contacting data protection authorities, sector regulators, or other supervisory bodies. Contact lists for relevant authorities are not formally maintained or tested for accuracy. |

### A.6.1.4 Contact With Special Interest Groups
| Field | Assessment |
|---|---|
| **Rating** | NI |
| **Maturity** | 0 / 3 |
| **Evidence Reviewed** | No current memberships or participation records identified |
| **Gap Description** | CloudBridge does not participate in information security interest groups, threat intelligence sharing communities, or industry security forums. The organization has no memberships in ISACAs, FIRST, Cloud Security Alliance, or similar organizations. This limits visibility into emerging threats and industry best practices. |

### A.6.1.5 Information Security in Project Management
| Field | Assessment |
|---|---|
| **Rating** | PI |
| **Maturity** | 1 / 3 |
| **Evidence Reviewed** | Jira project workflows; engineering team standup notes indicating ad hoc security involvement |
| **Gap Description** | Information security is not consistently integrated into the project management lifecycle. Security team involvement occurs reactively rather than through defined project gates. There are no security requirements checklists, threat modeling requirements, or security acceptance criteria in project templates or phase reviews. |

### A.6.2.1 Mobile Device Policy
| Field | Assessment |
|---|---|
| **Rating** | FI |
| **Maturity** | 2 / 3 |
| **Evidence Reviewed** | Mobile device management configuration (Jamf/MDM); mobile device policy document; device enrollment records |
| **Gap Description** | Mobile device management is operational with passcode enforcement, device encryption, and remote wipe capabilities through MDM. The policy addresses company-managed devices but does not fully cover BYOD scenarios. Personal device security posture is not verified before access to corporate resources is granted for unmanaged devices. |

### A.6.2.2 Teleworking
| Field | Assessment |
|---|---|
| **Rating** | NI |
| **Maturity** | 0 / 3 |
| **Evidence Reviewed** | No teleworking security policy or remote work guidelines exist |
| **Gap Description** | CloudBridge has not developed a teleworking or remote access security policy. Employees work remotely on a regular basis, but there are no documented security requirements for home office setups, network connections, device handling, or family member access to work equipment. VPN usage is not mandated for all remote access scenarios. |

---

## A.7 — Human Resource Security

**Objective:** Ensure that employees, contractors, and third-party users understand their responsibilities and are suitable for their roles, and to reduce the risk of theft, fraud, or misuse of facilities.

**Controls Assessed: 6 | FI: 3 | PI: 2 | NI: 1 | NA: 0**

### A.7.1.1 Screening
| Field | Assessment |
|---|---|
| **Rating** | FI |
| **Maturity** | 2 / 3 |
| **Evidence Reviewed** | Background check records in BambooHR (US employees); contractor screening records |
| **Gap Description** | Background screening is performed for all US-based full-time employees. However, screening is not consistently applied to international contractors, temporary staff, or interns. There is no risk-based screening policy that defines the type and depth of checks based on role sensitivity and data access level. Screening results are not consistently documented. |

### A.7.1.2 Terms and Conditions of Employment
| Field | Assessment |
|---|---|
| **Rating** | PI |
| **Maturity** | 1 / 3 |
| **Evidence Reviewed** | Employee handbook v4.1; standard offer letter template; contractor agreements |
| **Gap Description** | Information security responsibilities are included in the employee handbook but are not consistently incorporated into individual employment contracts or contractor agreements. Remote employees and contractors are not required to sign specific information security agreements. Policy acknowledgment rates are incomplete for approximately 13% of the workforce. |

### A.7.2.1 Management Responsibilities
| Field | Assessment |
|---|---|
| **Rating** | FI |
| **Maturity** | 2 / 3 |
| **Evidence Reviewed** | Manager onboarding checklist; performance review templates include security compliance criteria |
| **Gap Description** | Management responsibilities for information security are generally understood, but managers are not formally trained on their security obligations. Performance reviews include security compliance but inconsistently. Manager accountability for enforcing security policies among direct reports is not formally documented or measured. |

### A.7.2.2 Information Security Awareness, Education, and Training
| Field | Assessment |
|---|---|
| **Rating** | PI |
| **Maturity** | 2 / 3 |
| **Evidence Reviewed** | Security awareness training records (KnowBe4); annual training completion reports (92% completion) |
| **Gap Description** | Annual security awareness training is delivered and tracked, but training content does not specifically address ISMS requirements, ISO 27001 obligations, or role-specific security responsibilities. No role-based security training is provided for developers, system administrators, or managers beyond the general awareness program. Training effectiveness is not measured. |

### A.7.2.3 Disciplinary Process
| Field | Assessment |
|---|---|
| **Rating** | NI |
| **Maturity** | 0 / 3 |
| **Evidence Reviewed** | Employee handbook disciplinary section (general); no security-specific disciplinary procedures |
| **Gap Description** | The employee handbook describes general disciplinary procedures but does not address information security violations specifically. There is no documented disciplinary process for security policy breaches, data handling violations, or negligent behavior resulting in security incidents. Employees are not formally informed of consequences for security violations. |

### A.7.3.1 Termination or Change of Employment
| Field | Assessment |
|---|---|
| **Rating** | FI |
| **Maturity** | 2 / 3 |
| **Evidence Reviewed** | Offboarding checklist in BambooHR; Okta deactivation procedures; exit interview records |
| **Gap Description** | Employee offboarding procedures exist and include account deactivation, badge return, and exit interviews. However, termination of access is not fully automated and relies on manual notifications from HR to IT, which can result in delays. Completion of the offboarding checklist is documented but not consistently verified for completeness across all systems. |

---

## A.8 — Asset Management

**Objective:** Identify organizational assets and define appropriate protection responsibilities.

**Controls Assessed: 10 | FI: 4 | PI: 3 | NI: 2 | NA: 1**

### A.8.1.1 Inventory of Assets
| Field | Assessment |
|---|---|
| **Rating** | PI |
| **Maturity** | 1 / 3 |
| **Evidence Reviewed** | AWS resource tagging; AWS Config resource inventory; software asset list maintained by engineering |
| **Gap Description** | CloudBridge has partial asset visibility through AWS resource tags and cloud management tools but lacks a centralized, comprehensive asset register. Information assets such as datasets, intellectual property, business documents, and customer data are not cataloged. The existing asset tracking does not include data classification, ownership, location, or retention requirements. |

### A.8.1.2 Ownership of Assets
| Field | Assessment |
|---|---|
| **Rating** | FI |
| **Maturity** | 2 / 3 |
| **Evidence Reviewed** | AWS resource ownership through tags; team-based ownership model in engineering |
| **Gap Description** | Asset ownership is implicit based on team responsibility but is not formally documented in an asset register. There is no process to formally assign asset ownership at creation, and ownership is not tracked in a centralized system. When team members change roles or leave, asset ownership becomes unclear and is not systematically transferred. |

### A.8.1.3 Acceptable Use of Assets
| Field | Assessment |
|---|---|
| **Rating** | FI |
| **Maturity** | 2 / 3 |
| **Evidence Reviewed** | Acceptable use policy; employee acknowledgment records; IT acceptable use guidelines |
| **Gap Description** | An acceptable use policy is in place covering email, internet, and company equipment. Employees acknowledge the policy during onboarding. However, the policy does not specifically address acceptable use of cloud resources, AI tools, or personal devices for work purposes. Usage monitoring is not consistently applied across all asset types. |

### A.8.1.4 Return of Assets
| Field | Assessment |
|---|---|
| **Rating** | NA |
| **Maturity** | 0 / 3 |
| **Evidence Reviewed** | CloudBridge operates a BYOD policy and does not issue company-owned assets. Employee offboarding access revocation is handled through automated Okta workflows. |
| **Gap Description** | CloudBridge operates a BYOD policy and does not issue company-owned laptops, phones, or physical devices. All information assets are digital and cloud-hosted. Employee offboarding procedures in Okta automatically revoke system access, rendering physical asset return procedures unnecessary. This control is assessed as not applicable. |

### A.8.2.1 Classification of Information
| Field | Assessment |
|---|---|
| **Rating** | NI |
| **Maturity** | 0 / 3 |
| **Evidence Reviewed** | No information classification policy or scheme exists |
| **Gap Description** | CloudBridge has not implemented an information classification scheme. Data is stored across systems (AWS S3, PostgreSQL, Google Drive, Slack) without consistent classification labels. There are no defined classification levels, handling requirements, or labeling standards. This prevents proportional application of security controls based on data sensitivity. |

### A.8.2.2 Labeling of Information
| Field | Assessment |
|---|---|
| **Rating** | NI |
| **Maturity** | 0 / 3 |
| **Evidence Reviewed** | No information labeling mechanisms exist |
| **Gap Description** | Information assets are not labeled according to classification. Since no classification scheme exists, labeling procedures and mechanisms have not been implemented. Labeling requirements will be addressed following implementation of the information classification scheme and will include automated labeling where supported by the technology stack. |

### A.8.2.3 Handling of Assets
| Field | Assessment |
|---|---|
| **Rating** | PI |
| **Maturity** | 1 / 3 |
| **Evidence Reviewed** | Ad hoc data handling practices; no formal handling procedures documented |
| **Gap Description** | No documented procedures exist for handling information assets based on classification. Employees handle sensitive data in spreadsheets, collaboration tools, and local storage without consistent guidance on secure handling, transmission, storage, or disposal. This increases the risk of inadvertent data exposure or unauthorized disclosure. |

### A.8.3.1 Management of Removable Media
| Field | Assessment |
|---|---|
| **Rating** | FI |
| **Maturity** | 2 / 3 |
| **Evidence Reviewed** | MDM policy restricting USB mass storage; endpoint DLP configuration |
| **Gap Description** | Removable media controls are implemented through MDM policies that restrict USB storage device usage. Company-issued laptops have DLP controls that prevent unauthorized data transfer to removable media. However, there is no policy document specifically addressing removable media management procedures or approved use cases for authorized data transfers. |

### A.8.3.2 Disposal of Media
| Field | Assessment |
|---|---|
| **Rating** | PI |
| **Maturity** | 1 / 3 |
| **Evidence Reviewed** | Equipment disposal records from IT; vendor recycling partner documentation |
| **Gap Description** | Media disposal is performed through an IT asset disposal vendor, but there is no documented disposal procedure or policy. Disposal records are maintained informally and do not consistently include verification of data sanitization. There is no defined process for determining sanitization methods based on media type or data classification. |

### A.8.3.3 Physical Media Transfer
| Field | Assessment |
|---|---|
| **Rating** | FI |
| **Maturity** | 2 / 3 |
| **Evidence Reviewed** | No physical media transfer activity observed; organization operates primarily through digital channels |
| **Gap Description** | CloudBridge does not routinely transfer physical media containing information assets. All data transfers occur through encrypted digital channels with appropriate controls. The existing digital transfer controls are considered sufficient for current operations. A formal policy for physical media transfer will be documented for completeness. |

---

## A.9 — Access Control

**Objective:** Limit access to information and information processing facilities to authorized users, processes, and devices, and prevent unauthorized access.

**Controls Assessed: 14 | FI: 7 | PI: 5 | NI: 2 | NA: 0**

### A.9.1.1 Access Control Policy
| Field | Assessment |
|---|---|
| **Rating** | PI |
| **Maturity** | 1 / 3 |
| **Evidence Reviewed** | No standalone access control policy; access management practices documented in IT procedures |
| **Gap Description** | CloudBridge has not documented a formal access control policy. Access management practices are distributed across IT procedures, system configurations, and team conventions. There is no single policy document defining access control principles, user registration and de-registration rules, privileged access requirements, and network access restrictions. |

### A.9.1.2 Access to Networks and Network Services
| Field | Assessment |
|---|---|
| **Rating** | FI |
| **Maturity** | 2 / 3 |
| **Evidence Reviewed** | Okta SSO configuration; AWS IAM roles; VPN access logs; network access control lists |
| **Gap Description** | Network and service access is controlled through Okta SSO with MFA, AWS IAM, and VPN authentication. Users are provisioned access based on team membership and role. However, access to network services is not consistently documented, and there is no formal process for reviewing network service access rights. Guest network access lacks security controls. |

### A.9.2.1 User Registration and De-Registration
| Field | Assessment |
|---|---|
| **Rating** | FI |
| **Maturity** | 2 / 3 |
| **Evidence Reviewed** | Okta user lifecycle management; BambooHR-IT integration for onboarding; user provisioning workflows |
| **Gap Description** | User registration is managed through BambooHR with automated provisioning to Okta and connected applications. De-registration is initiated through the offboarding process but is not fully automated for all downstream systems. De-registration completion is not consistently verified across all applications and infrastructure services. |

### A.9.2.2 User Access Provisioning
| Field | Assessment |
|---|---|
| **Rating** | FI |
| **Maturity** | 2 / 3 |
| **Evidence Reviewed** | Okta group-based access assignments; AWS SSO permission sets; GitHub team access controls |
| **Gap Description** | User access provisioning uses group-based assignments in Okta with automated propagation to integrated applications. AWS access is provisioned through AWS SSO with permission sets aligned to job functions. However, provisioning to non-integrated systems (some PostgreSQL databases, legacy tools) is performed manually without audit trail. |

### A.9.2.3 Management of Privileged Access Rights
| Field | Assessment |
|---|---|
| **Rating** | PI |
| **Maturity** | 1 / 3 |
| **Evidence Reviewed** | AWS IAM privileged roles; GitHub admin team membership; Okta admin roles |
| **Gap Description** | Privileged access is granted through IAM roles and group memberships but is not managed through a formal privileged access management process. There is no just-in-time privileged access mechanism for critical systems. A recent audit identified 23 IAM users with administrative privileges exceeding their functional requirements. No formal privileged access review process exists. |

### A.9.2.4 Management of Secret Authentication Information
| Field | Assessment |
|---|---|
| **Rating** | PI |
| **Maturity** | 1 / 3 |
| **Evidence Reviewed** | AWS Secrets Manager usage; 1Password team vault; Okta password policies |
| **Gap Description** | Secrets management is partially implemented using AWS Secrets Manager for infrastructure secrets and 1Password for shared credentials. However, there is no formal policy governing secret creation, rotation, storage, and revocation. Some service account credentials are embedded in application configuration files. Secret rotation is not consistently enforced across all systems. |

### A.9.2.5 Review of User Access Rights
| Field | Assessment |
|---|---|
| **Rating** | NI |
| **Maturity** | 0 / 3 |
| **Evidence Reviewed** | No access review records or attestation reports exist |
| **Gap Description** | CloudBridge does not conduct recurring reviews of user access rights. There is no scheduled process for managers to review and attest to their team members' access entitlements. The last ad-hoc review identified 47 stale accounts and 12 instances of excessive privileged access. Access rights are not reviewed when employees change roles internally. |

### A.9.2.6 Removal or Adjustment of Access Rights
| Field | Assessment |
|---|---|
| **Rating** | PI |
| **Maturity** | 1 / 3 |
| **Evidence Reviewed** | Offboarding checklist; Okta deactivation records; ad-hoc access removal requests |
| **Gap Description** | Access removal is performed as part of the offboarding process, but there are significant delays. Access revocation from non-Okta-integrated systems (database servers, legacy applications) relies on manual notifications. Average access removal time is estimated at 5-7 business days. There is no process for adjusting access rights during internal role changes. |

### A.9.3.1 Use of Secret Authentication Information
| Field | Assessment |
|---|---|
| **Rating** | PI |
| **Maturity** | 1 / 3 |
| **Evidence Reviewed** | Okta MFA enforcement; password policy configuration; password manager usage |
| **Gap Description** | Multi-factor authentication is enforced through Okta for all user accounts. However, password policy requirements are below current best practice standards. Service account credentials are shared among team members in some cases, and there is no policy prohibiting password sharing or requiring individual accountability for shared credentials. |

### A.9.4.1 Information Access Restriction
| Field | Assessment |
|---|---|
| **Rating** | FI |
| **Maturity** | 2 / 3 |
| **Evidence Reviewed** | Application-level RBAC in Django; AWS S3 bucket policies; PostgreSQL row-level security |
| **Gap Description** | Application and data access is restricted through role-based access controls in the Django application, AWS IAM policies, and database-level permissions. Access restrictions are aligned with job functions and data classification where implemented. However, access restriction rules are not documented in a centralized policy, and there is no process for periodic validation of restriction effectiveness. |

### A.9.4.2 Secure Log-On Procedures
| Field | Assessment |
|---|---|
| **Rating** | NI |
| **Maturity** | 0 / 3 |
| **Evidence Reviewed** | System-specific logon configurations; no documented logon procedure standard |
| **Gap Description** | There are no documented secure log-on procedures for CloudBridge's systems and applications. Session timeout, failed login attempt limits, account lockout thresholds, and concurrent session controls are configured inconsistently across systems. No standard exists for logon banners, last successful login notifications, or inactive session termination. |

### A.9.4.3 Password Management System
| Field | Assessment |
|---|---|
| **Rating** | FI |
| **Maturity** | 3 / 3 |
| **Evidence Reviewed** | Okta password policy enforcement; 1Password enterprise vault; passwordless authentication pilots |
| **Gap Description** | Password management is handled through Okta with enterprise-grade password policies enforced centrally. The organization has deployed a password manager for secure credential storage and is piloting passwordless authentication for select applications. Service account password management through Secrets Manager is operational but not fully adopted across all teams. |

### A.9.4.4 Use of Privileged Utility Programs
| Field | Assessment |
|---|---|
| **Rating** | FI |
| **Maturity** | 2 / 3 |
| **Evidence Reviewed** | AWS IAM policies restricting privileged utilities; GitHub Actions workflow permissions; audit logs |
| **Gap Description** | Access to privileged utility programs is restricted through IAM policies, and usage is logged through CloudTrail and audit logs. However, there is no documented policy specifically governing the use of privileged utilities or database administration tools. Usage of these tools is not regularly reviewed for appropriateness or anomalous patterns. |

### A.9.4.5 Access Control to Program Source Code
| Field | Assessment |
|---|---|
| **Rating** | FI |
| **Maturity** | 2 / 3 |
| **Evidence Reviewed** | GitHub repository permissions; branch protection rules; code review requirements |
| **Gap Description** | Source code access is restricted through GitHub repository permissions with branch protection rules requiring pull request approvals. Access control to source code is adequately managed through existing GitHub controls. However, there is no documented policy specifically governing access to program source code, and periodic access reviews of repository permissions are not conducted. |

---

## A.10 — Cryptography

**Objective:** Ensure proper and effective use of cryptography to protect the confidentiality, authenticity, and integrity of information.

**Controls Assessed: 2 | FI: 0 | PI: 1 | NI: 1 | NA: 0**

### A.10.1.1 Policy on Use of Cryptographic Controls
| Field | Assessment |
|---|---|
| **Rating** | PI |
| **Maturity** | 1 / 3 |
| **Evidence Reviewed** | Engineering encryption guidelines (internal wiki); AWS KMS configuration; TLS configuration documentation |
| **Gap Description** | Cryptographic controls are implemented throughout the technology stack (TLS 1.3 for data in transit, AES-256 for data at rest) but there is no formal cryptographic policy. Encryption standards, approved algorithms, key strengths, and use cases are not documented in a single policy. Cryptographic decisions are made independently by engineering teams without centralized governance. |

### A.10.1.2 Key Management
| Field | Assessment |
|---|---|
| **Rating** | NI |
| **Maturity** | 0 / 3 |
| **Evidence Reviewed** | AWS KMS key configuration; no documented key management procedures |
| **Gap Description** | AWS KMS is used for encryption key management, but there is no documented key management policy or procedure. Key rotation schedules are not defined, access to KMS keys is not regularly audited, and there is no documented process for key generation, distribution, storage, recovery, and destruction. The organization lacks a complete inventory of encryption keys and their usage. |

---

## A.11 — Physical and Environmental Security

**Objective:** Prevent unauthorized physical access, damage, and interference to the organization's information and information processing facilities.

**Controls Assessed: 8 | FI: 5 | PI: 1 | NI: 1 | NA: 1**

### A.11.1.1 Physical Security Perimeter
| Field | Assessment |
|---|---|
| **Rating** | FI |
| **Maturity** | 2 / 3 |
| **Evidence Reviewed** | Office building access control system; badge reader installation; security camera coverage |
| **Gap Description** | The physical security perimeter is established through badge-controlled access points at the Atlanta office. Security cameras monitor entry points and common areas. However, there is no documented physical security perimeter definition, and security controls are not formally described in a physical security policy. Server rooms are managed by AWS data centers under shared responsibility. |

### A.11.1.2 Physical Entry Controls
| Field | Assessment |
|---|---|
| **Rating** | FI |
| **Maturity** | 2 / 3 |
| **Evidence Reviewed** | Badge access system logs; visitor check-in procedure; reception desk procedures |
| **Gap Description** | Physical entry is controlled through electronic badge access with individual credentials. Visitors are required to sign in and be escorted. However, visitor management is paper-based, and there is no automated visitor badge system. Access badge issuance and revocation are managed through the building management system but are not integrated with HR systems. |

### A.11.1.3 Securing Offices, Rooms and Facilities
| Field | Assessment |
|---|---|
| **Rating** | FI |
| **Maturity** | 2 / 3 |
| **Evidence Reviewed** | Office building access controls; secure area design; key card restricted zones |
| **Gap Description** | The Atlanta office has designated secure areas with restricted badge access. Server rooms and sensitive areas are locked and access-restricted. However, there is no formal policy defining secure area procedures or classification of office zones based on security requirements. |

### A.11.1.4 Protecting Against External and Environmental Threats
| Field | Assessment |
|---|---|
| **Rating** | PI |
| **Maturity** | 1 / 3 |
| **Evidence Reviewed** | AWS data center compliance certifications; office building fire suppression and UPS systems |
| **Gap Description** | CloudBridge relies on AWS data centers for production infrastructure, which have their own environmental threat protections. The Atlanta office has fire suppression and uninterruptible power supply. However, there is no documented assessment of environmental threats to the office or cloud infrastructure. Business continuity plans do not address physical office disruptions comprehensively. |

### A.11.1.5 Working in Secure Areas
| Field | Assessment |
|---|---|
| **Rating** | FI |
| **Maturity** | 2 / 3 |
| **Evidence Reviewed** | Office layout; secure area access logs; visitor escort procedures |
| **Gap Description** | Secure areas are established and access is controlled through badge readers. Visitors are escorted in secure areas. However, there is no documented procedure for working in secure areas, and staff are not formally trained on secure area protocols. |

### A.11.1.6 Delivery and Loading Areas
| Field | Assessment |
|---|---|
| **Rating** | NA |
| **Maturity** | 0 / 3 |
| **Evidence Reviewed** | No dedicated delivery or loading area; office is in a multi-tenant commercial building |
| **Gap Description** | CloudBridge operates from a shared commercial office space without dedicated delivery or loading areas. Package delivery is managed through the building's reception. This control is assessed as not applicable given the office environment and the absence of physical goods handling that could introduce security risks. |

### A.11.2.5 Equipment Disposal or Re-Use
| Field | Assessment |
|---|---|
| **Rating** | NI |
| **Maturity** | 0 / 3 |
| **Evidence Reviewed** | No documented equipment disposal procedure; informal recycling practices |
| **Gap Description** | There is no documented process for secure equipment disposal or re-use. When laptops and other equipment reach end of life, there are no consistent procedures for data sanitization, secure erasure, or destruction. Disposal records are not maintained, and there is no verification process to confirm data removal before equipment is transferred or decommissioned. |

### A.11.2.9 Removal of Assets
| Field | Assessment |
|---|---|
| **Rating** | FI |
| **Maturity** | 2 / 3 |
| **Evidence Reviewed** | Asset tracking spreadsheet; manager approval for off-site equipment; laptop checkout records |
| **Gap Description** | Company assets are tracked, and removal of equipment from the office requires manager approval. Laptops are issued to employees and tracked through the asset system. However, there is no formal policy governing asset removal, and periodic audits of off-site assets are not conducted. Personal devices accessing corporate data are not tracked in the asset system. |

---

## A.12 — Operations Security

**Objective:** Ensure correct and secure operation of information processing facilities.

**Controls Assessed: 15 | FI: 6 | PI: 5 | NI: 4 | NA: 0**

### A.12.1.1 Documented Operating Procedures
| Field | Assessment |
|---|---|
| **Rating** | PI |
| **Maturity** | 1 / 3 |
| **Evidence Reviewed** | Engineering runbooks; internal wiki procedures; Datadog monitoring documentation |
| **Gap Description** | Operating procedures exist in various forms (wiki pages, runbooks, team documentation) but are not standardized or centrally managed. There is no document control process for operational procedures, and procedures are not consistently reviewed or updated. New team members rely on knowledge transfer from senior engineers to understand operational processes. |

### A.12.1.2 Change Management
| Field | Assessment |
|---|---|
| **Rating** | PI |
| **Maturity** | 1 / 3 |
| **Evidence Reviewed** | GitHub pull request workflow; deployment pipeline configuration; change log records |
| **Gap Description** | Change management is practiced informally through GitHub pull requests and CI/CD pipelines but is not formalized as a documented process. There is no change management policy, no change categorization (standard, normal, emergency), and no formal change advisory board. Emergency changes bypass review entirely, and post-implementation reviews are not consistently conducted. |

### A.12.1.3 Capacity Management
| Field | Assessment |
|---|---|
| **Rating** | PI |
| **Maturity** | 1 / 3 |
| **Evidence Reviewed** | AWS auto-scaling configuration; Datadog resource utilization dashboards; infrastructure monitoring alerts |
| **Gap Description** | Capacity management is reactive, relying on AWS auto-scaling and Datadog monitoring alerts. There is no proactive capacity planning process, no capacity forecasting aligned with business growth projections, and no documented capacity baselines or thresholds. Resource utilization trends are not formally analyzed against business requirements or SLAs. |

### A.12.1.4 Separation of Development, Testing, and Operational Environments
| Field | Assessment |
|---|---|
| **Rating** | FI |
| **Maturity** | 2 / 3 |
| **Evidence Reviewed** | AWS account structure (dev, staging, prod); ECS/EKS namespace isolation; environment-specific IAM roles |
| **Gap Description** | Development, staging, and production environments are separated using separate AWS accounts and ECS/EKS clusters. IAM roles and permissions are environment-specific. However, separation between developer workstations and development environments is not enforced, and some developers have direct access to staging environments without going through the CI/CD pipeline. |

### A.12.2.1 Controls Against Malware
| Field | Assessment |
|---|---|
| **Rating** | FI |
| **Maturity** | 3 / 3 |
| **Evidence Reviewed** | Endpoint protection configuration (CrowdStrike); AWS GuardDuty for cloud threat detection; email malware scanning |
| **Gap Description** | Malware protection is implemented through CrowdStrike Falcon on all endpoints, AWS GuardDuty for cloud infrastructure, and email security scanning. Detection rules are kept current, and alerts are monitored by the security team. Anti-malware policies are enforced through MDM, and automated response actions are configured for common malware detections. |

### A.12.2.2 Redundancy of Information Processing Facilities
| Field | Assessment |
|---|---|
| **Rating** | FI |
| **Maturity** | 2 / 3 |
| **Evidence Reviewed** | AWS multi-AZ deployment; RDS Multi-AZ configuration; ECS service auto-healing; cross-region backup replication |
| **Gap Description** | Redundancy is built into the AWS infrastructure through multi-AZ deployments for compute and database services. RDS is configured with Multi-AZ failover, and ECS services are distributed across availability zones. Cross-region backup replication provides additional resilience. However, there is no documented redundancy policy or formal recovery validation testing. |

### A.12.3.1 Information Backup
| Field | Assessment |
|---|---|
| **Rating** | FI |
| **Maturity** | 2 / 3 |
| **Evidence Reviewed** | AWS automated backup configurations; PostgreSQL RDS backup settings; S3 versioning and cross-region replication |
| **Gap Description** | Automated backups are configured for production databases, application data, and critical infrastructure. PostgreSQL RDS automated backups with point-in-time recovery are enabled. S3 versioning protects against accidental deletion. However, backup restoration is not regularly tested, and there is no formal backup policy defining retention periods, restoration SLAs, or backup scope requirements. |

### A.12.4.1 Event Logging
| Field | Assessment |
|---|---|
| **Rating** | PI |
| **Maturity** | 1 / 3 |
| **Evidence Reviewed** | Splunk event collection; AWS CloudTrail logs; Datadog application logs; audit log configurations |
| **Gap Description** | Event logging is implemented across multiple platforms (Splunk, Datadog, CloudTrail), but there is no centralized logging standard defining which events must be logged for each system type. Database audit logging is not fully enabled for all PostgreSQL instances, and network device logs are not collected. Log generation is not verified for completeness or consistency. |

### A.12.4.2 Protection of Log Information
| Field | Assessment |
|---|---|
| **Rating** | PI |
| **Maturity** | 1 / 3 |
| **Evidence Reviewed** | Splunk role-based access controls; log retention configuration; S3 bucket policies for log storage |
| **Gap Description** | Log information is protected through access controls on Splunk and IAM policies on S3 log storage. However, log integrity protections are not consistently applied across all log sources. Log retention periods are not uniformly defined based on regulatory requirements. There is no documented log protection policy addressing confidentiality, integrity, and availability of log data. |

### A.12.4.3 Administrator and Operator Logs
| Field | Assessment |
|---|---|
| **Rating** | NI |
| **Maturity** | 0 / 3 |
| **Evidence Reviewed** | CloudTrail management event logging; no dedicated administrator activity logging |
| **Gap Description** | While CloudTrail captures AWS management events, there is no dedicated logging or monitoring of privileged user activities beyond standard event collection. Administrator actions in databases, application servers, and critical systems are not consistently logged. There is no defined process for reviewing administrator activity logs for suspicious behavior. |

### A.12.4.4 Clock Synchronization
| Field | Assessment |
|---|---|
| **Rating** | FI |
| **Maturity** | 2 / 3 |
| **Evidence Reviewed** | AWS NTP configuration; PostgreSQL time settings; Splunk time synchronization validation |
| **Gap Description** | Clock synchronization is managed through AWS infrastructure, which uses NTP to maintain accurate time across all services. All systems are synchronized to a common time source. However, there is no documented policy for time synchronization requirements, and clock drift monitoring is not performed for non-AWS systems. |

### A.12.5.1 Installation of Software on Operational Systems
| Field | Assessment |
|---|---|
| **Rating** | NI |
| **Maturity** | 0 / 3 |
| **Evidence Reviewed** | No software installation policy exists; MDM allows self-service installation |
| **Gap Description** | CloudBridge does not have a policy or process governing software installation on operational systems. Workstations are managed through MDM but allow self-service software installation without security review. There is no approved software list, no process for evaluating software security before deployment, and no controls to prevent installation of unauthorized software. |

### A.12.6.1 Management of Technical Vulnerabilities
| Field | Assessment |
|---|---|
| **Rating** | NI |
| **Maturity** | 0 / 3 |
| **Evidence Reviewed** | AWS Inspector scan results; GitHub Dependabot alerts; vulnerability tracking spreadsheet |
| **Gap Description** | Vulnerability scanning is performed through AWS Inspector for cloud infrastructure and Dependabot for code dependencies. However, there is no formal vulnerability management program. Remediation timelines are not defined, vulnerability exceptions are not formally managed, and scan coverage does not include all systems. Vulnerability reporting to management is informal and inconsistent. |

### A.12.6.2 Restrictions on Software Installation
| Field | Assessment |
|---|---|
| **Rating** | NI |
| **Maturity** | 0 / 3 |
| **Evidence Reviewed** | No software restriction controls documented; developer workstations have admin privileges |
| **Gap Description** | There are no restrictions on which users can install software on workstations or production systems. Developer workstations have local administrator privileges allowing installation of arbitrary software. There are no technical controls preventing installation of unsigned or untrusted software, and software installation events are not monitored on endpoints. |

### A.12.7.1 Information Systems Audit Controls
| Field | Assessment |
|---|---|
| **Rating** | FI |
| **Maturity** | 2 / 3 |
| **Evidence Reviewed** | SOC 2 Type II audit report; audit log configuration; auditor access procedures |
| **Gap Description** | Audit controls are in place supporting SOC 2 Type II audits, including audit log retention, read-only auditor access, and evidence collection procedures. However, audit controls are not specifically designed for ISO 27001 ISMS auditing. There is no internal audit program for ISMS processes, and audit evidence collection is not standardized for systematic ISMS audits. |

---

## A.13 — Communications Security

**Objective:** Ensure the protection of information in networks and supporting information processing facilities.

**Controls Assessed: 4 | FI: 1 | PI: 2 | NI: 1 | NA: 0**

### A.13.1.1 Network Controls
| Field | Assessment |
|---|---|
| **Rating** | PI |
| **Maturity** | 1 / 3 |
| **Evidence Reviewed** | AWS security group configurations; network ACL rules; WAF configuration; no network architecture diagram |
| **Gap Description** | Network controls are implemented through AWS security groups, network ACLs, and WAF rules, but these controls are not documented in a network security architecture or policy. There is no network diagram showing security perimeters, no documented firewall rule set, and no process for reviewing and approving network rule changes. Network security configurations are managed by individual engineers. |

### A.13.1.2 Security of Network Services
| Field | Assessment |
|---|---|
| **Rating** | FI |
| **Maturity** | 2 / 3 |
| **Evidence Reviewed** | AWS service security configurations; VPC endpoint policies; API Gateway security settings |
| **Gap Description** | Network services are secured through IAM policies, VPC endpoints, and security group restrictions. AWS-managed services are configured with encryption and access controls. However, there is no consolidated inventory of network services or a documented process for assessing the security of new network services before deployment. |

### A.13.1.3 Segregation in Networks
| Field | Assessment |
|---|---|
| **Rating** | PI |
| **Maturity** | 1 / 3 |
| **Evidence Reviewed** | AWS VPC configuration; environment-level network separation; no formal network segmentation design |
| **Gap Description** | Network segregation between environments is partially implemented through separate AWS VPCs for production, staging, and development. However, formal network segmentation is not documented, and there is no defined policy for isolating sensitive workloads or data tiers. Network traffic between environments is not fully restricted, and micro-segmentation is not implemented within environments. |

### A.13.2.1 Information Transfer Policies and Procedures
| Field | Assessment |
|---|---|
| **Rating** | NI |
| **Maturity** | 0 / 3 |
| **Evidence Reviewed** | No information transfer policy exists |
| **Gap Description** | CloudBridge has no formal policy governing the transfer of information between the organization and external parties. Employees share data through email, Slack, Google Drive, and third-party platforms without consistent guidance on secure transmission methods. There are no restrictions on data transfer based on classification, no approved secure file transfer mechanisms, and no process for authorizing external data sharing. |

---

## A.14 — System Acquisition, Development, and Maintenance

**Objective:** Ensure that information security is an integral part of the information systems throughout the acquisition, development, and maintenance lifecycle.

**Controls Assessed: 9 | FI: 4 | PI: 3 | NI: 2 | NA: 0**

### A.14.1.1 Information Security Requirements Analysis
| Field | Assessment |
|---|---|
| **Rating** | PI |
| **Maturity** | 1 / 3 |
| **Evidence Reviewed** | Project requirement documents; engineering design docs; ad hoc security review requests |
| **Gap Description** | Information security requirements are not systematically identified or documented during the requirements analysis phase for new systems or major enhancements. Security requirements are addressed reactively when vulnerabilities are found or when compliance obligations arise. There is no checklist or standardized process for capturing security requirements during project initiation. |

### A.14.1.2 Securing Application Services on Public Networks
| Field | Assessment |
|---|---|
| **Rating** | FI |
| **Maturity** | 2 / 3 |
| **Evidence Reviewed** | AWS WAF configuration; TLS termination configuration; API authentication (OAuth 2.0); rate limiting implementation |
| **Gap Description** | Application services exposed to public networks are secured through AWS WAF, TLS 1.3, OAuth 2.0 authentication, and rate limiting. The Django application implements CSRF protection, input validation, and secure session management. However, security controls for public-facing services are not documented in a centralized security architecture, and penetration testing is not performed on a regular cadence. |

### A.14.1.3 Protecting Application Services Transactions
| Field | Assessment |
|---|---|
| **Rating** | FI |
| **Maturity** | 2 / 3 |
| **Evidence Reviewed** | Stripe integration for payment processing; TLS encryption for all transactions; signed API requests |
| **Gap Description** | Application transactions are protected through end-to-end encryption, Stripe for payment processing (PCI-compliant), and signed API requests between services. Transaction integrity is maintained through application-level validation and database transaction controls. However, transaction security requirements are not formally documented, and transaction integrity verification is not independently tested. |

### A.14.2.1 Secure Development Policy
| Field | Assessment |
|---|---|
| **Rating** | PI |
| **Maturity** | 1 / 3 |
| **Evidence Reviewed** | Engineering coding standards; code review guidelines; CI/CD pipeline configurations |
| **Gap Description** | CloudBridge does not have a formal secure development policy. While engineering follows general coding standards and code review practices, there are no mandatory security requirements embedded in the development lifecycle. Security coding guidelines are not documented, and there is no consistent process for security training of developers on secure coding practices. |

### A.14.2.2 System Change Control Procedures
| Field | Assessment |
|---|---|
| **Rating** | PI |
| **Maturity** | 1 / 3 |
| **Evidence Reviewed** | GitHub PR process; CI/CD pipeline; deployment approval workflows |
| **Gap Description** | System change control relies on the GitHub pull request process and CI/CD pipeline, but there are no formal change control procedures specifically addressing information security impacts. Change requests do not require security impact assessment, and there is no documented process for approving, testing, and releasing changes with security considerations. Emergency changes lack security review. |

### A.14.2.5 System Security Test Acceptance
| Field | Assessment |
|---|---|
| **Rating** | NI |
| **Maturity** | 0 / 3 |
| **Evidence Reviewed** | No defined security test acceptance criteria |
| **Gap Description** | CloudBridge does not have defined acceptance criteria for security testing of new or updated information systems. There is no formal process for determining the scope and depth of security testing required before system acceptance. Security test results are not documented, and there is no sign-off process confirming that security requirements have been met before production deployment. |

### A.14.2.6 Secure Development Environment
| Field | Assessment |
|---|---|
| **Rating** | FI |
| **Maturity** | 2 / 3 |
| **Evidence Reviewed** | Development environment controls; CI/CD pipeline security; code repository access controls |
| **Gap Description** | The development environment is secured through access controls, environment separation, and CI/CD pipeline security. Code repositories are protected with branch protection rules and signed commits. However, there is no documented policy defining security requirements for development environments, and some development tools and dependencies may not be covered by vulnerability scanning. |

### A.14.2.8 System Security Testing
| Field | Assessment |
|---|---|
| **Rating** | NI |
| **Maturity** | 0 / 3 |
| **Evidence Reviewed** | No security testing methodology or schedule exists |
| **Gap Description** | CloudBridge does not perform systematic security testing of information systems. There are no defined testing types (SAST, DAST, penetration testing), no testing schedule, and no methodology for determining test scope based on system criticality. Security testing, when performed, is ad hoc and project-specific. Test results are not consistently documented or tracked. |

### A.14.2.9 System Acceptance Testing
| Field | Assessment |
|---|---|
| **Rating** | FI |
| **Maturity** | 2 / 3 |
| **Evidence Reviewed** | Engineering QA process; user acceptance test records; deployment checklists |
| **Gap Description** | System acceptance testing focuses on functional requirements and performance validation but does not consistently include security acceptance criteria. There are no defined security test cases or security pass/fail criteria in the acceptance process. Security sign-off is not required before systems are promoted to production, and acceptance testing documentation is not standardized. |

---

## A.15 — Supplier Relationships

**Objective:** Ensure the protection of the organization's assets that is accessible by suppliers.

**Controls Assessed: 5 | FI: 1 | PI: 1 | NI: 3 | NA: 0**

### A.15.1.1 Information Security Policy for Supplier Relationships
| Field | Assessment |
|---|---|
| **Rating** | NI |
| **Maturity** | 0 / 3 |
| **Evidence Reviewed** | No supplier security policy exists; no standardized supplier security requirements |
| **Gap Description** | CloudBridge has not established an information security policy governing supplier relationships. There are no standardized security requirements for third-party vendors, no supplier security classification framework, and no process for identifying which suppliers require security assessments. Supplier security is managed on an ad-hoc basis dependent on individual procurement decisions. |

### A.15.1.2 Addressing Security Within Supplier Agreements
| Field | Assessment |
|---|---|
| **Rating** | PI |
| **Maturity** | 1 / 3 |
| **Evidence Reviewed** | Select supplier agreements with security clauses; AWS DPA; SOC 2 reports obtained from key vendors |
| **Gap Description** | Some supplier agreements include security-related clauses, particularly with major vendors like AWS (DPA) and Okta (SOC 2 reports). However, security requirements are not consistently included in all supplier contracts. There is no standard security addendum or minimum security requirements language used across procurement. Contract review for security adequacy is not systematic. |

### A.15.1.3 Information and Communication Technology Supply Chain
| Field | Assessment |
|---|---|
| **Rating** | NI |
| **Maturity** | 0 / 3 |
| **Evidence Reviewed** | No supply chain risk assessment exists |
| **Gap Description** | CloudBridge has not assessed information security risks associated with its ICT supply chain. Third-party dependencies have not been formally mapped, and supplier concentration risk has not been evaluated. The organization relies on critical suppliers (AWS, Okta, Datadog, Splunk, GitHub) without assessing their security posture or dependency risks. |

### A.15.2.1 Monitoring and Review of Supplier Services
| Field | Assessment |
|---|---|
| **Rating** | NI |
| **Maturity** | 0 / 3 |
| **Evidence Reviewed** | No formal supplier monitoring process exists |
| **Gap Description** | CloudBridge does not have a formal process for monitoring supplier service delivery against security requirements. Supplier security posture changes are not tracked, and service level agreement compliance is not systematically reviewed. Supplier monitoring procedures need to be developed as part of the supplier security program. |

### A.15.2.2 Managing Changes to Supplier Services
| Field | Assessment |
|---|---|
| **Rating** | FI |
| **Maturity** | 2 / 3 |
| **Evidence Reviewed** | Ad hoc review of supplier change notifications; no formal change management for supplier services |
| **Gap Description** | Changes to supplier services that may impact information security are not systematically assessed. When suppliers such as AWS, Datadog, or Splunk change their service offerings, terms, or security controls, there is no structured process to evaluate the information security impact. Supplier change notifications are not consistently reviewed or documented. |

---

## A.16 — Information Security Incident Management

**Objective:** Ensure a consistent and effective approach to the management of information security incidents, including communication on security events and weaknesses.

**Controls Assessed: 5 | FI: 2 | PI: 2 | NI: 1 | NA: 0**

### A.16.1.1 Responsibilities and Procedures
| Field | Assessment |
|---|---|
| **Rating** | FI |
| **Maturity** | 2 / 3 |
| **Evidence Reviewed** | Incident response plan v3.1; incident response team roster; PagerDuty on-call schedules |
| **Gap Description** | Information security incident responsibilities and procedures are documented in the incident response plan, which is aligned with SOC 2 requirements. However, the plan is not specifically structured for ISO 27001 ISMS alignment. It lacks defined reporting timelines to ISMS management, and incident documentation templates do not capture all ISO 27001-required information. |

### A.16.1.4 Assessment of and Decision on Information Security Events
| Field | Assessment |
|---|---|
| **Rating** | PI |
| **Maturity** | 1 / 3 |
| **Evidence Reviewed** | Incident triage guidelines; severity classification in PagerDuty; incident assessment records |
| **Gap Description** | Information security events are assessed and classified during triage, but there are no standardized event classification criteria aligned with business impact. Assessment decisions are based on responder judgment rather than documented criteria. There is no formal process for distinguishing between information security events and incidents, and event assessment records are not consistently maintained. |

### A.16.1.5 Response to Information Security Incidents
| Field | Assessment |
|---|---|
| **Rating** | PI |
| **Maturity** | 1 / 3 |
| **Evidence Reviewed** | Incident response playbooks; past incident records; post-incident review documents |
| **Gap Description** | Incident response procedures cover general detection, analysis, containment, and recovery steps. However, detailed response playbooks for specific incident types (ransomware, data breach, account compromise, insider threat) are not developed. Forensic evidence collection procedures are not documented, and incident response team roles and contact information are not regularly updated. |

### A.16.1.6 Learning From Information Security Incidents
| Field | Assessment |
|---|---|
| **Rating** | FI |
| **Maturity** | 2 / 3 |
| **Evidence Reviewed** | Post-incident review records; lessons learned documentation; incident trend analysis |
| **Gap Description** | Post-incident reviews are conducted for significant incidents, and lessons learned are documented. However, findings from incident reviews are not consistently fed into the ISMS risk assessment or corrective action process. There is no formal process for tracking the implementation of corrective actions identified during post-incident reviews across the organization. |

### A.16.1.7 Collection of Evidence
| Field | Assessment |
|---|---|
| **Rating** | NI |
| **Maturity** | 0 / 3 |
| **Evidence Reviewed** | No documented evidence collection procedures exist |
| **Gap Description** | CloudBridge has no documented procedures for the identification, collection, acquisition, and preservation of evidence related to information security incidents. There are no defined forensic readiness capabilities, and the organization does not currently have access to forensic analysis tools or expertise. Evidence handling procedures are necessary for incidents that may lead to legal or disciplinary action. |

---

## A.17 — Business Continuity

**Objective:** Ensure that information security continuity is embedded in the organization's business continuity management systems.

**Controls Assessed: 3 | FI: 0 | PI: 1 | NI: 2 | NA: 0**

### A.17.1.1 Planning Business Continuity
| Field | Assessment |
|---|---|
| **Rating** | NI |
| **Maturity** | 0 / 3 |
| **Evidence Reviewed** | Business continuity plan v1.0; no business impact analysis conducted |
| **Gap Description** | CloudBridge has a business continuity plan, but it was developed without a formal business impact analysis and is not aligned with ISO 27001 requirements. The plan does not address information security continuity requirements, and there is no documented methodology for determining business continuity priorities, recovery time objectives, or recovery point objectives for information security functions. |

### A.17.1.2 Implementing Business Continuity
| Field | Assessment |
|---|---|
| **Rating** | PI |
| **Maturity** | 1 / 3 |
| **Evidence Reviewed** | Business continuity plan v1.0; AWS infrastructure redundancy; backup configurations |
| **Gap Description** | The business continuity plan documents procedures for recovering critical operations following a disruption. However, the plan has not been tested or exercised, and key personnel are unfamiliar with their BC roles. The plan's assumptions about recovery capabilities have not been validated, and dependencies on AWS availability zones and third-party services have not been tested. |

### A.17.1.3 Verification, Review, and Evaluation of Business Continuity
| Field | Assessment |
|---|---|
| **Rating** | NI |
| **Maturity** | 0 / 3 |
| **Evidence Reviewed** | No BC testing or exercise records exist |
| **Gap Description** | CloudBridge has not performed any verification, review, or evaluation of its business continuity arrangements. There are no documented tabletop exercises, simulation tests, or full-scale recovery drills. The BC plan has not been tested against realistic disruption scenarios, and there is no process for updating the plan based on test results or organizational changes. |

---

## A.18 — Compliance

**Objective:** Avoid breaches of legal, statutory, regulatory, or contractual obligations related to information security and of any security requirements.

**Controls Assessed: 5 | FI: 2 | PI: 2 | NI: 1 | NA: 0**

### A.18.1.1 Identification of Applicable Legislation
| Field | Assessment |
|---|---|
| **Rating** | PI |
| **Maturity** | 1 / 3 |
| **Evidence Reviewed** | SOC 2 compliance framework; GDPR assessment documentation; no legal obligations register |
| **Gap Description** | CloudBridge has identified some applicable legal and regulatory requirements (SOC 2, GDPR) but has no systematic process for identifying, monitoring, and tracking all legal, statutory, regulatory, and contractual obligations. There is no compliance obligations register, and changes to relevant regulations are not tracked. The organization lacks a process for assessing the impact of regulatory changes on the ISMS. |

### A.18.1.2 Intellectual Property Rights
| Field | Assessment |
|---|---|
| **Rating** | FI |
| **Maturity** | 2 / 3 |
| **Evidence Reviewed** | Software licensing records; open source license compliance (FOSSA); intellectual property assignment agreements |
| **Gap Description** | Intellectual property rights are addressed through employment agreements that assign IP to the company, software licensing compliance, and open source license management. However, there is no documented intellectual property policy specifically addressing information security aspects of IP protection, and IP classification is not aligned with the information classification scheme. |

### A.18.1.3 Protection of Records
| Field | Assessment |
|---|---|
| **Rating** | PI |
| **Maturity** | 1 / 3 |
| **Evidence Reviewed** | Data retention practices in AWS; backup retention configurations; no formal records retention schedule |
| **Gap Description** | Records protection is partially implemented through backup and retention configurations in AWS, but there is no formal records management policy or retention schedule. Record retention periods are not uniformly defined based on legal, regulatory, and business requirements. There is no documented process for secure disposal of records when retention periods expire. |

### A.18.1.4 Privacy and Protection of Personally Identifiable Information
| Field | Assessment |
|---|---|
| **Rating** | FI |
| **Maturity** | 2 / 3 |
| **Evidence Reviewed** | Privacy policy; GDPR compliance measures; data processing agreements; CCPA assessment |
| **Gap Description** | Privacy controls are implemented to comply with GDPR and CCPA requirements, including data subject rights processes, privacy notices, and data processing agreements. However, privacy controls are not integrated with the ISMS framework, and there is no documented process for privacy impact assessments as part of the ISMS risk management process. |

### A.18.2.1 Independent Review of Information Security
| Field | Assessment |
|---|---|
| **Rating** | NI |
| **Maturity** | 0 / 3 |
| **Evidence Reviewed** | No independent ISMS review has been conducted |
| **Gap Description** | CloudBridge has not conducted an independent review of its information security management system. While SOC 2 audits provide external assessment of controls, no review has been performed specifically against ISO 27001 ISMS requirements. There is no internal audit program covering ISMS processes and controls, and no management review process for ISMS performance evaluation. |

---

## Controls Assessment Summary

### Overall Results

| Rating | Count | Percentage |
|---|---|---|
| Fully Implemented (FI) | 35 | 38% |
| Partially Implemented (PI) | 32 | 34% |
| Not Implemented (NI) | 21 | 23% |
| Not Applicable (NA) | 5 | 5% |
| **Total** | **93** | **100%** |

**Note:** Per-clause breakdowns below reference legacy 2013 clause numbering for internal traceability. The 93-control total and rating distribution align with the ISO 27001:2022 Statement of Applicability. For the official 2022 thematic grouping (Organizational / People / Physical / Technological), refer to `06-Statement-of-Applicability.md`.

### Results by Clause

| Clause | Total | FI | PI | NI | NA |
|---|---|---|---|---|---|
| A.5 Information Security Policies | 2 | 0 | 1 | 1 | 0 |
| A.6 Organization of Information Security | 7 | 3 | 2 | 2 | 0 |
| A.7 Human Resource Security | 6 | 3 | 2 | 1 | 0 |
| A.8 Asset Management | 10 | 4 | 3 | 2 | 1 |
| A.9 Access Control | 14 | 7 | 5 | 2 | 0 |
| A.10 Cryptography | 2 | 0 | 1 | 1 | 0 |
| A.11 Physical and Environmental Security | 8 | 5 | 1 | 1 | 1 |
| A.12 Operations Security | 15 | 6 | 5 | 4 | 0 |
| A.13 Communications Security | 4 | 1 | 2 | 1 | 0 |
| A.14 System Acquisition, Development, Maintenance | 9 | 4 | 3 | 2 | 0 |
| A.15 Supplier Relationships | 5 | 1 | 1 | 3 | 0 |
| A.16 Information Security Incident Management | 5 | 2 | 2 | 1 | 0 |
| A.17 Business Continuity | 3 | 0 | 1 | 2 | 0 |
| A.18 Compliance | 5 | 2 | 2 | 1 | 0 |
| **Total** | **93** | **35** | **32** | **21** | **5** |

### ISMS Maturity

| Metric | Score |
|---|---|
| Current ISMS Maturity | 1.9 / 4.0 |
| Target ISMS Maturity | 3.5 / 4.0 |
| Maturity Gap | 1.6 |
