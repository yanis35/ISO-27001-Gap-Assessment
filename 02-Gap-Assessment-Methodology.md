# 02 — Gap Assessment Methodology

## Assessment Overview

| Field | Detail |
|---|---|
| **Standard** | ISO 27001:2022 (Clauses 4–10) |
| **Control Guidance** | ISO 27002:2022 |
| **Controls Assessed** | 93 Annex A controls across 14 clauses (A.5–A.18) |
| **Assessment Period** | 6 weeks (May 12 – June 20, 2026) |
| **Assessment Team** | 3 assessors |
| **Staff Interviewed** | 22 across 6 departments |
| **Documents Reviewed** | 45+ |

---

## Standards Referenced

- **ISO 27001:2022** — Information security, cybersecurity and privacy protection — Information security management systems — Requirements (Clauses 4–10)
- **ISO 27002:2022** — Information security, cybersecurity and privacy protection — Code of practice for information security controls (control guidance for Annex A)

---

## Assessment Phases

### Phase 1: Planning & Scoping (Week 1)

**Activities:**
- Define ISMS scope in collaboration with CloudBridge stakeholders
- Identify key personnel and schedule interviews
- Review existing certifications (SOC 2 Type II) and documentation inventory
- Establish communication channels and document repository access
- Finalize assessment schedule and resource allocation

**Deliverables:**
- Assessment plan
- Document request list (DRL)
- Interview schedule

---

### Phase 2: Document Review (Weeks 1–2)

**Activities:**
- Collect and catalog 45+ documents including policies, procedures, records, and evidence
- Review existing information security policies, standards, and guidelines
- Assess organizational structure and governance documentation
- Review prior SOC 2 Type II audit reports and remediation evidence
- Identify document gaps and missing artifacts

**Documents Reviewed Include:**
- Information security policy
- Access control policy
- Acceptable use policy
- Incident response plan
- Business continuity plan
- Risk assessment methodology
- Data classification policy
- Supplier security policy
- Change management policy
- Business continuity/disaster recovery plan
- Training and awareness records
- Asset inventory records
- Vendor due diligence records
- Previous audit reports (SOC 2 Type II)

**Deliverables:**
- Document review log
- Document gap analysis

---

### Phase 3: Control Testing (Weeks 2–5)

**Activities:**
- Assess all 93 Annex A controls across 14 clauses (A.5–A.18)
- Conduct interviews with 22 staff members across Engineering, Product, Sales, Operations, Finance, and HR
- Perform technical testing of security controls (access controls, logging, monitoring, configuration management)
- Review AWS multi-account architecture (ECS/EKS, RDS PostgreSQL, ElastiCache Redis)
- Evaluate Okta SSO configuration, Splunk SIEM, and Datadog monitoring
- Assess GitHub Actions CI/CD pipeline security controls
- Sample control evidence for operating effectiveness

**Assessment Approach:**
- Document review — examine policies, procedures, and records
- Interviews — discuss control implementation with process owners
- Technical testing — verify control operation through observation and testing
- Control sampling — select representative samples of evidence for testing

**Deliverables:**
- Control testing worksheets
- Interview notes
- Technical testing results

---

### Phase 4: Gap Analysis & Reporting (Weeks 5–6)

**Activities:**
- Analyze control testing results against ISO 27001:2022 requirements
- Calculate ISMS maturity score (current: 1.9/4)
- Prioritize findings using risk rating methodology
- Develop remediation recommendations and estimated effort
- Draft Statement of Applicability (SoA) with justification for each control
- Prepare executive summary and board-level presentation

**Deliverables:**
- Gap assessment report
- Risk treatment plan
- Remediation roadmap
- Statement of Applicability (SoA)
- Executive summary

---

## Maturity Model

A 4-level maturity model is used to assess the organization's ISMS capability:

| Level | Name | Description |
|---|---|---|
| **Level 0** | Non-existent | No processes in place. Security controls are absent or completely ad-hoc. |
| **Level 1** | Initial/Ad-hoc | Processes are reactive and undocumented. Success depends on individual effort. No repeatability. |
| **Level 2** | Repeatable | Processes are documented and followed consistently. Basic governance exists. |
| **Level 3** | Defined | Processes are measured, monitored, and optimized. Continuous improvement is embedded. |

**Current Maturity:** 1.9/4 (Level 1: Initial/Ad-hoc)
**Target Maturity:** 3.5/4 (Level 3: Defined/Managed)

---

## Control Rating Scale

Each of the 93 Annex A controls is assigned one of the following ratings:

| Rating | Abbreviation | Definition |
|---|---|---|
| **Fully Implemented** | FI | Control is fully designed and operating effectively. Meets all ISO 27001:2022 requirements. |
| **Partially Implemented** | PI | Control exists but has gaps in design or operating effectiveness. Requires improvement. |
| **Not Implemented** | NI | Control is absent or not applied. Significant gap requiring development. |
| **Not Applicable** | NA | Control does not apply to the ISMS scope (with documented justification). |

**Assessment Results:**

| Rating | Count | Percentage |
|---|---|---|
| Fully Implemented (FI) | 35 | 38% |
| Partially Implemented (PI) | 32 | 34% |
| Not Implemented (NI) | 21 | 23% |
| Not Applicable (NA) | 5 | 5% |
| **Total** | **93** | **100%** |

---

## Risk Rating Methodology

Each finding is assigned a risk rating based on likelihood and impact:

| Factor | Scale | Description |
|---|---|---|
| **Likelihood (L)** | 1–5 | Probability of the risk materializing (1: Rare, 5: Almost Certain) |
| **Impact (I)** | 1–5 | Severity of consequence if the risk materializes (1: Insignificant, 5: Catastrophic) |

**Risk Score = Likelihood (L) × Impact (I)**

| Risk Level | Score Range | Action Required |
|---|---|---|
| **Critical** | 20–25 | Immediate remediation required. Executive-level attention. |
| **High** | 15–19 | Remediation required within 30–90 days. Senior management notification. |
| **Medium** | 10–14 | Remediation required within 90–180 days. Include in risk register. |
| **Low** | 5–9 | Accept or remediate during normal planning cycles. |

**Finding Severity Distribution:**

| Severity | Count |
|---|---|
| **Critical** | 5 |
| **High** | 14 |
| **Medium** | 18 |
| **Low** | 11 |
| **Total Findings** | **48** |

---

## Findings by Clause

| Clause | Domain | Findings |
|---|---|---|
| A.5 | Information Security Policies | 2 |
| A.6 | Organization of Information Security | 3 |
| A.7 | Human Resource Security | 3 |
| A.8 | Asset Management | 4 |
| A.9 | Access Control | 6 |
| A.10 | Cryptography | 2 |
| A.11 | Physical and Environmental Security | 2 |
| A.12 | Operations Security | 7 |
| A.13 | Communications Security | 3 |
| A.14 | System Acquisition, Development and Maintenance | 4 |
| A.15 | Supplier Relationships | 3 |
| A.16 | Incident Management | 3 |
| A.17 | Information Security Aspects of Business Continuity Management | 3 |
| A.18 | Compliance | 3 |
| | **Total** | **48** |
