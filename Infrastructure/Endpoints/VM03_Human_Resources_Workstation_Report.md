# MineNet V1 | VM03 – Human Resources Workstation

> **Author:** Ha Dong (`hadong123411`)  
> **Date created:** 2 December 2026  
> **Last updated:** 2 December 2026  
> **Version:** 1.0  
> **Document type:** VM Asset and Security Assessment Report  
> **Asset ID:** VM03  
> **Status:** Proposed design / pre-implementation  

## Table of Contents

- [1. Executive Summary](#1-executive-summary)
- [2. Asset Overview](#2-asset-overview)
- [3. Technical Specifications](#3-technical-specifications)
- [4. Functions and Installed Services](#4-functions-and-installed-services)
- [5. Data and Document Inventory](#5-data-and-document-inventory)
- [6. Network Placement and Dependencies](#6-network-placement-and-dependencies)
- [7. Security Controls](#7-security-controls)
- [8. Risk Assessment](#8-risk-assessment)
- [9. Testing Scope and Validation Plan](#9-testing-scope-and-validation-plan)
- [10. Screenshot Evidence](#10-screenshot-evidence)
- [11. Conclusion and Summary](#11-conclusion-and-summary)
- [12. Appendix A - Asset Record and Evidence Checklist](#12-appendix-a---asset-record-and-evidence-checklist)

---

## 1. Executive Summary

Simulates an HR employee workstation handling synthetic personnel information, recruitment, leave and onboarding records. It demonstrates confidentiality-sensitive departmental access restrictions and endpoint monitoring.

The provisional inherent risk rating is **High (16/25)**. The asset will store or represent synthetic documentation appropriate to its function. Specifications, security controls and verification evidence are planned, not observed deployment results.

## 2. Asset Overview

| Field | Proposed value |
| --- | --- |
| Asset ID | VM03 |
| Asset name | Human Resources Workstation |
| Hostname | `mn-hr01` (proposed naming convention) |
| Responsible function | Human Resources |
| Primary role | Human Resources Workstation |
| Network zone | HR — 10.10.20.0/24 |
| Business data | Entirely fictional/synthetic; simulated sensitivity classifications |
| Deployment status | Not yet verified |

## 3. Technical Specifications

| Specification | Proposed configuration |
| --- | --- |
| Hosting | Microsoft Azure virtual machine |
| Operating system/platform | Windows 11 (edition and cloud licence TBD) |
| vCPU | 2 |
| Memory | 4 GB |
| Managed disk budget | 128 GB initial provisioned capacity; validate OS/image requirements |
| Compute tier | Lab-sized pay-as-you-go; exact Azure SKU and region TBD |
| IP allocation | Private IP, final host address TBD; public exposure only where separately approved |
| Availability | Single instance for V1; recovery planning instead of HA |
| Sizing status | Planning estimate; validate compatibility, capacity, licensing and cost |

Sizing is an initial planning assumption, not a minimum vendor requirement or confirmed resource allocation. Increase capacity if workload, OS image, logging volume or storage requires it.

## 4. Functions and Installed Services

### Primary functions

- Access the HR-specific domain identity and shared resources.
- Create and review fictional personnel documents.
- Demonstrate authorised versus unauthorised file access.
- Send endpoint and authentication telemetry to Wazuh.

### Planned software and services

Windows 11, domain client, document/spreadsheet tools, Sysmon, Wazuh agent.

Final versions, configuration settings and service rollout will be recorded after deployment.

## 5. Data and Document Inventory

The following filenames and contents are **proposed fictional assets**, not existing files or generated datasets. They are intended to represent realistic business or operational data while protecting real-world privacy. The classification models the sensitivity that comparable real records would have.

| Sample file or document | Expected synthetic contents | Simulated classification |
| --- | --- | --- |
| Employee_Register.csv | Fictional employee IDs, names, teams, job titles and start dates | Restricted |
| Employment_Contracts.pdf | Mock contracts, fictional salaries and terms | Restricted |
| Leave_Register.xlsx | Synthetic leave balances, requests and approvals | Restricted |
| Recruitment_Tracker.xlsx | Invented candidates, application statuses and interview notes | Confidential |
| Onboarding_Checklist.docx | Mock provisioning and induction tasks | Internal |
| Performance_Review_Samples.docx | Fictional review ratings and feedback | Restricted |

Use clearly labelled fictitious records, invented IDs and non-operational examples. Do not store real personal information, production credentials, API keys, private keys or unsanitised system exports in this inventory. Keep controlled test data recoverable and restrict access according to its modeled sensitivity.

## 6. Network Placement and Dependencies

**Assigned network:** HR — 10.10.20.0/24.

| Dependency or integration | Approved purpose / requirement |
| --- | --- |
| VM06 | AD, DNS, GPO and HR SMB permissions. |
| VM01 | Network access enforcement; unnecessary Finance/IT access denied. |
| VM08 | Endpoint and authentication telemetry. |

These are logical dependencies. Verify actual Azure NSGs, effective routes, appliance policies and service-level permissions before treating any path as available. The final firewall rule matrix belongs in the network security documentation.

## 7. Security Controls

- Use HR security groups and restrict personnel files to authorised roles.
- Maintain standard user permissions and apply workstation policies.
- Ensure no real personal records, real identifiers or credentials are used.
- Validate monitoring, file integrity and segregation from other departments.

Control implementation and effectiveness are pending verification. Keep host configuration, evidence and backup materials protected; only redacted material should be published.

## 8. Risk Assessment

### Risk rating methodology

This is a provisional **inherent risk** estimate (before planned controls), not a measured residual risk or CVSS score. Likelihood and impact each use a 1–5 scale: 1 negligible/rare, 2 minor/unlikely, 3 moderate/possible, 4 major/likely, 5 severe/almost certain. Impact considers confidentiality, integrity, availability and wider enterprise dependency. Score = likelihood × impact.

| Score | Rating |
|---|---|
| 1–4 | Low |
| 5–9 | Medium |
| 10–16 | High |
| 17–25 | Critical |

| Assessment factor | Rating or explanation |
| --- | --- |
| Likelihood | 4/5 |
| Impact | 4/5 |
| Inherent risk | **16/25 — High** |
| Rating rationale | Personnel records represent high confidentiality impact in a real enterprise; daily workstation use creates a meaningful exposure assumption. |
| Residual risk | TBD after implementation and evidence-based control validation |

### Key risk scenarios

| Risk | Potential consequence | Planned treatment |
| --- | --- | --- |
| Unauthorised personnel file access | Confidentiality failure in simulated employee data | Group-based folder access and auditing |
| Unintended file alteration | Incorrect HR record or process state | Integrity monitoring and recovery copies |
| Endpoint disruption | HR workflow unavailable | Recoverable baseline and file restoration |

Risk scores are comparative planning judgements for the fictional enterprise. They do not establish whether a host is authorised for testing.

## 9. Testing Scope and Validation Plan

### Authorised scope

Candidate departmental target only following revised scope approval. Use synthetic personnel records and isolated or cloned testing, with explicit data-access expectations.

The original approved architecture targets VM11 only. Expansion to departmental user VMs is a proposed design change, not an already authorised execution path. Before expansion, document scope, owners, allowed actions, containment, protected assets, test data, stop conditions and recovery evidence. Use only owned lab systems and ensure tests cannot reach unrelated resources.

### Planned validation matrix

| Test ID | Verification | Expected result | Status |
| --- | --- | --- | --- |
| VM03-T01 | Verify HR account access | HR user reads approved HR share; non-HR role denied. | Not run |
| VM03-T02 | Check synthetic dataset integrity | Records are fictional, labelled and recoverable. | Not run |
| VM03-T03 | Trace representative access event | Expected file or authentication evidence is received by Wazuh. | Not run |

Record actual outcomes, timestamps, relevant log references and any deviations after testing. Never describe a test as passed without evidence.

## 10. Screenshot Evidence

### Screenshot 1: HR system and domain identity

**Screenshot:**  
*Insert a redacted screenshot here after implementation.*

**Explanation:**  
Show approved hostname and HR organisational identity. Record what the screenshot demonstrates, the corresponding test or configuration reference and any relevant limitation. Do not expose credentials or real personal information.

### Screenshot 2: HR document inventory

**Screenshot:**  
*Insert a redacted screenshot here after implementation.*

**Explanation:**  
Show fictional employee register and sample personnel documents. Record what the screenshot demonstrates, the corresponding test or configuration reference and any relevant limitation. Do not expose credentials or real personal information.

### Screenshot 3: Access-control and monitoring evidence

**Screenshot:**  
*Insert a redacted screenshot here after implementation.*

**Explanation:**  
Show permitted/denied result or related redacted Wazuh event. Record what the screenshot demonstrates, the corresponding test or configuration reference and any relevant limitation. Do not expose credentials or real personal information.

## 11. Conclusion and Summary

VM03 provides the human resources workstation function in the planned MineNet V1 environment. Its provisional inherent risk rating is **High (16/25)**, reflecting its expected role and potential business/security impact. The synthetic document inventory, proposed specifications and planned security validations provide the basis for implementation, monitoring and future controlled evaluation. Deployment, evidence collection and residual-risk reassessment remain outstanding.

## 12. Appendix A - Asset Record and Evidence Checklist

### A.1 Asset record

| Field | Value |
| --- | --- |
| Asset ID | VM03 |
| Proposed hostname | mn-hr01 |
| Owner/function | Human Resources |
| Zone | HR — 10.10.20.0/24 |
| Risk rating | High — 16/25 |
| Azure resource ID | TBD |
| Actual private IP | TBD |
| Actual OS and version | TBD |
| Last verified date | TBD |

### A.2 Evidence checklist

- [ ] VM specification and network placement verified.
- [ ] Synthetic document inventory created and access rights confirmed.
- [ ] Relevant security controls implemented and reviewed.
- [ ] Validation matrix populated with actual results.
- [ ] Screenshots added with explanations and redaction checks.
- [ ] Backup/reset procedures and test scope reviewed.
- [ ] Residual risk assessed after controls are validated.

### A.3 References

- MineNet V1 Project Plan, version 1.0.
- [Architecture directory](../Architecture/README.md) — assuming this report is stored directly in the repository's VM_Reports directory.
- Enterprise and detailed network diagrams establish role and subnet assignments; proposed hostnames, storage budgets and document samples are new planning recommendations.

