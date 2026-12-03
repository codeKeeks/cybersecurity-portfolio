# Controls and Compliance Checklist (Botium Toys Case Study)

> **Note:** Completed as a cybersecurity coursework case study using the *Botium Toys* scenario to evaluate existing security controls and regulatory compliance alignment.

## Overview
Evaluated whether **Botium Toys** currently has key administrative, technical, and physical controls in place, and assessed adherence to best practices across **PCI DSS**, **GDPR**, and **SOC Type 1 / SOC Type 2**.

## Scenario & Objective
In this coursework case study, **Botium Toys** is a growing toy retailer operating physical facilities (main offices, storefront, and warehouse) alongside online sales that serve international customers, including individuals in the European Union. 

Acting in the role of a security analyst, I reviewed the company's existing security posture to:
* Assess which administrative, technical, and physical controls were already in place versus missing.
* Evaluate alignment with key compliance standards (**PCI DSS**, **GDPR**, and **SOC Type 1 / SOC Type 2**).
* Summarize control gaps and recommend prioritized safeguards to protect customer financial data and sensitive personal information (PII/SPII).
---

## 1. Controls Assessment Checklist
*Question evaluated: Does Botium Toys currently have this control in place?*

| Control | In Place? | Explanation |
| :--- | :---: | :--- |
| **Least Privilege** | ❌ No | Currently, all employees have access to customer data; privileges need to be limited to reduce the risk of a breach. |
| **Disaster recovery plans** | ❌ No | There are no disaster recovery plans in place. These need to be implemented to ensure business continuity. |
| **Password policies** | ❌ No | Employee password requirements are minimal, which could allow a threat actor to more easily access secure data/other assets via employee work equipment/the internal network. |
| **Separation of duties** | ❌ No | Needs to be implemented to reduce the possibility of fraud/access to critical data, since the company CEO currently runs day-to-day operations and manages the payroll. |
| **Firewall** | ✅ Yes | The existing firewall blocks traffic based on an appropriately defined set of security rules. |
| **Intrusion detection system (IDS)** | ❌ No | The IT department needs an IDS in place to help identify possible intrusions by threat actors. |
| **Backups** | ❌ No | The IT department needs to have backups of critical data, in the case of a breach, to ensure business continuity. |
| **Antivirus software** | ✅ Yes | Antivirus software is installed and monitored regularly by the IT department. |
| **Manual monitoring, maintenance, and intervention for legacy systems** | ❌ No | The list of assets notes the use of legacy systems. The risk assessment indicates that these systems are monitored and maintained, but there is not a regular schedule in place for this task and procedures/policies related to intervention are unclear, which could place these systems at risk of a breach. |
| **Encryption** | ❌ No | Encryption is not currently used; implementing it would provide greater confidentiality of sensitive information. |
| **Password management system** | ❌ No | There is no password management system currently in place; implementing this control would improve IT department/other employee productivity in the case of password issues. |
| **Locks (offices, storefront, warehouse)** | ✅ Yes | The store’s physical location, which includes the company’s main offices, storefront, and warehouse of products, has sufficient locks. |
| **Closed-circuit television (CCTV) surveillance** | ✅ Yes | CCTV is installed/functioning at the store’s physical location. |
| **Fire detection/prevention (fire alarm, sprinkler system, etc.)** | ✅ Yes | Botium Toys’ physical location has a functioning fire detection and prevention system. |

---

## 2. Compliance Checklist
*Question evaluated: Does Botium Toys currently adhere to this compliance best practice?*

### Payment Card Industry Data Security Standard (PCI DSS)

| Best Practice | Adheres? | Explanation |
| :--- | :---: | :--- |
| Only authorized users have access to customers’ credit card information. | ❌ No | Currently, all employees have access to the company’s internal data. |
| Credit card information is accepted, processed, transmitted, and stored internally, in a secure environment. | ❌ No | Credit card information is not encrypted and all employees currently have access to internal data, including customers’ credit card information. |
| Implement data encryption procedures to better secure credit card transaction touchpoints and data. | ❌ No | The company does not currently use encryption to better ensure the confidentiality of customers’ financial information. |
| Adopt secure password management policies. | ❌ No | Password policies are nominal and no password management system is currently in place. |

### General Data Protection Regulation (GDPR)

| Best Practice | Adheres? | Explanation |
| :--- | :---: | :--- |
| E.U. customers’ data is kept private/secured. | ❌ No | The company does not currently use encryption to better ensure the confidentiality of customers’ financial information. |
| There is a plan in place to notify E.U. customers within 72 hours if their data is compromised/there is a breach. | ✅ Yes | There is a plan to notify E.U. customers within 72 hours of a data breach. |
| Ensure data is properly classified and inventoried. | ❌ No | Current assets have been inventoried/listed, but not classified. |
| Enforce privacy policies, procedures, and processes to properly document and maintain data. | ✅ Yes | Privacy policies, procedures, and processes have been developed and enforced among IT team members and other employees, as needed. |

### System and Organization Controls (SOC Type 1, SOC Type 2)

| Best Practice | Adheres? | Explanation |
| :--- | :---: | :--- |
| User access policies are established. | ❌ No | Controls of Least Privilege and separation of duties are not currently in place; all employees have access to internally stored data. |
| Sensitive data (PII/SPII) is confidential/private. | ❌ No | Encryption is not currently used to better ensure the confidentiality of PII/SPII. |
| Data integrity ensures the data is consistent, complete, accurate, and has been validated. | ✅ Yes | Data integrity is in place. |
| Data is available to individuals authorized to access it. | ❌ No | While data is available to all employees, authorization needs to be limited to only the individuals who need access to it to do their jobs. |

---

## 3. Stakeholder Recommendations
* **Controls to Implement:** Multiple controls need to be implemented to improve Botium Toys’ security posture and better ensure the confidentiality of sensitive information, including Least Privilege, disaster recovery plans, password policies, separation of duties, an IDS, ongoing legacy system management, encryption, and a password management system.
* **Compliance & Asset Classification:** To address gaps in compliance, Botium Toys needs to implement controls such as Least Privilege, separation of duties, and encryption. The company also needs to properly classify assets to identify additional controls that may need to be implemented to improve their security posture and better protect sensitive information.
