# ISO 27001 Gap Assessment — CloudBridge Technologies Inc.

**Client:** Confidential (SaaS Sector)
**Author:** Yanis Deriche, Security Consultant
**Document Version:** 1.0
**Assessment Period:** May 12 – June 20, 2026
**Classification:** Confidential

---

## Executive Summary

CloudBridge Technologies Inc. is a SaaS supply chain visibility platform founded in 2019 and headquartered in Atlanta, GA. With 250 employees, $35M ARR, and 500+ enterprise customers including 3 Fortune 500 companies, CloudBridge processes over 2 million transactions daily. The company currently holds SOC 2 Type II certification (since 2022) and is pursuing ISO 27001 certification to support EU market expansion, meet GDPR compliance obligations, respond to customer demand, and achieve competitive differentiation.

This gap assessment was conducted over 6 weeks (May 12 – June 20, 2026) by a team of 3 assessors. The assessment evaluated all 93 Annex A controls across 14 clauses (A.5–A.18), reviewed 45+ documents, and interviewed 22 staff members across 6 departments.

---

## Key Assessment Metrics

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
| **Staff Interviewed** | 22 across 6 departments |
| **Documents Reviewed** | 45+ |
| **Estimated Remediation Timeline** | 10–12 months |
| **Budget Estimate (Remediation)** | $350K–$500K |
| **Target Certification Audit** | Q3 2027 |

### Findings by Clause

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

---

## Repository Structure

```
ISO-27001-Gap-Assessment/
├── README.md                              # Project overview and executive summary
│
├── 01-Company-Profile.md                  # Company background, organizational context, ISMS scope
├── 02-Gap-Assessment-Methodology.md       # Assessment approach, phases, rating criteria
├── 03-Controls-Assessment.md              # Annex A control-by-control assessment results
├── 04-Findings-Register.md                # Detailed finding descriptions and remediation guidance
├── 05-Risk-Assessment-and-Treatment.md    # Risk treatment priorities and ownership
├── 06-Statement-of-Applicability.md       # SoA with justification for each control
├── 07-Remediation-Plan.md                 # Phased remediation timeline and milestones
├── 08-Executive-Summary.md                # Board-level summary for leadership decision-making
├── 09-Project-Planning-Document.md        # Engagement plan, RASCI, timeline, risk register
├── 10-ISMS-Scope-Definition.md            # ISMS boundaries, inclusions, exclusions
├── 11-System-Boundary-Document.md         # System architecture, trust boundaries, user paths
├── 12-Asset-Inventory.md                  # Complete asset register with classifications
├── 13-Data-Flow-Diagram.md                # Data flow narratives and trust analysis
├── 14-Applicable-Requirements.md          # Control applicability and assessment criteria
├── 15-Evidence-Collection-Plan.md         # Evidence mapping with control cross-references
├── 16-Audit-Checklist.md                  # Field testing procedures for all controls
├── 17-Interview-Questions.md              # Role-specific question banks and walkthroughs
└── 18-Technical-Verification-Plan.md      # 45+ technical verification procedures
```

---

## Key Dates

| Activity | Date |
|---|---|
| Assessment Start | May 12, 2026 |
| Assessment End | June 20, 2026 |
| Risk Treatment Plan Approval | Q3 2026 |
| Remediation Phase 1 | Q3–Q4 2026 |
| Remediation Phase 2 | Q1–Q2 2027 |
| Remediation Phase 3 | Q2–Q3 2027 |
| Target Certification Audit | Q3 2027 |

---

## Tools & Technologies in Scope

| Category | Technologies |
|---|---|
| **Cloud Infrastructure** | AWS (multi-account, ECS/EKS, RDS PostgreSQL, ElastiCache Redis) |
| **Backend** | Python/Django |
| **Frontend** | React |
| **CI/CD** | GitHub Actions |
| **Monitoring** | Datadog |
| **Identity & Access** | Okta SSO |
| **SIEM** | Splunk |
| **Current Certifications** | SOC 2 Type II (since 2022) |

---

## Assessment Team

- 3 assessors
- 22 staff interviewed across Engineering, Product, Sales, Operations, Finance, and HR

---

## Timeline Visualization

```
Phase                    Q3 2026    Q4 2026    Q1 2027    Q2 2027    Q3 2027
──────────────────────  ─────────  ─────────  ─────────  ─────────  ─────────
Planning & Scoping       [====]
Document Review          [==========]
Control Testing                    [================]
Gap Analysis & Reporting           [==========]
Remediation Phase 1                [==================]
Remediation Phase 2                           [==================]
Remediation Phase 3                                      [==========]
Certification Audit                                             [====]
```
