# MineNet V1 | VM06 – Windows Server and Active Directory

> **Author:** Ha Dong (`hadong123411`)  
> **Date created:** 2 December 2026  
> **Last updated:** 2 December 2026  
> **Version:** 1.0  
> **Document type:** VM Asset and Security Assessment Report  
> **Asset ID:** VM06  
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

Centralises identity, DNS, Group Policy and shared file services. VM06 underpins the enterprise domain and departmental permissions, making it a critical dependency for Windows endpoints and approved shared-resource access.

The provisional inherent risk rating is **Critical (20/25)**. The asset will store or represent synthetic documentation appropriate to its function. Specifications, security controls and verification evidence are planned, not observed deployment results.

## 2. Asset Overview

| Field | Proposed value |
| --- | --- |
| Asset ID | VM06 |
| Asset name | Windows Server and Active Directory |
| Hostname | `mn-dc01` (proposed naming convention) |
| Responsible function | IT Infrastructure / Identity Administration |
| Primary role | Windows Server and Active Directory |
| Network zone | Shared Server — 10.10.60.0/24 |
| Business data | Entirely fictional/synthetic; simulated sensitivity classifications |
| Deployment status | Not yet verified |

## 3. Technical Specifications

| Specification | Proposed configuration |
| --- | --- |
| Hosting | Microsoft Azure virtual machine |
| Operating system/platform | Windows Server; edition, version and licence TBD |
| vCPU | 2 |
| Memory | 8 GB |
| Managed disk budget | 128 GB initial provisioned capacity; validate OS/image requirements |
| Compute tier | Lab-sized pay-as-you-go; exact Azure SKU and region TBD |
| IP allocation | Private IP, final host address TBD; public exposure only where separately approved |
| Availability | Single instance for V1; recovery planning instead of HA |
| Sizing status | Planning estimate; validate compatibility, capacity, licensing and cost |

Sizing is an initial planning assumption, not a minimum vendor requirement or confirmed resource allocation. Increase capacity if workload, OS image, logging volume or storage requires it.

## 4. Functions and Installed Services

### Primary functions

- Host AD DS, DNS and domain objects.
- Maintain organisational units, users, computer accounts and security groups.
- Apply approved Group Policies.
- Provide departmental SMB shares with appropriate share and NTFS permissions.

### Planned software and services

AD DS, DNS Server, Group Policy Management, SMB, Sysmon, Wazuh agent.

Final versions, configuration settings and service rollout will be recorded after deployment.

## 5. Data and Document Inventory

The following filenames and contents are **proposed fictional assets**, not existing files or generated datasets. They are intended to represent realistic business or operational data while protecting real-world privacy. The classification models the sensitivity that comparable real records would have.

| Sample file or document | Expected synthetic contents | Simulated classification |
| --- | --- | --- |
| Departmental_User_Register.csv | Fictional directory users, roles, department and enabled status; no passwords | Restricted |
| Security_Group_Matrix.xlsx | Synthetic group memberships and resource permissions | Restricted |
| GPO_Change_Register.xlsx | Mock policy identifiers, purpose and change approvals | Internal |
| Departmental_Share_Register.csv | Share names, fictional owners and approved role mappings | Restricted |
| Shared_Document_Samples/ | Synthetic IT, HR, Finance and Operations sample files with segregated permissions | Restricted |

Use clearly labelled fictitious records, invented IDs and non-operational examples. Do not store real personal information, production credentials, API keys, private keys or unsanitised system exports in this inventory. Keep controlled test data recoverable and restrict access according to its modeled sensitivity.

## 6. Network Placement and Dependencies

**Assigned network:** Shared Server — 10.10.60.0/24.

| Dependency or integration | Approved purpose / requirement |
| --- | --- |
| VM01 | Required domain/DNS and authorised administrative paths. |
| VM02–VM04 | Domain-joined Windows clients; VM05 integration optional. |
| VM08 | Identity and server telemetry. |
| Protected backup storage | Directory-aware recovery and shared-file recovery. |

These are logical dependencies. Verify actual Azure NSGs, effective routes, appliance policies and service-level permissions before treating any path as available. The final firewall rule matrix belongs in the network security documentation.

## 7. Security Controls

- Restrict privileged groups and separate ordinary user identities.
- Enforce group-based share and NTFS restrictions; audit changes.
- Protect directory data and backups; do not export password material.
- Exclude identity services and required paths from disruptive AI responses.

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
| Rating rationale | Central identity and shared services create high systemic impact, and identity configuration errors are a plausible pre-control exposure. |
| Residual risk | TBD after implementation and evidence-based control validation |

### Key risk scenarios

| Risk | Potential consequence | Planned treatment |
| --- | --- | --- |
| Directory compromise | Widespread loss of authentication and authorisation integrity | Privilege separation and protected administration |
| DNS or domain outage | Dependency failure for enterprise endpoints | Supported recovery procedure and testing |
| Over-permissive shares | Cross-department document exposure | Effective permission tests and access review |

Risk scores are comparative planning judgements for the fictional enterprise. They do not establish whether a host is authorised for testing.

## 9. Testing Scope and Validation Plan

### Authorised scope

Protected infrastructure, excluded from offensive targeting in the revised departmental test proposal. Validate identity and access controls through authorised non-disruptive tests.

The original approved architecture targets VM11 only. Expansion to departmental user VMs is a proposed design change, not an already authorised execution path. Before expansion, document scope, owners, allowed actions, containment, protected assets, test data, stop conditions and recovery evidence. Use only owned lab systems and ensure tests cannot reach unrelated resources.

### Planned validation matrix

| Test ID | Verification | Expected result | Status |
| --- | --- | --- | --- |
| VM06-T01 | Verify domain services | Representative client joins and authenticates successfully. | Not run |
| VM06-T02 | Verify group-based file access | Permitted departmental access works; unrelated role denied. | Not run |
| VM06-T03 | Test monitoring and recovery | Relevant identity events recorded; supported recovery procedure verified. | Not run |

Record actual outcomes, timestamps, relevant log references and any deviations after testing. Never describe a test as passed without evidence.

## 10. Screenshot Evidence

### Screenshot 1: Server roles and domain overview

**Screenshot:**  
*Insert a redacted screenshot here after implementation.*

**Explanation:**  
Show installed roles and fictional domain settings. Record what the screenshot demonstrates, the corresponding test or configuration reference and any relevant limitation. Do not expose credentials or real personal information.

### Screenshot 2: OUs, groups and share permissions

**Screenshot:**  
*Insert a redacted screenshot here after implementation.*

**Explanation:**  
Show representative synthetic directory structure and authorised share access. Record what the screenshot demonstrates, the corresponding test or configuration reference and any relevant limitation. Do not expose credentials or real personal information.

### Screenshot 3: Identity event or recovery evidence

**Screenshot:**  
*Insert a redacted screenshot here after implementation.*

**Explanation:**  
Show redacted authentication evidence or verified recovery record. Record what the screenshot demonstrates, the corresponding test or configuration reference and any relevant limitation. Do not expose credentials or real personal information.

## 11. Conclusion and Summary

VM06 provides the windows server and active directory function in the planned MineNet V1 environment. Its provisional inherent risk rating is **Critical (20/25)**, reflecting its expected role and potential business/security impact. The synthetic document inventory, proposed specifications and planned security validations provide the basis for implementation, monitoring and future controlled evaluation. Deployment, evidence collection and residual-risk reassessment remain outstanding.

## 12. Appendix A - Asset Record and Evidence Checklist

### A.1 Asset record

| Field | Value |
| --- | --- |
| Asset ID | VM06 |
| Proposed hostname | mn-dc01 |
| Owner/function | IT Infrastructure / Identity Administration |
| Zone | Shared Server — 10.10.60.0/24 |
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

