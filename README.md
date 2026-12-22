# IT Systems & Security Lab

[![Portfolio CI](https://github.com/pishacharuiz-cmd/it-systems-security-lab/actions/workflows/ci.yml/badge.svg)](https://github.com/pishacharuiz-cmd/it-systems-security-lab/actions/workflows/ci.yml)

Hands-on projects across **AI governance, GRC, IT audit, data integrity, security controls, and risk automation**. This portfolio demonstrates how I evaluate controls, validate records and configurations against evidence, automate repeatable checks, and document findings through remediation and retesting.

**Practical workflow:** Understand the environment → Identify the issue or risk → Validate evidence → Test data, configuration, or controls → Recommend remediation → Validate results → Document.

## Featured Projects

### 1. AI Governance Lab (Policy-as-Code & Risk Management)
[View project](./AI-Governance-Engineering-Lab-v2/)

Translates AI governance requirements into risk documentation, vendor oversight, and testable **Open Policy Agent (OPA / Rego)** controls.

- AI system inventory, risk register, risk treatment, and residual-risk tracking
- Third-party AI vendor assessment covering data use, retention, subprocessors, incident response, and model changes
- Automated policy checks for restricted-data PII privacy, approved external vendors, a configured fairness gate (`0.80`), and human oversight for high-risk use cases
- Positive and negative test suite (`8/8` tests passing, `96.30%` recorded coverage) executed automatically via GitHub Actions CI, linked to control evidence records
- High-level mapping to NIST AI RMF and ISO/IEC 42001 concepts

**Why it matters:** Bridges AI governance policy and technical enforcement—linking inventory, risk scoring, vendor review, executable guardrails, and auditable test evidence in one workflow.

### 2. SCF-Based MFA Control Assessment
[View project](./GRC-Control-Assessment-Lab/)

A healthcare scenario assessment of Secure Controls Framework (SCF) control `IAC-06` (Multi-Factor Authentication).

- Connects cybersecurity threat category (`MT2`) and Access Control Risk to an authentication control
- Defines remote-access scope and distinguishes MFA applicability from physical tasks and specialized OT environments
- Maps SCF Evidence Request List references (`E-DCH-08`, `E-CPL-07`, `E-CPL-08`) and supporting technical evidence requests
- Documents a preliminary partial-implementation finding, potential impact, remediation recommendations, and retesting criteria
- Separates preliminary observations from verified audit conclusions pending evidence validation

**Why it matters:** Demonstrates the GRC assessment lifecycle: **Scope → Threat/Risk Context → Control → Evidence → Gap → Remediation → Retest**.

### 3. IT General Controls (ITGC) Audit Lab
[View project](./ITGC-Audit-Lab/)

An ITGC control-testing review using evidence files, testing procedures, findings, risk ratings, and remediation recommendations.

- Covers user access, privileged access, change management, and user termination controls
- Uses CSV evidence and PowerShell scripts to identify control exceptions
- Documents test populations, exceptions, risks, corrective actions, and retesting considerations

**Why it matters:** Demonstrates hands-on IT control testing and evidence-based exception analysis—**Control → Evidence → Testing → Finding → Risk → Remediation → Retest**—rather than static framework summaries.

### 4. Business Data & Systems Integrity Lab
[View project](./business-data-systems-integrity-lab/)

A cross-system data-integrity and audit-evidence lab comparing customer records between a source CRM and a downstream operational database using SQL and Python/SQLite.

- Detects status mismatches, balance mismatches, missing downstream records, duplicates, and stale data using SQL joins and validation queries
- Builds a local SQLite database from CSV datasets and generates a structured findings report (`evidence/integrity_report.md`)
- Maps each discrepancy type to financial/management reporting risk, control objectives, remediation steps, and retest validation (`docs/risk-control-mapping.md`)

**Why it matters:** Demonstrates independent data-integrity verification and reconciliation for GRC and IT audit—turning raw database records into traceable audit evidence tied directly to control objectives.

### 5. Risk-as-Code
[View project](./Risk-As-Code/)

A Python and OPA/Rego workflow for evaluating structured risk registers with repeatable scoring and escalation logic.

- YAML risk register with 5×5 likelihood-and-impact scoring, input validation, and duplicate-ID detection
- Machine-readable JSON output and optional nonzero exit when open High/Critical risks require escalation
- OPA/Rego policy evaluation and Python unit tests verified automatically in GitHub Actions CI
- SHA-256 file-integrity monitoring separating risk data, evaluation logic, and policy enforcement

**Why it matters:** Shows how risk-register governance can be version-controlled, validated automatically, and integrated into repeatable review workflows.

### 6. AWS S3 Compliance-as-Code Auditor
[View project](./AWS%20S3%20Compliance-as-Code%20Auditor%20NIST%20SP%20800-53%20%20FedRAMP/)

A Python auditor that evaluates AWS S3 configuration JSON against NIST SP 800-53 and FedRAMP baseline controls.

- Checks encryption (`SC-13`) and public-access block (`AC-3` / `SC-7`) settings
- Maps violations to control references with actionable remediation summaries
- Includes Python unit tests verified automatically in GitHub Actions CI

**Why it matters:** Illustrates translating cloud security baseline requirements into repeatable automated checks with structured audit output.

### 7. PCI DSS Automated Compliance Lab
[View project](./pci-dss-automated-compliance-lab/)

Focused technical check scripts tied to payment-environment security controls.

- Cloud configuration checks for unrestricted ingress and S3 public-access settings
- SHA-256 file-integrity monitoring script
- Authentication-log parsing for repeated failed login attempts
- References relevant PCI DSS requirements

**Why it matters:** Connects compliance requirements directly to technical verification scripts across cloud config, file integrity, and authentication logs.

## Additional Projects

- **[SCF Governance & Control Mapping](./scf-governance-mapping/)** — connects governance and technical requirements to evidence requests, exceptions, and follow-up activities.
- **[Basic SQL Lab](./Basic%20SQL%20Lab/)** — foundational queries for data extraction, filtering, aggregation, and compliance checks.
- **[Linux Server Audit](./policies/linux-server-audit.md)** — baseline review focused on SSH and privileged-access settings.
- **[Vendor Security Review](./policies/vendor-risk-assessment.md)** — third-party risk review covering assurance, data protection, access, findings, and remediation.
- **[Corporate Access Control Policy](./policies/Corporate_Access_Control%20Policy.md)** — access-control policy language covering MFA, least privilege, access approvals, and periodic access reviews.
- **[AI Governance Policy Example](./policies/ai_governance/policy.rego)** — standalone Rego policy illustrating governance conditions as code.
- **[Local AI Governance Assistant](./Local-AI-Governance-Assistant/)** — architecture, trust-boundary, and security/privacy design documentation (`SECURITY.md`, architecture/troubleshooting notes, and sanitized memory schema) for a local Ollama-based governance assistant.

## Skills Demonstrated

| Area | Examples in this portfolio |
|---|---|
| AI governance | AI inventory, risk register, vendor assessment, human oversight, OPA/Rego guardrails, NIST AI RMF & ISO/IEC 42001 concepts |
| Audit and GRC | Evidence review, ITGC control testing, exception documentation, risk assessment, remediation, SCF control mapping |
| Data and systems integrity | SQL validation, cross-system reconciliation, discrepancy analysis, SQLite, Python audit reporting |
| IT operations and controls | Access reviews, privileged access, change management, termination controls, Linux baseline review |
| Automation & policy-as-code | Python, OPA, Rego, unit tests, JSON, YAML, GitHub Actions CI, SHA-256 integrity checks |
| Cloud and technical security | S3 configuration checks, encryption & public-access controls, authentication-log analysis |

## Tools & Framework References

**Tools:** Python · SQL · SQLite · Open Policy Agent (OPA) · Rego · PowerShell (ITGC lab) · GitHub Actions · Linux · JSON · YAML

**Frameworks & Reference Material:** NIST AI RMF · ISO/IEC 42001 · NIST SP 800-53 · NIST CSF · Secure Controls Framework (SCF) · SOC 2 · FedRAMP · PCI DSS

## How I Approach a Problem

1. **Understand** the system, business process, and expected outcome.
2. **Assess** the available records, configuration, requirements, and potential impact.
3. **Verify** the issue with evidence rather than assuming a root cause.
4. **Test** the data, configuration, or policy against defined expectations.
5. **Recommend or apply** an appropriate corrective action within the authorized scope.
6. **Validate** the result and check whether the issue remains.
7. **Document** evidence, limitations, ownership, and follow-up needs.

## Scope & Transparency

All projects in this repository are educational labs using fictional organizations, simulated infrastructure/datasets, and illustrative policy thresholds (such as the configured `0.80` fairness gate and 5×5 scoring bands). They do not represent production access, live cloud accounts, or formal compliance certifications; framework references are high-level learning mappings, and automated outputs are designed to support—not replace—authorized human review.
