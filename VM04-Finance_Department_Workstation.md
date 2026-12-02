# MineNet V1 | VM04 – Finance Department Workstation

> **Author:** Ha Dong (`hadong123411`)  
> **Date created:** 2 December 2026  
> **Last updated:** 2 December 2026  
> **Version:** 1.0  
> **Document type:** VM Asset and Security Assessment Report  
> **Asset ID:** VM04  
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

Represents a finance workstation used to handle fictional financial reporting, transactions, invoices and payment approvals. It provides a business-oriented demonstration of data confidentiality and integrity in a dedicated departmental subnet.

The provisional inherent risk rating is **Critical (20/25)**. The asset will store or represent synthetic documentation appropriate to its function. Specifications, security controls and verification evidence are planned, not observed deployment results.

## 2. Asset Overview

| Field | Proposed value |
| --- | --- |
| Asset ID | VM04 |
| Asset name | Finance Department Workstation |
| Hostname | `mn-fin01` (proposed naming convention) |
| Responsible function | Finance |
| Primary role | Finance Department Workstation |
| Network zone | Finance — 10.10.30.0/24 |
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

- Access permitted Finance shared folders and domain services.
- Maintain mock accounting, procurement and payment information.
- Validate integrity controls and departmental isolation.
- Generate endpoint and file-related security telemetry.

### Planned software and services

Windows 11, domain client, spreadsheet/document tools, Sysmon, Wazuh agent.

Final versions, configuration settings and service rollout will be recorded after deployment.

## 5. Data and Document Inventory

The following filenames and contents are **proposed fictional assets**, not existing files or generated datasets. They are intended to represent realistic business or operational data while protecting real-world privacy. The classification models the sensitivity that comparable real records would have.

| Sample file or document | Expected synthetic contents | Simulated classification |
| --- | --- | --- |
| Accounts_Payable.xlsx | Fictional suppliers, invoice IDs, due dates and amounts | Restricted |
| General_Ledger.csv | Synthetic journal entries and account codes | Restricted |
| Budget_Forecast.xlsx | Invented departmental budgets and projected spend | Confidential |
| Invoice_Samples.pdf | Mock invoices clearly marked as fictional | Confidential |
| Payment_Approval_Register.xlsx | Fictional approvals and payment statuses; no real accounts | Restricted |
| Financial_Summary.pdf | Synthetic monthly management report | Confidential |

Use clearly labelled fictitious records, invented IDs and non-operational examples. Do not store real personal information, production credentials, API keys, private keys or unsanitised system exports in this inventory. Keep controlled test data recoverable and restrict access according to its modeled sensitivity.

## 6. Network Placement and Dependencies

**Assigned network:** Finance — 10.10.30.0/24.

| Dependency or integration | Approved purpose / requirement |
| --- | --- |
| VM06 | Finance identity, DNS, policies and approved SMB shares. |
| VM01 | Network access restrictions and approved service paths. |
| VM08 | Endpoint, authentication and relevant file telemetry. |

These are logical dependencies. Verify actual Azure NSGs, effective routes, appliance policies and service-level permissions before treating any path as available. The final firewall rule matrix belongs in the network security documentation.

## 7. Security Controls

- Restrict access to Finance security groups and separate approval roles.
- Use fictional payment details; never store real bank or card information.
- Apply endpoint policies and monitor relevant file changes.
- Validate that cross-department access is denied unless explicitly approved.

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
| Impact | 5/5 |
| Inherent risk | **20/25 — Critical** |
| Rating rationale | The modeled finance data affects both confidentiality and financial integrity; substantial business impact is assumed for pre-control scoring. |
| Residual risk | TBD after implementation and evidence-based control validation |

### Key risk scenarios

| Risk | Potential consequence | Planned treatment |
| --- | --- | --- |
| Financial record tampering | Incorrect reporting or simulated transaction decisions | Controlled write access and integrity checks |
| Unauthorised financial data disclosure | Exposure of sensitive modeled business information | Group permissions and audit logging |
| Workstation outage | Interrupts financial processing simulation | Backup and recoverable baseline |

Risk scores are comparative planning judgements for the fictional enterprise. They do not establish whether a host is authorised for testing.

## 9. Testing Scope and Validation Plan

### Authorised scope

Candidate departmental target after explicit scope revision. Use recoverable synthetic finance files and isolated test cases; no real financial transactions or payment credentials.

The original approved architecture targets VM11 only. Expansion to departmental user VMs is a proposed design change, not an already authorised execution path. Before expansion, document scope, owners, allowed actions, containment, protected assets, test data, stop conditions and recovery evidence. Use only owned lab systems and ensure tests cannot reach unrelated resources.

### Planned validation matrix

| Test ID | Verification | Expected result | Status |
| --- | --- | --- | --- |
| VM04-T01 | Validate Finance permissions | Approved role reads/writes permitted files; other roles denied. | Not run |
| VM04-T02 | Check document integrity and recovery | Synthetic financial files can be restored to a known baseline. | Not run |
| VM04-T03 | Verify SOC visibility | Representative access or modification event recorded with timestamp. | Not run |

Record actual outcomes, timestamps, relevant log references and any deviations after testing. Never describe a test as passed without evidence.

## 10. Screenshot Evidence

### Screenshot 1: Finance workstation and assigned subnet

**Screenshot:**  
*Insert a redacted screenshot here after implementation.*

**Explanation:**  
Show VM identity and Finance network placement. Record what the screenshot demonstrates, the corresponding test or configuration reference and any relevant limitation. Do not expose credentials or real personal information.

### Screenshot 2: Synthetic finance documents

**Screenshot:**  
*Insert a redacted screenshot here after implementation.*

**Explanation:**  
Show fictional ledger, invoices and approval records. Record what the screenshot demonstrates, the corresponding test or configuration reference and any relevant limitation. Do not expose credentials or real personal information.

### Screenshot 3: Permissions and telemetry evidence

**Screenshot:**  
*Insert a redacted screenshot here after implementation.*

**Explanation:**  
Show relevant approved/denied access and monitoring results. Record what the screenshot demonstrates, the corresponding test or configuration reference and any relevant limitation. Do not expose credentials or real personal information.

## 11. Conclusion and Summary

VM04 provides the finance department workstation function in the planned MineNet V1 environment. Its provisional inherent risk rating is **Critical (20/25)**, reflecting its expected role and potential business/security impact. The synthetic document inventory, proposed specifications and planned security validations provide the basis for implementation, monitoring and future controlled evaluation. Deployment, evidence collection and residual-risk reassessment remain outstanding.

## 12. Appendix A - Asset Record and Evidence Checklist

### A.1 Asset record

| Field | Value |
| --- | --- |
| Asset ID | VM04 |
| Proposed hostname | mn-fin01 |
| Owner/function | Finance |
| Zone | Finance — 10.10.30.0/24 |
| Risk rating | Critical — 20/25 |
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

