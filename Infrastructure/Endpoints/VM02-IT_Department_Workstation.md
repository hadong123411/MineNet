# MineNet V1 | VM02 – IT Department Workstation

> **Author:** Ha Dong (`hadong123411`)  
> **Date created:** 2 December 2026  
> **Last updated:** 2 December 2026  
> **Version:** 1.0  
> **Document type:** VM Asset and Security Assessment Report  
> **Asset ID:** VM02  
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

Representative administrative workstation for technical support, controlled system management and enterprise service validation. It models the elevated business importance of an IT endpoint without granting unrestricted privileges to ordinary users.

The provisional inherent risk rating is **High (16/25)**. The asset will store or represent synthetic documentation appropriate to its function. Specifications, security controls and verification evidence are planned, not observed deployment results.

## 2. Asset Overview

| Field | Proposed value |
| --- | --- |
| Asset ID | VM02 |
| Asset name | IT Department Workstation |
| Hostname | `mn-it01` (proposed naming convention) |
| Responsible function | IT Department |
| Primary role | IT Department Workstation |
| Network zone | IT — 10.10.10.0/24 |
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

- Authenticate to the domain via VM06.
- Access authorised IT shares and approved administration tools.
- Maintain fictional asset and support records.
- Generate Windows event and Sysmon telemetry.

### Planned software and services

Windows 11, domain client, Sysmon, Wazuh agent, approved administration utilities.

Final versions, configuration settings and service rollout will be recorded after deployment.

## 5. Data and Document Inventory

The following filenames and contents are **proposed fictional assets**, not existing files or generated datasets. They are intended to represent realistic business or operational data while protecting real-world privacy. The classification models the sensitivity that comparable real records would have.

| Sample file or document | Expected synthetic contents | Simulated classification |
| --- | --- | --- |
| IT_Asset_Inventory.csv | Synthetic asset IDs, hostnames, departments and lifecycle statuses | Internal |
| Support_Tickets.xlsx | Fictional incidents, status, priorities and technician notes | Internal |
| Change_Requests.docx | Sample requested changes and approval history | Internal |
| Access_Review_Register.xlsx | Fictional users, roles and review decisions; no credentials | Restricted |
| Incident_Handover.pdf | Mock internal support and escalation procedures | Internal |

Use clearly labelled fictitious records, invented IDs and non-operational examples. Do not store real personal information, production credentials, API keys, private keys or unsanitised system exports in this inventory. Keep controlled test data recoverable and restrict access according to its modeled sensitivity.

## 6. Network Placement and Dependencies

**Assigned network:** IT — 10.10.10.0/24.

| Dependency or integration | Approved purpose / requirement |
| --- | --- |
| VM06 | DNS, domain authentication, Group Policy and authorised SMB. |
| VM01 | Approved management and network access. |
| VM08 | Windows and Sysmon monitoring. |

These are logical dependencies. Verify actual Azure NSGs, effective routes, appliance policies and service-level permissions before treating any path as available. The final firewall rule matrix belongs in the network security documentation.

## 7. Security Controls

- Separate standard user and privileged administration identities.
- Restrict local administrator rights and authorised management destinations.
- Apply approved GPOs, patching and endpoint monitoring.
- Treat all synthetic documents and privileged-role metadata as controlled lab data.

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
| Rating rationale | The workstation represents a valuable administrative role; the possibility of privilege misuse increases impact, even with synthetic data. |
| Residual risk | TBD after implementation and evidence-based control validation |

### Key risk scenarios

| Risk | Potential consequence | Planned treatment |
| --- | --- | --- |
| Unauthorised privileged access | Possible wider impact on managed systems | Separate admin roles and least privilege |
| Exposure of IT records | Disclosure of fictional topology or access details | Restricted shares and redaction |
| Endpoint interruption | Reduced support and administrative capability | Recovery baseline and documented access alternatives |

Risk scores are comparative planning judgements for the fictional enterprise. They do not establish whether a host is authorised for testing.

## 9. Testing Scope and Validation Plan

### Authorised scope

Candidate departmental target only after scope approval. Use an isolated clone or equivalent constrained test path, with no live privileged credentials or access to protected management assets.

The original approved architecture targets VM11 only. Expansion to departmental user VMs is a proposed design change, not an already authorised execution path. Before expansion, document scope, owners, allowed actions, containment, protected assets, test data, stop conditions and recovery evidence. Use only owned lab systems and ensure tests cannot reach unrelated resources.

### Planned validation matrix

| Test ID | Verification | Expected result | Status |
| --- | --- | --- | --- |
| VM02-T01 | Domain join and sign-in | Approved account authenticates and intended GPO is applied. | Not run |
| VM02-T02 | Check role separation | Standard account cannot perform privileged actions without authorisation. | Not run |
| VM02-T03 | Verify documents and telemetry | Authorised file access works and expected endpoint events reach VM08. | Not run |

Record actual outcomes, timestamps, relevant log references and any deviations after testing. Never describe a test as passed without evidence.

## 10. Screenshot Evidence

### Screenshot 1: Windows system and domain membership

**Screenshot:**  
*Insert a redacted screenshot here after implementation.*

**Explanation:**  
Show hostname, OS, domain join and approved identity settings. Record what the screenshot demonstrates, the corresponding test or configuration reference and any relevant limitation. Do not expose credentials or real personal information.

### Screenshot 2: IT synthetic document inventory

**Screenshot:**  
*Insert a redacted screenshot here after implementation.*

**Explanation:**  
Show example files with fictional records only. Record what the screenshot demonstrates, the corresponding test or configuration reference and any relevant limitation. Do not expose credentials or real personal information.

### Screenshot 3: Wazuh or Sysmon evidence

**Screenshot:**  
*Insert a redacted screenshot here after implementation.*

**Explanation:**  
Show a representative endpoint event and test identifier. Record what the screenshot demonstrates, the corresponding test or configuration reference and any relevant limitation. Do not expose credentials or real personal information.

## 11. Conclusion and Summary

VM02 provides the it department workstation function in the planned MineNet V1 environment. Its provisional inherent risk rating is **High (16/25)**, reflecting its expected role and potential business/security impact. The synthetic document inventory, proposed specifications and planned security validations provide the basis for implementation, monitoring and future controlled evaluation. Deployment, evidence collection and residual-risk reassessment remain outstanding.

## 12. Appendix A - Asset Record and Evidence Checklist

### A.1 Asset record

| Field | Value |
| --- | --- |
| Asset ID | VM02 |
| Proposed hostname | mn-it01 |
| Owner/function | IT Department |
| Zone | IT — 10.10.10.0/24 |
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

