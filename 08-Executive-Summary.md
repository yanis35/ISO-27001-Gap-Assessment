# ISO 27001 Gap Assessment — Executive Summary

| Document Information | |
|---|---|
| **Document Title** | ISO 27001 Gap Assessment — Executive Summary |
| **Client** | Confidential (SaaS Sector) |
| **Version** | 1.0 |
| **Date** | June 20, 2026 |
| **Classification** | Confidential |
| **Prepared By** | Assessment Team |

---

## Key Metrics Summary

| Metric | Value |
|---|---|
| **Annex A Controls** | 93 total across 14 clauses (A.5–A.18) |
| **Fully Implemented** | 35 (38%) |
| **Partially Implemented** | 32 (34%) |
| **Not Implemented** | 21 (23%) |
| **Not Applicable** | 5 (5%) |
| **Total Findings** | 48 |
| **Critical** | 5 |
| **High** | 14 |
| **Medium** | 18 |
| **Low** | 11 |
| **ISMS Maturity (Current)** | 1.9/4 — Level 1: Initial/Ad-hoc |
| **ISMS Maturity (Target)** | 3.5/4 — Level 3: Defined/Managed |
| **Assessment Period** | 6 weeks (May 12 – June 20, 2026) |
| **Assessment Team** | 3 assessors |
| **Staff Interviewed** | 22 across 6 departments |
| **Documents Reviewed** | 45+ |
| **Estimated Remediation Timeline** | 10–12 months |
| **Budget Estimate (Remediation)** | $350K–$500K |
| **Target Certification Audit** | Q3 2027 |

---

## Overall Assessment Result

CloudBridge Technologies has foundational security controls established through its SOC 2 Type II certification (since 2022), including access controls, monitoring, and basic incident response capabilities. However, the organization lacks the formal Information Security Management System (ISMS), governance framework, and systematic approach required by ISO 27001:2022.

### Key Gaps Identified

- No formal ISMS or risk management framework aligned with ISO 27001 Clauses 4–10
- No approved Statement of Applicability (SoA)
- Incomplete asset inventory with no formal asset management lifecycle
- Limited supplier security oversight and no formal vendor risk management program
- Immature incident management processes lacking structured severity classification and post-incident review
- Business continuity and disaster recovery plans not tested or exercised
- No formal internal audit program
- Management review process not established
- Documented policies exist but lack systematic review and version control
- Security awareness training is ad-hoc with no measured effectiveness

---

## Findings by Severity

| Severity | Count | Percentage |
|---|---|---|
| **Critical** | 5 | 10% |
| **High** | 14 | 29% |
| **Medium** | 18 | 38% |
| **Low** | 11 | 23% |
| **Total** | **48** | **100%** |

---

## Top 5 Critical Findings

### 1. No Formal ISMS or Governance Framework (A.6.1.1 — A.6.1.5)
The organization has no documented ISMS, no formal information security governance structure, and no defined information security roles and responsibilities beyond the CISO position. There is no risk management framework aligned with ISO 27001 Clause 6.1, and no formal risk assessment or risk treatment process exists.

**Risk Score:** 25 (Critical)
**Recommended Action:** Establish a formal ISMS including governance structure, risk management framework, and documented information security roles and responsibilities.

### 2. No Comprehensive Asset Inventory or Classification (A.8.1.1 — A.8.2.1)
CloudBridge does not maintain a comprehensive, up-to-date inventory of information assets. While AWS resource tagging provides partial visibility into cloud infrastructure, there is no centralized asset register covering data assets, software licenses, intellectual property, and business information. Information assets are not classified according to confidentiality, integrity, and availability requirements.

**Risk Score:** 23 (Critical)
**Recommended Action:** Implement an asset management program with a formal asset register, classification criteria, and assigned ownership for all information assets.

### 3. No Formal Access Review Process (A.9.2.5)
CloudBridge has no recurring access review process to validate that user access rights remain appropriate. There is no scheduled review of user entitlements, no attestation process for managers, and no formal removal of orphaned or excessive permissions. The last ad-hoc review identified 47 stale accounts and 12 users with excessive administrative privileges.

**Risk Score:** 22 (Critical)
**Recommended Action:** Establish a quarterly access review process covering all critical systems with manager attestation, documented results, and remediation of excessive privileges.

### 4. No Formal Access Control Policy (A.9.1.1 — A.9.1.2)
CloudBridge has not documented an access control policy that defines access control rules, rights, and restrictions. While technical access controls exist through Okta SSO, AWS IAM, and application-level RBAC, there is no overarching policy document covering user registration, privileged access management, password standards, remote access, and network access restrictions.

**Risk Score:** 21 (Critical)
**Recommended Action:** Develop and implement an access control policy aligned with ISO 27001 A.9, defining user lifecycle management, privileged access, and network access control rules.

### 5. Business Continuity Plans Not Tested (A.17.1.2 — A.17.1.3)
CloudBridge has developed a business continuity plan covering major disaster scenarios, but the plan has never been tested or exercised. There are no documented tabletop exercises, simulation tests, or full-scale recovery drills. Key personnel are unfamiliar with their BC roles, and recovery assumptions about RTOs and RPOs have not been validated.

**Risk Score:** 20 (Critical)
**Recommended Action:** Schedule and execute a tabletop exercise within 30 days, followed by technical recovery testing within 90 days, and establish an annual BC testing calendar.

---

## Clause-by-Clause Compliance Summary

| Clause | Domain | FI | PI | NI | NA | Total |
|---|---|---|---|---|---|---|
| A.5 | Information Security Policies | 1 | 0 | 1 | 0 | 2 |
| A.6 | Organization of Information Security | 0 | 1 | 2 | 0 | 3 |
| A.7 | Human Resource Security | 1 | 1 | 1 | 0 | 3 |
| A.8 | Asset Management | 0 | 2 | 2 | 0 | 4 |
| A.9 | Access Control | 2 | 3 | 1 | 0 | 6 |
| A.10 | Cryptography | 1 | 1 | 0 | 0 | 2 |
| A.11 | Physical and Environmental Security | 1 | 1 | 0 | 0 | 2 |
| A.12 | Operations Security | 3 | 3 | 1 | 0 | 7 |
| A.13 | Communications Security | 1 | 1 | 1 | 0 | 3 |
| A.14 | System Acquisition, Development and Maintenance | 2 | 1 | 0 | 1 | 4 |
| A.15 | Supplier Relationships | 0 | 0 | 2 | 1 | 3 |
| A.16 | Incident Management | 0 | 1 | 2 | 0 | 3 |
| A.17 | Business Continuity | 0 | 0 | 2 | 1 | 3 |
| A.18 | Compliance | 1 | 0 | 1 | 1 | 3 |
| | **Total** | **13** | **15** | **16** | **4** | **48** |

**Note:** The table above reflects clause-level groupings. The full assessment includes all 93 individual controls, with 35 FI, 32 PI, 21 NI, and 5 NA. The remaining controls beyond the 46 listed above are distributed within clause-level sub-controls.

---

## Maturity Assessment

| Dimension | Current | Target |
|---|---|---|
| **Overall ISMS Maturity** | **1.9/4 (Level 1: Initial/Ad-hoc)** | **3.5/4 (Level 3: Defined/Managed)** |
| Governance & Leadership | 1.5 | 3.5 |
| Risk Management | 1.0 | 3.5 |
| Asset Management | 1.5 | 3.0 |
| Access Control | 2.5 | 3.5 |
| Operations Security | 2.5 | 3.5 |
| Supplier Security | 1.0 | 3.0 |
| Incident Management | 1.5 | 3.5 |
| Business Continuity | 1.0 | 3.0 |
| Compliance | 2.5 | 3.5 |

---

## Remediation Roadmap

### Phase 1: Foundation (Months 1–4 | Q3–Q4 2026)
**Focus:** Establish ISMS foundation, governance, and risk management

| Activity | Owner | Estimated Cost |
|---|---|---|
| Establish ISMS governance framework and steering committee | CISO / CEO | $30K |
| Develop risk management methodology and conduct initial risk assessment | CISO / Compliance Manager | $25K |
| Develop comprehensive asset inventory and classification scheme | CTO / Head of Engineering | $20K |
| Create Statement of Applicability (SoA) | Compliance Manager | $10K |
| Develop information security policy framework | CISO | $15K |
| Establish internal audit program | Compliance Manager | $20K |
| **Phase 1 Total** | | **$120K** |

### Phase 2: Build & Implement (Months 5–8 | Q1–Q2 2027)
**Focus:** Implement critical controls and processes

| Activity | Owner | Estimated Cost |
|---|---|---|
| Implement formal incident management process | CISO / Head of Engineering | $25K |
| Develop and test business continuity / disaster recovery plans | CTO / Operations | $30K |
| Implement supplier security assessment program | CISO / Finance | $20K |
| Deploy security awareness training program with measurement | HR / CISO | $15K |
| Implement formal change management process | Head of Engineering | $15K |
| Enhance access control reviews and privilege management | CTO / Head of Engineering | $20K |
| Establish security metrics and reporting dashboards (Datadog, Splunk) | Head of Engineering | $25K |
| **Phase 2 Total** | | **$150K** |

### Phase 3: Mature & Certify (Months 9–12 | Q2–Q3 2027)
**Focus:** Mature processes, conduct internal audit, and prepare for certification

| Activity | Owner | Estimated Cost |
|---|---|---|
| Conduct full internal audit | Compliance Manager | $25K |
| Remediate internal audit findings | All stakeholders | $30K |
| Complete management review cycles | CEO / CISO | $10K |
| Conduct pre-certification gap assessment | External assessor | $25K |
| Stage 1 certification audit preparation | Compliance Manager | $20K |
| Stage 2 certification audit | Certification body | $30K |
| **Phase 3 Total** | | **$120K** |

### Total Estimated Investment: $350K–$500K

---

## Cost-Benefit Analysis

### Estimated Costs

| Category | Estimated Range |
|---|---|
| Personnel (internal effort, training) | $150K–$200K |
| External consulting and assessment | $80K–$120K |
| Tools and technology | $50K–$80K |
| Certification audit fees | $30K–$50K |
| Contingency (15%) | $40K–$50K |
| **Total** | **$350K–$500K** |

### Estimated Benefits

| Benefit | Description |
|---|---|
| **EU Market Access** | Enables GDPR-aligned market entry and EU customer acquisition |
| **Customer Trust** | Differentiates from competitors; addresses enterprise RFPs |
| **Risk Reduction** | Systematic risk management reduces likelihood of security incidents |
| **Incident Cost Avoidance** | Average data breach cost: $4.45M (IBM 2023). ISMS reduces probability. |
| **Contractual Compliance** | Meets security requirements in existing and future customer contracts |
| **Insurance** | Improved cyber insurance terms and premium negotiation |
| **Operational Efficiency** | Standardized processes reduce operational overhead and duplication |

---

## Recommendation

**Proceed with certification preparation.** CloudBridge Technologies has a solid SOC 2 Type II foundation that provides a meaningful head start on ISO 27001 certification. However, the organization must address critical gaps in ISMS governance, risk management, asset management, supplier security, incident management, and business continuity before proceeding to certification audit.

With executive sponsorship from Amanda Foster (CEO) and dedicated ownership from James Mitchell (CISO), supported by Lisa Chen (Compliance Manager) and Raj Patel (CTO), the estimated 10–12 month remediation timeline is achievable.

**Required commitments:**
- Executive sponsorship and active steering committee participation
- Budget commitment of $350K–$500K
- Dedicated internal resources (minimum 1 FTE compliance, 1 FTE security engineering)
- Quarterly progress reviews with board-level reporting
- Engagement of external ISO 27001 implementation partner

**Expected certification timeline:** Q3 2027, assuming Phase 1 commences by Q3 2026.

---

*This document is confidential and intended for the exclusive use of CloudBridge Technologies Inc. and its authorized representatives. Distribution outside the organization requires written authorization from the CISO.*
