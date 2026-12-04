# Halcyra Health Group – Integrated Compliance Programme

This project presents an Integrated Governance, Risk, and Compliance (GRC) Programme for Halcyra Health Group, a digital healthcare organization. It focuses on aligning information security, regulatory, and contractual requirements across ISO 27001, NIST CSF 2.0, PCI DSS, SOC 2, HIPAA, and GDPR through a unified Information Security Management System (ISMS).

## Table of Contents

- Project Overview
- Network Topology
- Tools and Technologies
- Configuration Steps
- Results and Findings
- Author

## Project Overview

The purpose of this project is to assess and strengthen Halcyra Health Group's information security and regulatory compliance environment by developing an integrated compliance programme.

The project identifies five major compliance gaps and proposes a unified approach to addressing them while reducing duplicated controls, improving risk management, and supporting regulatory compliance.

**Key objectives:**

- Establish a unified Information Security Management System (ISMS).
- Align multiple regulatory and industry frameworks under one GRC programme.
- Identify compliance gaps and prioritize remediation activities.
- Develop a unified control matrix and ISO 27001 Statement of Applicability (SoA).
- Strengthen access management through multi-factor authentication (MFA).
- Improve third-party risk management through signed Business Associate Agreements (BAAs).
- Strengthen payment security and vulnerability management.
- Establish measurable compliance metrics and continuous improvement processes.

**Frameworks covered:**

- ISO/IEC 27001
- NIST Cybersecurity Framework (CSF) 2.0
- NIST SP 800-53
- PCI DSS
- HIPAA
- GDPR
- SOC 2
- PIPEDA

## Network Topology

The project examines Halcyra Health Group's digital healthcare infrastructure, including its patient consultation application, clinic-management SaaS platform, payment processing environment, employee HR system, cloud infrastructure, and third-party service providers.

**Infrastructure and data locations:**

- **AWS Frankfurt (Germany):** Hosts EU patients' health and contact information through the patient application and clinic-management SaaS platform.
- **AWS Virginia (United States):** Hosts US patients' records for US healthcare clinics.
- **Patient Application:** Supports patient accounts, appointment bookings, online consultations, and payment processing.
- **Clinic-Management SaaS Platform:** Supports healthcare providers with patient record management and healthcare administration.
- **HR System:** Stores and processes employee information across Amsterdam, Boston, and Toronto.
- **Third-Party Video Provider:** Supports online patient consultations.
- **Payment Processing Environment:** Handles patient payment transactions and associated cardholder data.

**Geographical locations:**

- Amsterdam, Netherlands – Headquarters.
- Boston, United States – Office and US operations.
- Toronto, Canada – Office and Canadian operations.

**Regulatory considerations:**

- GDPR applies to relevant EU patient and employee information.
- HIPAA applies to applicable US healthcare information and business associate activities.
- PCI DSS applies to the payment card environment.
- PIPEDA applies to relevant Canadian personal information.
- ISO 27001 and SOC 2 provide information security and assurance requirements across the organization.

*Note: The source document does not specify individual network devices, IP addresses, subnet configurations, VLANs, or firewall rules. The topology therefore represents the documented logical infrastructure rather than a detailed network configuration.*

## Tools and Technologies

**Frameworks and compliance standards:**

- ISO/IEC 27001 – Information Security Management System.
- NIST CSF 2.0 – Cybersecurity risk management.
- NIST SP 800-53 – Security and privacy controls.
- PCI DSS – Payment card security.
- HIPAA – Healthcare information protection.
- GDPR – European data protection.
- SOC 2 – Security controls and assurance.
- PIPEDA – Canadian personal information protection.

**Technologies and security controls:**

- Amazon Web Services (AWS) Frankfurt and Virginia.
- Multi-factor authentication (MFA).
- Encryption at rest and in transit.
- Role-Based Access Control (RBAC).
- Vulnerability assessments and penetration testing.
- Security monitoring and audit logging.
- Secure payment processing.
- Data retention and disposal controls.
- Incident response procedures.
- Secure backups and disaster recovery planning.

**GRC documentation and deliverables:**

- Unified Control Matrix.
- Statement of Applicability (SoA).
- NIST CSF Current and Target Profiles.
- Data Protection Impact Assessment (DPIA).
- Record of Processing Activities (RoPA).
- Business Associate Agreements (BAAs).
- Data Processing Agreements (DPAs).
- PCI DSS scope documentation.
- Integrated compliance policies.
- Compliance metrics and implementation roadmap.

## Configuration Steps

1. **Assess the Existing Compliance Environment**
   - Reviewed Halcyra Health Group's existing information security practices.
   - Identified applicable legal, contractual, and voluntary frameworks.
   - Examined patient, employee, and payment data processing activities.
   - Identified the organization's existing security controls and compliance gaps.

2. **Map Data to Regulatory Requirements**
   - Identified where patient, employee, and payment information is stored.
   - Mapped data processing activities to GDPR, HIPAA, PCI DSS, PIPEDA, ISO 27001, and SOC 2.
   - Determined Halcyra's relevant controller, processor, merchant, and business associate responsibilities.

3. **Establish the ISMS Scope and Governance Structure**
   - Defined an organization-wide ISMS scope covering applications, systems, infrastructure, employees, and third-party services.
   - Identified interested parties and their security requirements.
   - Assigned responsibilities to the GRC Lead, Information Security Officer, Data Protection Officer, Internal Auditor, and Executive Sponsor.
   - Aligned governance activities with ISO 27001 Clauses 4.3 and 5.3.

4. **Develop the Compliance Applicability Matrix**
   - Evaluated the applicability of ISO 27001, NIST CSF, NIST SP 800-53, PCI DSS, HIPAA, GDPR, and SOC 2.
   - Documented the justification for each applicable framework.
   - Identified supporting evidence required to demonstrate compliance.

5. **Conduct Gap Analysis and Prioritize Remediation**
   - Identified five major compliance gaps:
     - MFA was available only to engineers.
     - No signed BAAs with US hospitals.
     - Vulnerability assessments were conducted annually.
     - The organization operated four separate compliance programmes.
     - No evidence of secured payment processing or cardholder data protection.
   - Mapped each gap to relevant framework requirements.
   - Prioritized remediation based on risk reduction, regulatory obligations, and business impact.

6. **Develop the Unified Control Matrix and Statement of Applicability**
   - Mapped individual security controls against ISO 27001, NIST CSF 2.0, NIST SP 800-53, PCI DSS, HIPAA, GDPR, and SOC 2.
   - Identified common controls that could satisfy multiple frameworks.
   - Developed an ISO 27001 Annex A applicability extract.
   - Documented control justifications and implementation status.

7. **Develop Regulatory Overlay Plans**
   - Prepared PCI DSS scope considerations for patient payment processing.
   - Identified HIPAA safeguards and BAA requirements.
   - Documented GDPR processing activities, lawful basis considerations, data categories, recipients, transfers, and retention requirements.
   - Assessed the need for Data Protection Impact Assessments (DPIAs).

8. **Establish Integrated Security Policies**
   - Developed a small set of multi-framework policies to reduce duplication and improve consistency.
   - Addressed information security governance, access control, third-party risk management, vulnerability testing, and data protection.
   - Assigned policy ownership and mapped policy requirements to relevant frameworks.

9. **Develop the 12-Month Implementation Roadmap**

   - **Phase 1 – Months 1–3: Governance and ISMS**
     - Establish governance structures.
     - Define the ISMS scope.
     - Document regulatory obligations.
     - Complete the compliance gap assessment.

   - **Phase 2 – Months 4–6: Control Implementation and Regulatory Compliance**
     - Implement vulnerability management and remediation processes.
     - Develop PCI DSS scope documentation.
     - Review and execute relevant BAAs.
     - Conduct HIPAA and GDPR assessments.

   - **Phase 3 – Months 7–9: Testing and Assurance**
     - Test implemented security controls.
     - Conduct internal audits.
     - Prepare for ISO 27001 audit activities.
     - Perform SOC assessments and management reviews.

   - **Phase 4 – Months 10–12: Continual Improvement**
     - Progress SOC 2 examination activities.
     - Report programme performance to the Board.
     - Address outstanding remediation activities.
     - Review compliance performance and improvement opportunities.

10. **Establish Compliance Metrics and Continuous Improvement**
    - Defined measurable targets for the unified ISMS scope.
    - Established MFA coverage targets for employees and privileged accounts.
    - Introduced regular vulnerability assessments and penetration testing.
    - Established targets for secure payment processing.
    - Defined targets for signed BAAs with applicable business associates.
    - Assigned metric owners and review frequencies to support management oversight.

## Results and Findings

The project produced an integrated compliance programme designed to strengthen Halcyra Health Group's governance, cybersecurity, and regulatory compliance environment.

**Key findings:**

- Identified five major compliance gaps affecting information security, contractual obligations, payment processing, and governance.
- Established a unified ISMS scope covering the organization's major business operations and supporting infrastructure.
- Mapped relevant frameworks and regulatory requirements to organizational data and processing activities.
- Developed a cross-framework control matrix to reduce duplicated compliance efforts.
- Created an ISO 27001 Statement of Applicability extract identifying applicable controls, justifications, and implementation status.
- Developed NIST CSF 2.0 Current and Target Profiles to identify cybersecurity improvement priorities.
- Established regulatory overlay considerations for PCI DSS, HIPAA, and GDPR.
- Proposed integrated policies covering information security, third-party risk, vulnerability management, and data protection.
- Developed a 12-month implementation roadmap with defined workstreams and phases.
- Established measurable compliance indicators to support continuous monitoring and Board reporting.

**Priority Remediation Areas:**

| Priority | Remediation Action | Target Timeline |
|---|---|---|
| 1 | Establish one integrated ISMS and centralized compliance programme | Months 1–3 |
| 2 | Implement MFA for all appropriate users | Months 1–3 |
| 3 | Execute applicable BAAs with US hospitals | Months 4–6 |
| 4 | Strengthen secured payment processing and cardholder data protection | Months 4–6 |
| 5 | Introduce more frequent vulnerability assessments and penetration testing | Months 10–12 |

**Expected Business Outcomes:**

- Improved protection of sensitive patient and employee information.
- Stronger access control and reduced unauthorized access risks.
- Improved third-party security and contractual accountability.
- Better payment security and reduced financial exposure.
- Reduced duplication through a centralized compliance programme.
- Improved audit readiness and regulatory assurance.
- Stronger operational resilience and continuous improvement.

The proposed programme provides Halcyra Health Group with a structured approach to managing its regulatory and contractual obligations while strengthening stakeholder confidence and supporting sustainable business growth.

## Author

**Bolarinwa Olufunwa**

GRC Lead – Halcyra Health Group

**Project:** Integrated Compliance Programme – Framework Alignment and Implementation

**Date:** December 2, 2026
