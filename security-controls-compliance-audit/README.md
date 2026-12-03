# Security Controls & Compliance Gap Analysis (Retail & E-Commerce Audit)

## Executive Summary & Business Scenario
Conducted an internal security controls and regulatory compliance assessment for a mid-sized retail and e-commerce organization (case study: *Botium Toys*) operating a physical storefront, warehouse, and online payment infrastructure. The objective was to evaluate existing technical, administrative, and physical safeguards against industry standards (**PCI DSS**, **GDPR**, and **SOC 1 / SOC 2**) and deliver prioritized remediation recommendations to leadership.

## Frameworks & Core Competencies
* **Regulatory Frameworks:** PCI DSS, GDPR, SOC Type 1 & Type 2
* **Security Domains:** Access Control (IAM), Data Protection & Encryption, Business Continuity / Disaster Recovery (BCDR), Physical Security, Vulnerability & Legacy Asset Management
* **Deliverables:** Control Gap Matrix, Multi-Framework Compliance Audit, Executive Risk Remediation Plan

---

## 1. Security Controls Assessment
Evaluated 14 foundational administrative, technical, and physical controls across the organization's storefront, warehouse, and IT infrastructure.

| Control | Status | Audit Findings & Risk Impact |
| :--- | :--- | :--- |
| **Least Privilege** | ❌ Missing | All employees currently have unrestricted access to customer data, significantly increasing insider threat and breach exposure. |
| **Separation of Duties** | ❌ Missing | The CEO currently manages both day-to-day operations and payroll, creating fraud and unauthorized access risks. |
| **Password Policies** | ❌ Missing | Nominal password complexity requirements leave employee endpoints and internal networks vulnerable to credential attacks. |
| **Password Management System** | ❌ Missing | No centralized password manager is deployed, increasing credential reuse and IT support overhead. |
| **Encryption** | ❌ Missing | Sensitive customer and financial data is stored and transmitted without encryption, compromising data confidentiality. |
| **Intrusion Detection System (IDS)** | ❌ Missing | Lack of active network intrusion monitoring limits the IT team's ability to detect unauthorized threat actor activity. |
| **Data Backups** | ❌ Missing | Critical business and customer data lacks automated backup coverage, threatening operational recovery after an incident. |
| **Disaster Recovery (DR) Plan** | ❌ Missing | No formal DR plan exists to guide business continuity during a cyberattack or infrastructure outage. |
| **Legacy System Maintenance** | ⚠️ Partial | Legacy assets are inventoried and monitored ad hoc, but lack a scheduled maintenance cadence and documented intervention procedures. |
| **Firewall** | ✅ Implemented | Network firewall is active and properly configured with defined security rules to filter unauthorized traffic. |
| **Antivirus Software** | ✅ Implemented | Endpoint antivirus protection is deployed across systems and regularly monitored by IT. |
| **Physical Locks** | ✅ Implemented | Main offices, retail storefront, and product warehouse are secured with adequate physical locking mechanisms. |
| **CCTV Surveillance** | ✅ Implemented | Closed-circuit television cameras are installed and actively monitoring physical facilities. |
| **Fire Detection & Prevention** | ✅ Implemented | Physical locations are equipped with functioning fire alarms and automated sprinkler systems. |

---

## 2. Regulatory Compliance Audit

### Payment Card Industry Data Security Standard (PCI DSS)
*Assesses protections around customer payment card processing, transmission, and storage.*

| Requirement / Best Practice | Status | Gap Analysis |
| :--- | :--- | :--- |
| Restrict cardholder data access to authorized personnel | ❌ Non-Compliant | Over-privileged access allows all employees to view internal customer records. |
| Process, transmit, and store card data in a secure environment | ❌ Non-Compliant | Cardholder data is unencrypted and accessible across the general internal network. |
| Encrypt credit card transaction touchpoints and stored data | ❌ Non-Compliant | No encryption controls are currently deployed to protect financial data at rest or in transit. |
| Enforce secure password management policies | ❌ Non-Compliant | Weak baseline password rules and absence of an enterprise password vault. |

### General Data Protection Regulation (GDPR)
*Assesses data privacy, classification, and breach notification readiness for E.U. customer data.*

| Requirement / Best Practice | Status | Gap Analysis |
| :--- | :--- | :--- |
| Maintain privacy and security of E.U. customer data | ❌ Non-Compliant | Lack of encryption exposes E.U. personal and financial records to unauthorized disclosure. |
| Classify and inventory sensitive data assets | ❌ Non-Compliant | Hardware/software assets are inventoried, but data is not classified by sensitivity level. |
| Maintain a 72-hour data breach notification plan | ✅ Compliant | Incident response procedures include a documented workflow to notify E.U. regulators/customers within 72 hours. |
| Enforce documented privacy policies and procedures | ✅ Compliant | Internal privacy policies are established and enforced across IT and operational staff. |

### System and Organization Controls (SOC Type 1 & Type 2)
*Assesses internal controls over financial reporting, security, availability, and confidentiality.*

| Requirement / Best Practice | Status | Gap Analysis |
| :--- | :--- | :--- |
| Establish formal user access control policies | ❌ Non-Compliant | Neither Least Privilege nor Separation of Duties is enforced across internal systems. |
| Protect confidentiality of PII and SPII | ❌ Non-Compliant | Personally Identifiable Information (PII/SPII) lacks encryption safeguards. |
| Restrict data availability strictly to authorized users | ❌ Non-Compliant | Data is accessible company-wide rather than scoped to job-specific roles. |
| Maintain data integrity and validation controls | ✅ Compliant | Existing validation mechanisms ensure stored records remain accurate, complete, and consistent. |

---

## 3. Prioritized Remediation Recommendations
To reduce organizational risk and achieve baseline compliance across PCI DSS, GDPR, and SOC frameworks, leadership should execute the following phased remediation roadmap:

1. **Immediate (0–30 Days) — Access & Credential Hardening:**
   * Implement **Role-Based Access Control (RBAC)** and **Least Privilege** to immediately revoke broad employee access to payment card and PII/SPII repositories.
   * Enforce **Separation of Duties** across financial and payroll workflows.
   * Deploy an enterprise **Password Management System** alongside strong password complexity and MFA policies.
2. **Short-Term (30–60 Days) — Data Protection & Continuity:**
   * Implement **end-to-end encryption** (TLS in transit, AES-256 at rest) for all customer financial data and PII/SPII.
   * Establish automated, encrypted **data backups** and draft a tested **Disaster Recovery (DR) plan**.
   * Complete a formal **data classification** exercise to tag sensitive assets across the existing inventory.
3. **Medium-Term (60–90 Days) — Detection & Legacy Governance:**
   * Deploy a network **Intrusion Detection System (IDS)** to alert IT on anomalous traffic and intrusion attempts.
   * Formalize a recurring **patch/maintenance schedule and SOP** for legacy systems until they can be decommissioned.
