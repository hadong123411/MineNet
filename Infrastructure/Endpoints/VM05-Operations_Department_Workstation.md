# MineNet V1 | VM05 – Operations Department Workstation

> **Author:** Ha Dong (`hadong123411`)  
> **Date created:** 2 December 2026  
> **Last updated:** 2 December 2026  
> **Version:** 1.0  
> **Document type:** VM Asset and Security Assessment Report  
> **Asset ID:** VM05  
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

Simulates a Linux operational workstation supporting routine service coordination, inventory tracking and process documentation. It provides Linux endpoint diversity and demonstrates security monitoring across operating systems.

The provisional inherent risk rating is **High (12/25)**. The asset will store or represent synthetic documentation appropriate to its function. Specifications, security controls and verification evidence are planned, not observed deployment results.

## 2. Asset Overview

| Field | Proposed value |
| --- | --- |
| Asset ID | VM05 |
| Asset name | Operations Department Workstation |
| Hostname | `mn-ops01` (proposed naming convention) |
| Responsible function | Operations |
| Primary role | Operations Department Workstation |
| Network zone | Operations — 10.10.40.0/24 |
| Business data | Entirely fictional/synthetic; simulated sensitivity classifications |
| Deployment status | Not yet verified |

## 3. Technical Specifications

| Specification | Proposed configuration |
| --- | --- |
| Hosting | Microsoft Azure virtual machine |
| Operating system/platform | Ubuntu Desktop; version TBD |
| vCPU | 2 |
| Memory | 4 GB |
| Managed disk budget | 64 GB initial provisioned capacity; validate OS/image requirements |
| Compute tier | Lab-sized pay-as-you-go; exact Azure SKU and region TBD |
| IP allocation | Private IP, final host address TBD; public exposure only where separately approved |
| Availability | Single instance for V1; recovery planning instead of HA |
| Sizing status | Planning estimate; validate compatibility, capacity, licensing and cost |

Sizing is an initial planning assumption, not a minimum vendor requirement or confirmed resource allocation. Increase capacity if workload, OS image, logging volume or storage requires it.

## 4. Functions and Installed Services

### Primary functions

- Maintain fictional operational records and work orders.
- Access approved internal services and file resources.
- Generate Linux authentication, system and relevant file events.
- Evaluate planned Linux identity integration separately.

### Planned software and services

Ubuntu Desktop, Wazuh agent, office/document utilities; identity integration method TBD.

Final versions, configuration settings and service rollout will be recorded after deployment.

## 5. Data and Document Inventory

The following filenames and contents are **proposed fictional assets**, not existing files or generated datasets. They are intended to represent realistic business or operational data while protecting real-world privacy. The classification models the sensitivity that comparable real records would have.

| Sample file or document | Expected synthetic contents | Simulated classification |
| --- | --- | --- |
| Work_Order_Register.csv | Fictional maintenance jobs, asset identifiers and completion dates | Internal |
| Equipment_Inventory.xlsx | Synthetic equipment IDs, locations and maintenance status | Internal |
| Operations_SOP.pdf | Mock routine process instructions | Internal |
| Shift_Handover.md | Fictional shift notes and operational issues | Confidential |
| Service_Status_Report.csv | Synthetic service health and incident references | Confidential |

Use clearly labelled fictitious records, invented IDs and non-operational examples. Do not store real personal information, production credentials, API keys, private keys or unsanitised system exports in this inventory. Keep controlled test data recoverable and restrict access according to its modeled sensitivity.

## 6. Network Placement and Dependencies

**Assigned network:** Operations — 10.10.40.0/24.

| Dependency or integration | Approved purpose / requirement |
| --- | --- |
| VM01 | Approved network access. |
| VM06 | Approved shared services; Linux domain integration not confirmed. |
| VM08 | Linux event collection. |

These are logical dependencies. Verify actual Azure NSGs, effective routes, appliance policies and service-level permissions before treating any path as available. The final firewall rule matrix belongs in the network security documentation.

## 7. Security Controls

- Use named least-privilege Linux accounts and protect administrative access.
- Restrict operations files and approved service paths.
- Apply patching and monitor authentication and relevant file activity.
- Retain a recoverable baseline and use synthetic operational content.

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
| Likelihood | 3/5 |
| Impact | 4/5 |
| Inherent risk | **12/25 — High** |
| Rating rationale | Routine operational access has a moderate likelihood assumption; disruption or manipulation of workflow data could have a major modeled impact. |
| Residual risk | TBD after implementation and evidence-based control validation |

### Key risk scenarios

| Risk | Potential consequence | Planned treatment |
| --- | --- | --- |
| Unauthorised file access | Exposure of operational procedures or status | File permissions and monitoring |
| Data alteration | Incorrect operational tracking or maintenance decisions | Controlled write access and integrity checks |
| Endpoint downtime | Loss of representative operational workflow | Recovery copy and documented dependencies |

Risk scores are comparative planning judgements for the fictional enterprise. They do not establish whether a host is authorised for testing.

## 9. Testing Scope and Validation Plan

### Authorised scope

Candidate departmental target following approved lab scope revision; use isolated or cloned endpoint and synthetic operational evidence.

The original approved architecture targets VM11 only. Expansion to departmental user VMs is a proposed design change, not an already authorised execution path. Before expansion, document scope, owners, allowed actions, containment, protected assets, test data, stop conditions and recovery evidence. Use only owned lab systems and ensure tests cannot reach unrelated resources.

### Planned validation matrix

| Test ID | Verification | Expected result | Status |
| --- | --- | --- | --- |
| VM05-T01 | Verify approved connectivity | Only designated operational service paths succeed. | Not run |
| VM05-T02 | Check Linux file permissions | Authorised user accesses designated records; unrelated user denied. | Not run |
| VM05-T03 | Confirm event ingestion | Representative Linux authentication or file event visible in VM08. | Not run |

Record actual outcomes, timestamps, relevant log references and any deviations after testing. Never describe a test as passed without evidence.

## 10. Screenshot Evidence

### Screenshot 1: Linux workstation overview

**Screenshot:**  
*Insert a redacted screenshot here after implementation.*

**Explanation:**  
Show hostname, OS and assigned network. Record what the screenshot demonstrates, the corresponding test or configuration reference and any relevant limitation. Do not expose credentials or real personal information.

### Screenshot 2: Operations file inventory

**Screenshot:**  
*Insert a redacted screenshot here after implementation.*

**Explanation:**  
Show fictional operational records and file permissions. Record what the screenshot demonstrates, the corresponding test or configuration reference and any relevant limitation. Do not expose credentials or real personal information.

### Screenshot 3: Linux monitoring evidence

**Screenshot:**  
*Insert a redacted screenshot here after implementation.*

**Explanation:**  
Show a representative event in Wazuh. Record what the screenshot demonstrates, the corresponding test or configuration reference and any relevant limitation. Do not expose credentials or real personal information.

## 11. Conclusion and Summary

VM05 provides the operations department workstation function in the planned MineNet V1 environment. Its provisional inherent risk rating is **High (12/25)**, reflecting its expected role and potential business/security impact. The synthetic document inventory, proposed specifications and planned security validations provide the basis for implementation, monitoring and future controlled evaluation. Deployment, evidence collection and residual-risk reassessment remain outstanding.

## 12. Appendix A - Asset Record and Evidence Checklist

### A.1 Asset record

| Field | Value |
| --- | --- |
| Asset ID | VM05 |
| Proposed hostname | mn-ops01 |
| Owner/function | Operations |
| Zone | Operations — 10.10.40.0/24 |
| Risk rating | High — 12/25 |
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

