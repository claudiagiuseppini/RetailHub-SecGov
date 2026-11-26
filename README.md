# Security Governance - HW2


# Security Governance – PHP2Shell

## Group 15 – Fabione

**Organization:** RetailHub  
**External Stakeholder:** SmartCity Services (Group 14)

## Project Overview

This project simulates an organization's response to the
PHP2Shell vulnerabilities (CVE-2026-109618 and CVE-2026-109619)
through the application of the Three Lines Model.

The objective is to assess RetailHub's exposure to the
vulnerabilities, evaluate compliance with its internal patch
management policy, independently verify remediation claims,
and assess the reliability of assurance provided by external
stakeholders.

Particular attention is given to shared systems, the allocation
of patching responsibilities, the quality of supporting
evidence, and Complementary User Entity Controls (CUECs).


## Educational Purpose and Disclaimer

This project was developed as an educational exercise to
explore the practical application of security governance,
risk management, internal auditing and the Three Lines Model.

The scenario is simulated, and many of the details, including
system inventories, organizational processes, remediation
activities, technical evidence and internal documentation,
were created by the group members for educational purposes.

These elements are intended to provide a realistic context
for applying security governance principles, assessing
compliance and evaluating evidence-based assurance.

The findings and conclusions do not represent the results
of an actual security audit or vulnerability assessment.
No real production systems were accessed, tested or modified.

All project materials are intended exclusively for
educational and illustrative purposes.

## Group Members and Roles

| Group Member | Role |
|---|---|
| Benedetta Conti | First Line |
| Sara Inzerillo | Second Line |
| Claudia Giuseppini | Third Line |
| Claudia Giuseppini and Sara Inzerillo | External Stakeholder Liaison |

External communications with Group 14 were developed jointly
by Claudia Giuseppini and Sara Inzerillo.

The final discussion on organizational protection and
external stakeholder assurance was conducted collaboratively
by all group members.

## Project Structure

### First Line – Operational Management

The First Line is responsible for identifying affected systems,
managing operational risks and implementing remediation actions.

The deliverables include:

- Provider Exposure Statement;
- Customer Assurance Request;
- IT systems inventory and security assessment;
- Remediation plan;
- Remediation tracking and verification.

### Second Line – Risk and Compliance

The Second Line assesses the First Line's activities against
the organization's security requirements and patch management
policy.

The deliverables include:

- Compliance assessment;
- System-by-system compliance verification;
- Identification of control weaknesses and non-compliance;
- Assessment of evidence quality and assurance limitations;
- Corrective action plan;
- Assurance request to SmartCity.

### Third Line – Independent Internal Audit

The Third Line independently evaluates management claims,
compliance assessments and the reliability of the available
supporting evidence.

The deliverables include:

- Audit objectives, scope, criteria and methodology;
- Independent PHP version comparison;
- Assessment of First Line claims;
- Audit findings and recommendations;
- Audit conclusion;
- Assessment of external stakeholder assurance;
- Updates following the exchange with SmartCity.

### External Stakeholder Exchange

Formal communications were exchanged with SmartCity Services
(Group 14) to obtain and provide assurance regarding shared
systems.

The exchange focused on:

- PHP versions and patch status;
- Timestamped technical evidence;
- Deployment records and remediation dates;
- Allocation of patching responsibilities;
- Dated CUEC compatibility-test evidence.

## Assessment Criteria

The assessment is based on the following minimum fixed
PHP versions:

| PHP Branch | Minimum Fixed Version |
|---|---|
| PHP 8.5 | 8.5.12 |
| PHP 8.4 | 8.4.27 |
| PHP 8.3 | 8.3.36 |
| PHP 8.2 | 8.2.35 |

Systems running PHP 8.1 or older must be upgraded or isolated.

RetailHub's internal policy requires critical vulnerabilities
to be remediated within seven days of the fix release.

- Fix release: 21 October 2026
- Remediation deadline: 28 October 2026

## Main Findings

The initial assessment identified discrepancies between
RetailHub's exposure statement and the available evidence.

Following the external stakeholder exchange:

- CITY-RETAIL-01 was reported as remediated on 21 November
  2026, 24 days after the policy deadline.
- CITY-RETAIL-02 meets the minimum PHP version requirement,
  although its original patch date remains undocumented.
- SMARTCITY-SVC-01 remains an open finding under SmartCity's
  patching responsibility.
- SmartCity provided a reference to its dated CUEC
  compatibility-test record.

The assessment highlights the distinction between technical
compliance, timely remediation and evidence-based assurance.

## Methodology and Limitations

The assessment was conducted as a document-based simulation
using fact sheets, internal reports, technical documentation
and external stakeholder communications.

No live vulnerability scans or server-level technical checks
were performed. Independent verification was therefore limited
to the examination and comparison of the available
documentary evidence.

## Conclusion

An organization cannot demonstrate that it is protected solely
through management statements. Reliable assurance requires
verifiable evidence, clearly allocated responsibilities,
documented remediation activities and independent assessment.

Similarly, assurance provided by external stakeholders must
be supported by appropriate evidence rather than accepted
solely on the basis of their declarations.

The Three Lines Model provides a structured approach to
operational risk management, compliance oversight and
independent assurance, strengthening accountability and
supporting informed security governance decisions.

