# Third-Party Risk Assessment & Vendor Due Diligence

## Overview
A simulated pre-onboarding Third-Party Risk Management (TPRM) assessment for a fictional Indian financial services organization, Aster Financial Services Ltd., and its proposed outsourced payroll-processing vendor, PayBridge Solutions Pvt. Ltd. (VND-001).

The project evaluates cybersecurity, operational, privacy and compliance risks through vendor profiling, evidence-based due diligence, control assessment and risk treatment. The vendor operates on-premises infrastructure; Aster retains payment authorization.

## Assessment workflow

1. Define the vendor relationship, restricted data access and assessment scope.
2. Classify vendor criticality using five factors.
3. Set likelihood and impact criteria and risk appetite.
4. Review a 16-question security questionnaire and 12 simulated evidence items.
5. Evaluate control design and operating effectiveness across eight control objectives.
6. Calculate inherent and residual risk for ten scenarios using likelihood × impact.
7. Document four remediation findings, accountable owners, deadlines and required closure evidence.
8. Recommend an onboarding decision based on residual risk and unresolved blockers.

## Framework references

- ISO/IEC 27001:2022 (selected Annex A controls)
- NIST Cybersecurity Framework (CSF) 2.0 (selected categories)
- SOC 2 (illustrative assurance review)
- Digital Personal Data Protection Act (DPDPA), 2023 (indicative privacy topics)

## Assessment results

| Measure | Result |
| --- | --- |
| Vendor criticality | Tier 2 – High (19/25) |
| Risk scenarios | 10 |
| Inherent risk | 4 critical, 6 high |
| Residual risk | 1 critical, 7 high, 2 medium, 0 low |
| Open remediation findings | 4 |
| Onboarding recommendation | Hold – remediation required |

R02 remains High (15) because encryption does not prevent valid-account misuse; R09 remains High (12) because the subcontracting clause is unsigned.

Major findings: privileged MFA and access review gaps; missing contractual incident notification deadline; insufficient disaster recovery testing evidence; and retention, deletion and supplier assurance gaps.

## Repository structure

- [Vendor risk assessment workbook](Assessment/Vendor_Risk_Assessment_Revised.xlsx) — seven worksheets with scoring formulas, evidence, controls, risks and remediation.
- [Final assessment report](Reports/Vendor_Assessment_Report_Revised.pdf) — executive summary, methodology, results, remediation and recommendation.

## Tools
Microsoft Excel and Word. No code, cloud infrastructure, dashboard, KRI or continuous monitoring is required.

## Limitations
All organizations, responses, evidence excerpts, scores and findings are fictional and created for educational purposes. Framework mappings are indicative, and the thresholds are project-specific. This is not a real audit, compliance certification, legal opinion or approved risk acceptance. The recommended next step is to verify remediation, reassess residual risks and obtain risk-owner approval before onboarding.
