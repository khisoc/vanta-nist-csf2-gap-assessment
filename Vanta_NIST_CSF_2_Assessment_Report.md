# External NIST CSF 2.0 Cybersecurity Gap Assessment
## Vanta, Inc. — Illustrative Assessment

**Prepared:** December 11, 2026  
**Assessment type:** External, illustrative maturity assessment  
**Framework:** NIST Cybersecurity Framework (CSF) 2.0  
**Functions assessed:** Govern (GV), Identify (ID), Protect (PR)  
**Prepared by:** Mekhi A Bentley

---

## 1. Executive Summary

This report presents an external, illustrative assessment of Vanta, Inc.’s cybersecurity maturity using selected outcomes from NIST CSF 2.0. It evaluates the Govern, Identify, and Protect functions using information recorded in the accompanying assessment workbook. The assessment is based on publicly described controls and commitments, together with clearly identified assumptions where internal evidence was not available. It is not an audit, certification opinion, penetration test, or confirmation that Vanta’s internal controls operate effectively.

The workbook’s overall category-based average is approximately **2.93 out of 4**, between **Repeatable (2)** and **Defined (3)** and close to Defined. The average target is approximately **3.81**, indicating that the assessment generally expects documented, measured, and continually improved controls. The strongest areas are policy, oversight, and technology infrastructure resilience. The most notable weaknesses are in selected risk-management practices, asset and supplier-service inventories, and platform controls. Two subcategories have a high-priority gap of 3: **GV.RM-07** (strategic cybersecurity opportunities) and **PR.PS-05** (preventing unauthorized software installation and execution).

Three recommendations should guide remediation:

1. **Formalize enterprise cybersecurity risk governance.** Establish and communicate risk appetite and tolerance, standardize risk scoring and documentation, and include positive/strategic cybersecurity opportunities in risk discussions.
2. **Improve asset and supply-chain visibility.** Maintain validated inventories of network/data flows and supplier-provided services, and strengthen documented threat-intelligence and acquisition-integrity processes.
3. **Strengthen platform and data protections.** Define and evidence controls that prevent unauthorized software, assess software maintenance and retirement, and protect data while it is being processed.

The results indicate a reasonably mature publicly evidenced security program, but the assessment also identifies material visibility gaps. Because the exercise relies on external information, a low score can mean either that a control is weak or that the control could not be substantiated from the sources reviewed. Internal validation is required before treating these findings as confirmed control deficiencies.

## 2. Scope, Methodology, and Assumptions

### Scope

The assessment uses NIST CSF 2.0 and covers the following functions and categories represented in the workbook:

- **Govern (GV):** Organizational Context, Risk Management Strategy, Roles/Responsibilities/Authorities, Policy, Oversight, and Cybersecurity Supply Chain Risk Management.
- **Identify (ID):** Asset Management, Risk Assessment, and Improvement.
- **Protect (PR):** Identity Management/Authentication/Access Control, Awareness and Training, Data Security, Platform Security, and Technology Infrastructure Resilience.

The **Detect, Respond, and Recover** functions were not assessed in this phase and should be considered for a future assessment. Incident-response and continuity evidence mentioned in the workbook is considered only where it supports a scored Govern, Identify, or Protect outcome; it is not a substitute for a full assessment of those omitted functions.

### Scoring method

Each scored subcategory receives a current maturity score and a target maturity score on the workbook’s 0–4 scale:

| Score | Level | Definition |
|---:|---|---|
| 0 | Not Performed | No process exists, formally or informally. |
| 1 | Ad Hoc | Activity is informal, inconsistent, and dependent on individual initiative. |
| 2 | Repeatable | Activity is performed consistently but is not formally documented or approved as policy. |
| 3 | Defined | Activity is documented, management-approved, communicated, and standardized. |
| 4 | Managed / Optimized | Activity is defined and actively measured, monitored, and improved. |

The gap is calculated as **Target Maturity minus Current Maturity**. Priority follows the workbook’s guidance: a gap of 3 or more is High, a gap of 2 is Medium, and a gap of 1 or less is Low. Scores and averages in this report are calculated from the entries in the workbook. The workbook Summary tab averages category-level results to produce its overall figure; function-level figures below are the unweighted average of the category averages within each function.

### Important limitations and assumptions

This is an **external, illustrative assessment**, not an internal audit. The assessor did not have access to Vanta’s internal policies, risk register, system configurations, control testing records, interviews, or operating evidence. The notes in the workbook distinguish publicly described practices from inference and unavailable evidence. In particular, absence of public evidence must not be interpreted as proof that a control does not exist.

The workbook contains two incomplete scoring entries: **ID.RA-10** has no current or target score, and **PR.DS-11** has a current score but no target score. These entries are excluded from gap/priority counts where a complete pair is required. Complete these entries and recalculate the workbook before treating the totals as final. Some evidence descriptions also rely on self-reported security documentation or assumptions about common audited-SaaS practices; these should be validated against primary documents and internal evidence.

## 3. Organizational Context

Vanta is described in the workbook as a compliance automation and governance, risk, and compliance (GRC) software-as-a-service provider, founded in 2018 and headquartered in San Francisco. The workbook’s report outline describes a business serving more than 12,000 customers across SOC 2, ISO 27001, HIPAA, PCI, GDPR, and other compliance frameworks. These company-profile figures and descriptions are carried forward from the supplied workbook and should be checked against current company-published material before external publication.

Vanta’s business model creates a meaningful cybersecurity risk profile. Its platform supports customers’ compliance and security workflows and may process sensitive compliance evidence and integration credentials. The workbook also highlights a broad integration ecosystem (described as 400+ third-party integrations). Accordingly, the security of identity and access management, customer-data handling, supplier relationships, cloud infrastructure, and integration pathways is particularly important.

This context supports the workbook’s generally high target maturity levels, especially for supply-chain risk management (GV.SC), identity and access management (PR.AA), and data security (PR.DS). It also supports prioritizing demonstrable governance over third parties, least-privilege access, and protection of customer information. The assessment does not independently verify the scale of the customer base, integration count, or the sensitivity and extent of data processed.

## 4. Current-State Findings by Function

### 4.1 Govern (GV)

**Category-average maturity: 3.06 / 4**  
**Category-average target: 3.90 / 4**

Govern is the strongest function by the workbook’s category-average method. Publicly described evidence supports a documented information-security program, defined roles, written policies, periodic program reviews, and a supplier-risk process. The workbook records particularly strong results in Policy (GV.PO), Oversight (GV.OV), and Organizational Context (GV.OC).

The primary weakness is the Risk Management Strategy category, which averages approximately **2.14**. In particular, the workbook assigns a score of 0 to GV.RM-07 because it found no public evidence that strategic or positive cybersecurity opportunities are formally characterized and included in risk discussions. GV.RM-02 and GV.RM-06 also have medium gaps because public materials do not establish a formal risk-appetite/tolerance statement or a fully standardized method for calculating, documenting, categorizing, and prioritizing risk. These are evidence gaps in this external review and should be validated internally.

### 4.2 Identify (ID)

**Category-average maturity: 2.89 / 4**  
**Category-average target: 3.78 / 4**

Identify shows evidence of recurring risk assessment, vulnerability-related activity, supplier assessment, and improvement processes. Risk Assessment is the strongest Identify category, averaging approximately **3.14**, while Improvement averages **3.25**. Asset Management is the weakest category, averaging approximately **2.29**.

The workbook identifies medium gaps in maintaining representations of authorized network communications and data flows (ID.AM-03), inventories of supplier-provided services (ID.AM-04), receiving threat intelligence from information-sharing sources (ID.RA-02), and assessing the authenticity and integrity of hardware and software before acquisition and use (ID.RA-09). The workbook does not contain a complete score for ID.RA-10, even though its notes describe formal third-party security assessments before onboarding and at regular intervals. That score should be completed based on the same evidence standard used for other subcategories.

### 4.3 Protect (PR)

**Category-average maturity: 2.87 / 4**  
**Category-average target: 3.73 / 4**

Protect shows a broad set of described safeguards, including MFA and SSO, role-based access controls, encryption at rest and in transit, security training, production change management, secure development practices, backups, and cloud resilience measures. Technology Infrastructure Resilience is the strongest category, averaging **3.50**. Identity/Access, Awareness/Training, and Platform Security each average approximately **2.67**, while Data Security averages **3.00**.

The most significant finding is PR.PS-05, scored 0 against a target of 3, because the workbook did not identify public evidence demonstrating prevention of unauthorized software installation and execution. Other medium gaps relate to protection of data in use (PR.DS-10) and risk-based maintenance, replacement, and removal of software (PR.PS-02). PR.DS-11 has a current score of 4 but no target score, so its gap and priority are not calculated.

## 5. Detailed Gap Register

The accompanying workbook, `assessment/Vanta_Assessment_Workbook.xlsx`, is the detailed scoring register. It contains the subcategory outcome statements, current and target scores, formula-driven gaps and priorities, and notes/evidence/assumptions. The Summary tab provides category-level averages and high-priority counts.

### Highest-priority findings

| Subcategory | Current → Target | Gap | Priority | Assessment observation |
|---|---:|---:|---|---|
| GV.RM-07 — Strategic opportunities | 0 → 3 | 3 | High | No public evidence was identified that positive/strategic cybersecurity opportunities are formally assessed and included in organizational risk discussions. |
| PR.PS-05 — Unauthorized software | 0 → 3 | 3 | High | The workbook did not identify evidence of controls that prevent unauthorized software installation and execution. |

### Medium-priority findings

| Subcategory | Current → Target | Gap | Assessment observation |
|---|---:|---:|---|
| GV.RM-02 — Risk appetite/tolerance | 2 → 4 | 2 | Risk-based remediation is described, but a formal enterprise risk appetite and tolerance statement was not identified. |
| GV.RM-06 — Standardized risk method | 2 → 4 | 2 | Risk assessments are described; the standardized calculation, categorization, documentation, and prioritization method is not publicly disclosed. |
| ID.AM-03 — Network/data-flow representations | 2 → 4 | 2 | Network controls and change notices are described, but maintained network communication and data-flow representations are not clearly evidenced. |
| ID.AM-04 — Supplier service inventory | 2 → 4 | 2 | Supplier risk management is described, but a complete inventory of services supplied by third parties was not verified. |
| ID.RA-02 — Threat intelligence | 2 → 4 | 2 | Vulnerability notification services are mentioned; broader intelligence-sharing forum participation is not established. |
| ID.RA-09 — Acquisition integrity | 2 → 4 | 2 | Pre-acquisition authenticity and integrity checks for hardware and software were not identified. |
| PR.DS-10 — Data in use | 2 → 4 | 2 | Encryption at rest/in transit and logical separation are described; protections for data during processing are not described. |
| PR.PS-02 — Software lifecycle | 2 → 4 | 2 | Change management is described, but risk-based software maintenance, replacement, and removal are not fully evidenced. |

The workbook classifies all other completely scored subcategories as Low priority (gap 0 or 1). A low priority does not mean that no improvement is possible; it means the recorded gap is smaller under the workbook’s prioritization rule.

## 6. Prioritized Roadmap

The roadmap below translates the workbook’s High and Medium findings into practical work packages. Timing is indicative and should be confirmed by Vanta’s control owners after internal validation.

### Quick Wins (0–3 months)

1. **Validate and close the two High findings.**
   - Confirm whether formal processes already exist for identifying and discussing positive cybersecurity opportunities (GV.RM-07); if so, document the process, owners, cadence, and evidence.
   - Determine whether endpoint/application allowlisting, privileged installation controls, software restriction policies, or equivalent safeguards prevent unauthorized software (PR.PS-05). Document coverage, exceptions, monitoring, and testing.
2. **Complete the assessment workbook.**
   - Assign and document current/target scores for ID.RA-10 and a target score for PR.DS-11.
   - Recalculate the Summary tab and retain a dated version of the completed register.
3. **Validate the medium findings with control owners.**
   - Distinguish controls that exist but are not publicly documented from controls that genuinely need implementation.

### Near-Term (3–6 months)

1. **Formalize risk governance.**
   - Approve and communicate enterprise cybersecurity risk appetite and tolerance (GV.RM-02).
   - Establish a consistent risk methodology with defined likelihood/impact criteria, categorization, ownership, treatment decisions, escalation thresholds, and reporting (GV.RM-06).
2. **Improve asset and supplier visibility.**
   - Maintain current network communication and data-flow diagrams, with ownership and change triggers (ID.AM-03).
   - Maintain an inventory of supplier-provided services and map each service to business processes, data access, and criticality (ID.AM-04).
3. **Strengthen threat and acquisition assurance.**
   - Define sources, intake, triage, and use of threat intelligence (ID.RA-02).
   - Require documented authenticity and integrity checks for hardware and software before procurement/use (ID.RA-09).

### Strategic (6–12 months)

1. **Demonstrate data-in-use protection.**
   - Identify sensitive processing paths and document applicable safeguards, such as isolation, access restrictions, secure memory handling, and monitoring, as appropriate to the architecture (PR.DS-10).
2. **Strengthen software lifecycle governance.**
   - Define risk-based patching, supportability, replacement, and retirement criteria, with exception handling and evidence (PR.PS-02).
3. **Measure and improve control effectiveness.**
   - Establish metrics for control coverage, exceptions, remediation timeliness, and recurring findings; review outcomes with accountable leaders and feed lessons into the risk program.

## 7. Conclusion

Based on the supplied workbook, Vanta’s publicly described cybersecurity practices indicate an overall maturity close to the **Defined** level, with an overall category-based average of approximately **2.93/4**. Governance, oversight, policy, and infrastructure resilience are comparatively strong. The most important opportunities are to make enterprise risk governance more explicit, improve asset and supplier-service visibility, and provide evidence of preventive platform controls and protection of data in use. The findings should be treated as hypotheses for validation rather than confirmed deficiencies because this was an external, illustrative assessment. Completing the two missing scoring entries and validating the priority findings with internal control owners are necessary next steps.

## Appendix A — Assessment Workbook

See [`assessment/Vanta_Assessment_Workbook.xlsx`](../assessment/Vanta_Assessment_Workbook.xlsx) for the full Govern, Identify, Protect scoring register, maturity scale, guidance, and summary calculations.

## Appendix B — Source and Evidence Note

This report was drafted from the supplied workbook, including its **How To Use**, **Maturity Scale**, **Govern (GV)**, **Identify (ID)**, **Protect (PR)**, **Summary**, and **Report Outline** tabs. The workbook references Vanta’s Trust Center, Information Security Addendum, DPA, FedRAMP certification package overview, security policies, and public blog material, but it does not provide a complete bibliography with URLs or copies of all referenced evidence. Before publishing this report as a factual external assessment, add direct source URLs, access dates, and document/version references for each material claim.
