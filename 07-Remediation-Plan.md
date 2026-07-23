# Remediation Plan — Corrective Action Plan

## CloudBridge Technologies Inc. — ISO 27001:2022

| Document Information | |
|---|---|
| Document Owner | James Mitchell, CISO |
| Prepared By | Lisa Chen, Compliance Manager |
| Date | June 20, 2026 |
| Version | 1.0 |
| Classification | Confidential |

---

## 1. Executive Summary

This remediation plan defines the corrective actions required to address the 48 findings identified during the ISO 27001:2022 gap assessment conducted May 12 – June 20, 2026. The plan spans 10–12 months across three phases with an estimated total budget of $350K–$500K. Successful implementation will raise CloudBridge's ISMS maturity from 1.9/4 to the target of 3.5/4 and position the company for certification audit in Q3 2027.

### Assessment Summary

| Metric | Value |
|---|---|
| Total Annex A Controls | 93 |
| Fully Implemented (FI) | 35 (38%) |
| Partially Implemented (PI) | 32 (34%) |
| Not Implemented (NI) | 21 (23%) |
| Not Applicable (NA) | 5 (5%) |
| **Total Findings** | **48** |
| Critical | 5 |
| High | 14 |
| Medium | 18 |
| Low | 11 |
| Current ISMS Maturity | 1.9/4 |
| Target ISMS Maturity | 3.5/4 |

---

## 2. Remediation Approach

The remediation is organized into three sequential phases:

### Phase 1 — Foundation (Months 1–4)
**Budget: $120K–$180K**

Focus on establishing the ISMS governance foundation:
- Develop and approve ISMS policy framework and governance charter
- Conduct full asset inventory and classification
- Complete Statement of Applicability and risk assessment
- Establish information security roles and responsibilities
- Deploy security awareness training program
- Implement policy management and document control system

### Phase 2 — Implementation (Months 4–8)
**Budget: $150K–$200K**

Focus on deploying technical and organizational controls:
- Implement access review processes and privileged access management
- Conduct supplier security assessments and update agreements
- Deploy incident management and breach notification procedures
- Develop and test business continuity and disaster recovery plans
- Implement technical controls (CSPM, DLP, vulnerability management)
- Establish secure development lifecycle practices

### Phase 3 — Optimization (Months 8–12)
**Budget: $80K–$120K**

Focus on validation and continuous improvement:
- Conduct internal audit
- Perform management review
- Implement corrective actions from internal audit
- Conduct pre-certification assessment
- Remediate any remaining findings
- Prepare for Stage 1 and Stage 2 certification audits

---

## 3. Detailed Remediation Actions

### 3.1 Critical Findings (5)

| Finding ID | Finding Description | Action | Owner | Timeline | Est. Cost | Priority | Dependencies |
|---|---|---|---|---|---|---|---|
| ISO-F-001 | Develop ISMS policy framework and governance charter | Create and approve ISMS top-level policy, supporting policies, and governance structure defining roles, responsibilities, and authority | James Mitchell | Month 1 | $15,000 | P1 | Executive sponsorship |
| ISO-F-002 | Conduct full asset inventory and classification | Perform comprehensive inventory of all information assets, assign classification labels, and establish asset register with owners | Sarah Kim | Month 2 | $20,000 | P1 | ISO-F-001 |
| ISO-F-003 | Implement quarterly access review process | Design and deploy recurring access review workflow covering all production systems, SaaS apps, and infrastructure | Raj Patel | Month 4 | $25,000 | P1 | ISO-F-002 |
| ISO-F-004 | Develop and implement access control policy | Create formal access control policy aligned with ISO 27001 A.9 covering user lifecycle management, privileged access, password standards, and network access restrictions | James Mitchell | Month 3 | $15,000 | P1 | ISO-F-001 |
| ISO-F-005 | Schedule and execute BC plan testing and exercises | Conduct tabletop exercise within 30 days, followed by technical recovery test within 90 days. Document results, identify gaps, and establish annual BC testing calendar | Sarah Kim | Month 5 | $30,000 | P1 | ISO-F-002 |

### 3.2 High Findings (14)

| Finding ID | Finding Description | Action | Owner | Timeline | Est. Cost | Priority | Dependencies |
|---|---|---|---|---|---|---|---|
| ISO-F-006 | Establish policy review and version control process | Create policy management framework with 12-month review cycle, documented review criteria, approval workflows, and version histories for all security policies | Lisa Chen | Month 3 | $10,000 | P1 | ISO-F-001 |
| ISO-F-007 | Integrate information security into project management | Define security review checkpoints at project initiation, design, development, and go-live phases. Provide security requirement checklists and establish security representation in project steering | Sarah Kim | Month 5 | $10,000 | P2 | ISO-F-001 |
| ISO-F-008 | Develop risk-based background screening policy | Create screening policy covering all employee and contractor types, define levels based on role sensitivity, and integrate screening into onboarding gating process | Lisa Chen | Month 4 | $8,000 | P1 | ISO-F-001 |
| ISO-F-009 | Implement information classification scheme | Create classification policy defining levels (public, internal, confidential, restricted), labeling criteria, handling procedures, and employee training on classification requirements | Lisa Chen | Month 4 | $12,000 | P1 | ISO-F-002 |
| ISO-F-010 | Create documented access control policy | Develop access control policy defining access principles, user registration/de-registration, privileged access management, password requirements, and network access controls | Raj Patel | Month 5 | $10,000 | P2 | ISO-F-001 |
| ISO-F-011 | Implement privileged access management program | Inventory all privileged accounts, enforce role-based privilege assignment, deploy just-in-time access for critical systems, and establish quarterly privileged access reviews | Raj Patel | Month 6 | $35,000 | P2 | ISO-F-003 |
| ISO-F-012 | Develop and implement cryptographic policy | Define approved algorithms, key lengths, protocol requirements, and encryption standards for different data classifications. Establish cryptographic review process | Raj Patel | Month 7 | $12,000 | P2 | ISO-F-002 |
| ISO-F-013 | Implement formal change management process | Define change types, risk assessment criteria, approval workflows, and post-implementation review. Establish Change Advisory Board with engineering and security representation | Sarah Kim | Month 6 | $8,000 | P2 | ISO-F-001 |
| ISO-F-014 | Design and implement network segmentation | Create network segmentation between dev, staging, and production environments using security groups, network ACLs, and separate VPCs. Document network architecture | Raj Patel | Month 7 | $15,000 | P2 | ISO-F-002 |
| ISO-F-015 | Develop secure development policy | Create secure coding standards, integrate SAST/DAST/SCA tools into CI/CD pipeline, and establish security testing gates before deployment | Raj Patel | Month 5 | $15,000 | P1 | ISO-F-002 |
| ISO-F-016 | Establish supplier security program | Create vendor risk classification framework, standardized security assessment questionnaires, contractual security requirements, and periodic reassessment cycles | Lisa Chen | Month 4 | $15,000 | P2 | ISO-F-001 |
| ISO-F-017 | Align incident response plan with ISO 27001 | Update IR plan to define incident classification based on business impact, establish reporting timelines to management, and implement lessons-learned process feeding into ISMS | James Mitchell | Month 6 | $12,000 | P2 | ISO-F-001 |
| ISO-F-018 | Conduct business impact analysis for ISMS continuity | Perform BIA covering information security functions, identify critical security processes and dependencies, and update BCP with ISMS continuity requirements | Sarah Kim | Month 5 | $15,000 | P2 | ISO-F-002 |
| ISO-F-019 | Establish regulatory compliance management process | Create legal and regulatory obligations register, assign ownership for monitoring regulatory changes, and integrate compliance review into policy management cycle | Lisa Chen | Month 3 | $8,000 | P2 | ISO-F-001 |

### 3.3 Medium Findings (18)

| Finding ID | Finding Description | Action | Owner | Timeline | Est. Cost | Priority | Dependencies |
|---|---|---|---|---|---|---|---|
| ISO-F-020 | Create internal audit program | Develop internal audit schedule, train internal auditors, and create audit checklist aligned to ISO 27001:2022 | Lisa Chen | Month 8 | $12,000 | P2 | ISO-F-001 |
| ISO-F-021 | Implement management review process | Schedule quarterly management review meetings, define agenda and inputs, and establish management review minutes template | James Mitchell | Month 8 | $3,000 | P2 | ISO-F-020 |
| ISO-F-022 | Develop corrective action process | Establish CAPA process for non-conformities, define root cause analysis methodology, and implement tracking system | Lisa Chen | Month 9 | $6,000 | P3 | ISO-F-020 |
| ISO-F-023 | Document information transfer procedures | Create secure information transfer policy covering email, file sharing, APIs, and third-party data exchange | James Mitchell | Month 5 | $4,000 | P2 | ISO-F-001 |
| ISO-F-024 | Implement logging and monitoring improvements | Enhance logging coverage for critical systems, implement log retention policies, and deploy centralized SIEM correlation rules | Raj Patel | Month 5 | $15,000 | P2 | None |
| ISO-F-025 | Establish capacity management process | Document capacity management plan, define thresholds for key infrastructure, and automate scaling alerts | Sarah Kim | Month 6 | $6,000 | P3 | ISO-F-002 |
| ISO-F-026 | Implement secure coding training for developers | Deliver OWASP Top 10 training, implement code review checklists, and integrate SAST/DAST into CI/CD pipeline | Raj Patel | Month 6 | $15,000 | P2 | ISO-F-011 |
| ISO-F-027 | Create configuration management and hardening standards | Develop configuration baselines for AWS, containers, databases, and endpoints; automate with IaC | Sarah Kim | Month 5 | $10,000 | P2 | ISO-F-002 |
| ISO-F-028 | Implement test data management and data masking | Establish test data policy, implement data masking for non-production environments, and ensure PII is not used in test | Sarah Kim | Month 8 | $8,000 | P3 | ISO-F-002 |
| ISO-F-029 | Establish information deletion procedures | Create data retention and deletion policy, implement automated deletion workflows, and document disposal evidence | Lisa Chen | Month 7 | $6,000 | P3 | ISO-F-002 |
| ISO-F-030 | Implement contact with authorities procedure | Document procedures for contacting regulatory bodies, law enforcement, and supervisory authorities during incidents | James Mitchell | Month 4 | $2,000 | P2 | ISO-F-004 |
| ISO-F-031 | Establish threat intelligence capability | Subscribe to threat intelligence feeds, integrate with SIEM, and establish threat briefing cadence for security team | James Mitchell | Month 6 | $8,000 | P3 | ISO-F-009 |
| ISO-F-032 | Implement security in project management | Integrate information security requirements into project management methodology and project initiation checklists | Sarah Kim | Month 7 | $4,000 | P3 | ISO-F-001 |
| ISO-F-033 | Develop evidence collection and forensics procedures | Document digital forensics process, identify forensic tools, and train incident responders on evidence handling | James Mitchell | Month 6 | $10,000 | P3 | ISO-F-004 |
| ISO-F-034 | Implement information security during disruption procedures | Create procedures for maintaining information security during system outages, disaster recovery, and business continuity events | Sarah Kim | Month 8 | $5,000 | P3 | ISO-F-005 |
| ISO-F-035 | Establish secure area procedures for Atlanta office | Define secure zones in office, implement access restrictions for sensitive areas, and maintain visitor logs | James Mitchell | Month 4 | $3,000 | P3 | None |
| ISO-F-036 | Deploy storage media management procedures | Define procedures for use, transport, and disposal of portable storage media; implement technical restrictions | Raj Patel | Month 6 | $4,000 | P3 | ISO-F-002 |
| ISO-F-037 | Implement supplier monitoring and review process | Establish quarterly supplier review cadence, define KPIs for supplier security performance, and document review outcomes | Lisa Chen | Month 7 | $6,000 | P3 | ISO-F-007 |

### 3.4 Low Findings (11)

| Finding ID | Finding Description | Action | Owner | Timeline | Est. Cost | Priority | Dependencies |
|---|---|---|---|---|---|---|---|
| ISO-F-038 | Create information security roles and responsibilities matrix | Document RACI matrix for all ISMS roles, update job descriptions, and communicate to all staff | James Mitchell | Month 2 | $3,000 | P3 | ISO-F-001 |
| ISO-F-039 | Implement information labeling procedures | Deploy automated data labeling tools, create labeling guidelines, and train employees on classification labels | Lisa Chen | Month 7 | $5,000 | P3 | ISO-F-017 |
| ISO-F-040 | Establish contact with special interest groups | Identify relevant ISACs and peer groups, establish membership, and designate representative | James Mitchell | Month 5 | $2,000 | P3 | None |
| ISO-F-041 | Document acceptable use policy enforcement | Update acceptable use policy, implement technical enforcement controls, and conduct annual attestation | Raj Patel | Month 4 | $3,000 | P3 | ISO-F-001 |
| ISO-F-042 | Implement security event reporting mechanism | Deploy anonymous security event reporting channel, create reporting guidelines, and train employees on reporting | Lisa Chen | Month 4 | $4,000 | P3 | ISO-F-001 |
| ISO-F-043 | Develop remote working policy | Create formal remote work policy covering security requirements, VPN usage, and endpoint compliance | James Mitchell | Month 3 | $2,000 | P3 | ISO-F-001 |
| ISO-F-044 | Implement access control policy updates | Review and update access control policy to align with ISO 27001 requirements, include segregation of duties | Raj Patel | Month 5 | $3,000 | P3 | ISO-F-003 |
| ISO-F-045 | Create intellectual property rights procedures | Document IP protection procedures, implement copyright compliance checks, and establish software licensing inventory | Lisa Chen | Month 4 | $3,000 | P3 | None |
| ISO-F-046 | Establish protection of records procedures | Define record retention schedule, implement secure storage for records, and establish disposal authorization process | Lisa Chen | Month 6 | $4,000 | P3 | ISO-F-029 |
| ISO-F-047 | Implement independent review of information security | Engage external auditor for independent review of ISMS, document findings, and implement recommendations | James Mitchell | Month 9 | $20,000 | P3 | ISO-F-020 |
| ISO-F-048 | Create documented operating procedures for key processes | Document SOPs for all ISMS-critical processes, implement document control, and establish review cycle | Lisa Chen | Month 5 | $6,000 | P3 | ISO-F-001 |

---

## 4. Cost Summary by Phase

| Phase | Description | Months | Low Estimate | High Estimate |
|---|---|---|---|---|
| Phase 1 | Foundation | Months 1–4 | $120,000 | $180,000 |
| Phase 2 | Implementation | Months 4–8 | $150,000 | $200,000 |
| Phase 3 | Optimization | Months 8–12 | $80,000 | $120,000 |
| **Total** | | **10–12 months** | **$350,000** | **$500,000** |

### Cost by Priority

| Priority | Count | Total Cost (Est.) | Percentage |
|---|---|---|---|
| P1 | 9 | $195,000 | 42% |
| P2 | 16 | $178,000 | 38% |
| P3 | 23 | $92,000 | 20% |
| **Total** | **48** | **$462,000** | **100%** |

---

## 5. Milestone Timeline

| Milestone | Target Date | Phase | Key Deliverables |
|---|---|---|---|
| ISMS policy framework approved | Month 1 | 1 | Policy suite, governance charter |
| Asset inventory complete | Month 2 | 1 | Asset register, classification scheme |
| SoA and risk assessment approved | Month 3 | 1 | SoA, risk assessment report, treatment plan |
| Security awareness program launched | Month 3 | 1 | Training materials, LMS configured |
| PAM solution deployed | Month 4 | 1/2 | PAM system, privileged access workflows |
| Access review process operational | Month 4 | 1/2 | Access review schedule, automated workflows |
| Vulnerability management program active | Month 4 | 2 | Scanning tools, remediation SLAs |
| CSPM tool deployed | Month 5 | 2 | CSPM platform, compliance dashboards |
| Vendor risk assessments complete | Month 6 | 2 | Vendor risk scores, remediation plans |
| SSDLC program implemented | Month 7 | 2 | Secure coding standards, SAST/DAST integration |
| BCP/DRP tested | Month 8 | 2 | BCP/DRP documents, test results |
| Internal audit conducted | Month 9 | 3 | Audit report, corrective actions |
| Management review completed | Month 10 | 3 | Review minutes, improvement plan |
| Pre-certification assessment | Month 11 | 3 | Gap analysis, readiness report |
| Certification Stage 1 audit ready | Month 12 | 3 | Full ISMS documentation, evidence package |

---

## 6. Risk Acceptance Process

Findings that cannot be fully remediated before the certification audit will follow this risk acceptance process:

### 6.1 Criteria for Risk Acceptance

A finding may be accepted only if ALL of the following conditions are met:

1. The residual risk associated with the finding is rated **Medium (10–14)** or **Low (5–9)** after compensating controls are applied
2. A documented rationale explains why full remediation is not feasible within the timeline
3. Compensating controls are in place to reduce risk to an acceptable level
4. The finding does not represent a systemic failure of the ISMS
5. The finding does not contravene any legal or regulatory requirement

### 6.2 Risk Acceptance Authority

| Residual Risk Level | Approval Authority |
|---|---|
| Low (5–9) | CISO (James Mitchell) |
| Medium (10–14) | CISO + CEO (Amanda Foster) |
| High (15–19) | Not eligible for acceptance |
| Critical (20–25) | Not eligible for acceptance |

### 6.3 Risk Acceptance Process

1. Finding owner submits Risk Acceptance Request (RAR) to Compliance Manager
2. Compliance Manager reviews compensating controls and residual risk calculation
3. CISO evaluates request against acceptance criteria
4. Required approvals obtained per authority matrix
5. RAR logged in risk register with expiration date
6. Accepted risks reviewed at each management review meeting
7. Acceptance expires after 12 months or upon significant change

### 6.4 Expected Accepted Findings for Certification Audit

Based on the current remediation timeline, the following findings are candidates for risk acceptance prior to certification:

| Finding ID | Description | Residual Risk | Compensating Controls | Review Date |
|---|---|---|---|---|
| ISO-F-047 | Independent review of information security | Medium | SOC 2 Type II audit provides equivalent external review annually | Month 9 |
| ISO-F-036 | Storage media management procedures | Low | Technical controls prevent unauthorized media use; BYOD policy | Month 6 |
| ISO-F-045 | Intellectual property rights procedures | Low | Standard legal agreements cover IP protection; no history of incidents | Month 4 |
| ISO-F-046 | Protection of records procedures | Low | AWS backup and retention policies in place; retention schedules exist | Month 6 |

---

## 7. Resource Plan

### 7.1 Internal Resources

| Role | Allocation | Responsibility |
|---|---|---|
| James Mitchell (CISO) | 40% | Program owner, policy approval, risk acceptance |
| Lisa Chen (Compliance Manager) | 80% | Project management, documentation, vendor coordination |
| Sarah Kim (Head of Engineering) | 25% | Technical controls, engineering changes |
| Raj Patel (CTO) | 20% | Access control, infrastructure changes |
| Michael Torres (External DPO) | 5% | Privacy impact assessments, regulatory guidance |

### 7.2 External Resources

| Resource | Estimated Cost | Purpose |
|---|---|---|
| ISO 27001 consulting firm | $80,000–$120,000 | ISMS implementation guidance, documentation templates |
| Internal audit provider | $25,000–$35,000 | Independent internal audit |
| Penetration testing firm | $30,000–$45,000 | Annual penetration testing |
| Pre-certification assessor | $15,000–$25,000 | Gap analysis, readiness assessment |
| Certification body | $40,000–$60,000 | Stage 1 and Stage 2 audits |

---

## 8. Dependencies and Risks

### 8.1 Key Dependencies

| Dependency | Impact if Not Met | Mitigation |
|---|---|---|
| Executive sponsorship and budget approval | Program delays, resource constraints | Regular executive briefings with risk register |
| Availability of engineering resources | Technical control deployment delays | Sprint planning alignment with project milestones |
| Vendor cooperation on security assessments | Incomplete supplier risk picture | Contractual right-to-audit clauses |
| External consultant engagement | Documentation delays | RFP process initiated in Month 1 |

### 8.2 Remediation Risks

| Risk | Likelihood | Impact | Mitigation |
|---|---|---|---|
| Resource contention with product development | High | Medium | Dedicated engineering sprints for security work |
| Scope creep during implementation | Medium | Medium | Strict change control on remediation plan |
| Delays in external consultant availability | Medium | High | Multiple firms identified in RFP |
| Key personnel turnover | Low | High | Cross-train Lisa Chen and James Mitchell on all processes |

---

## 9. Monitoring and Reporting

| Report | Frequency | Audience |
|---|---|---|
| Remediation status dashboard | Weekly | Project team |
| Progress report | Bi-weekly | CISO and CTO |
| Executive steering committee | Monthly | CEO, CISO, CTO, Head of Engineering |
| Risk register review | Quarterly | Security Committee |
| Management review | Quarterly | Senior leadership |

---

## 10. Document Approvals

| Role | Name | Signature | Date |
|---|---|---|---|
| Chief Information Security Officer | James Mitchell | | |
| Chief Executive Officer | Amanda Foster | | |
| Compliance Manager | Lisa Chen | | |

---

## Appendix: Finding Severity Distribution

| Severity | Count | Phase | Budget Allocation |
|---|---|---|---|
| Critical | 5 | Phase 1–2 | $108,000 |
| High | 14 | Phase 2–3 | $210,000 |
| Medium | 18 | Phase 2–3 | $121,000 |
| Low | 11 | Phase 1–2 | $55,000 |
| **Total** | **48** | | **$494,000** |
