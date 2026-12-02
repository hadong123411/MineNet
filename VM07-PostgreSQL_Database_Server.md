# MineNet V1 | VM07 – PostgreSQL Database Server

> **Author:** Ha Dong (`hadong123411`)  
> **Date created:** 2 December 2026  
> **Last updated:** 2 December 2026  
> **Version:** 1.0  
> **Document type:** VM Asset and Security Assessment Report  
> **Asset ID:** VM07  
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

Provides dedicated PostgreSQL services for synthetic enterprise records and application data. The separate Database Zone preserves an explicit trust boundary between business endpoints, application hosting and centralised data storage.

The provisional inherent risk rating is **Critical (20/25)**. The asset will store or represent synthetic documentation appropriate to its function. Specifications, security controls and verification evidence are planned, not observed deployment results.

## 2. Asset Overview

| Field | Proposed value |
| --- | --- |
| Asset ID | VM07 |
| Asset name | PostgreSQL Database Server |
| Hostname | `mn-db01` (proposed naming convention) |
| Responsible function | Database Administration / IT |
| Primary role | PostgreSQL Database Server |
| Network zone | Database — 10.10.70.0/24 |
| Business data | Entirely fictional/synthetic; simulated sensitivity classifications |
| Deployment status | Not yet verified |

## 3. Technical Specifications

| Specification | Proposed configuration |
| --- | --- |
| Hosting | Microsoft Azure virtual machine |
| Operating system/platform | Ubuntu Server; version TBD |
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

- Store and organise synthetic business data.
- Enforce database role and access restrictions.
- Provide approved application connectivity when configured.
- Support logical backups and restoration verification.

### Planned software and services

Ubuntu Server, PostgreSQL, Wazuh agent, pg_dump; Restic for appropriate file backup.

Final versions, configuration settings and service rollout will be recorded after deployment.

## 5. Data and Document Inventory

The following filenames and contents are **proposed fictional assets**, not existing files or generated datasets. They are intended to represent realistic business or operational data while protecting real-world privacy. The classification models the sensitivity that comparable real records would have.

| Sample file or document | Expected synthetic contents | Simulated classification |
| --- | --- | --- |
| schema.sql | Proposed synthetic enterprise schema and integrity constraints | Internal |
| seed_employees.csv | Fictional employee IDs and department references | Restricted |
| seed_transactions.csv | Synthetic transaction amounts and business references | Restricted |
| seed_assets.csv | Fictional asset and inventory records | Internal |
| database_role_matrix.xlsx | Mock database roles, ownership and permissions | Restricted |
| backup_restore_manifest.md | Backup metadata and recovery checks; no credentials or full sensitive exports | Internal |

Use clearly labelled fictitious records, invented IDs and non-operational examples. Do not store real personal information, production credentials, API keys, private keys or unsanitised system exports in this inventory. Keep controlled test data recoverable and restrict access according to its modeled sensitivity.

## 6. Network Placement and Dependencies

**Assigned network:** Database — 10.10.70.0/24.

| Dependency or integration | Approved purpose / requirement |
| --- | --- |
| VM01 | Restricted database network paths. |
| VM10 | Approved application-to-database dependency if implemented. |
| VM08 | Relevant system, database and authentication telemetry. |
| Protected storage | Database dumps and recovery records. |

These are logical dependencies. Verify actual Azure NSGs, effective routes, appliance policies and service-level permissions before treating any path as available. The final firewall rule matrix belongs in the network security documentation.

## 7. Security Controls

- Permit database access only from approved roles and source paths.
- Keep database credentials out of repository and documents.
- Use synthetic datasets and verify integrity constraints and backup recovery.
- Protect VM07 from unsolicited departmental testing and automated disruption.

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
| Rating rationale | Concentrated enterprise data makes confidentiality, integrity and availability critical; unvalidated application and role configuration increase inherent exposure. |
| Residual risk | TBD after implementation and evidence-based control validation |

### Key risk scenarios

| Risk | Potential consequence | Planned treatment |
| --- | --- | --- |
| Unauthorised database access | Exposure of central synthetic business records | Network allowlists, role permissions and audit |
| Data corruption or unauthorised changes | Loss of business-data integrity | Constraints, restricted writes and tested restoration |
| Database outage | Application or dependent service unavailable | Backups and recovery verification |

Risk scores are comparative planning judgements for the fictional enterprise. They do not establish whether a host is authorised for testing.

## 9. Testing Scope and Validation Plan

### Authorised scope

Protected service, not an authorised offensive target under the departmental endpoint proposal. Use controlled permission and restore tests; keep real services separate from endpoint test clones.

The original approved architecture targets VM11 only. Expansion to departmental user VMs is a proposed design change, not an already authorised execution path. Before expansion, document scope, owners, allowed actions, containment, protected assets, test data, stop conditions and recovery evidence. Use only owned lab systems and ensure tests cannot reach unrelated resources.

### Planned validation matrix

| Test ID | Verification | Expected result | Status |
| --- | --- | --- | --- |
| VM07-T01 | Validate approved role access | Authorised role connects and accesses only intended objects. | Not run |
| VM07-T02 | Verify constraints | Invalid synthetic records fail defined integrity checks. | Not run |
| VM07-T03 | Restore logical backup | Representative records and schema restored and verified. | Not run |

Record actual outcomes, timestamps, relevant log references and any deviations after testing. Never describe a test as passed without evidence.

## 10. Screenshot Evidence

### Screenshot 1: Database VM and service overview

**Screenshot:**  
*Insert a redacted screenshot here after implementation.*

**Explanation:**  
Show server identity, network placement and service status. Record what the screenshot demonstrates, the corresponding test or configuration reference and any relevant limitation. Do not expose credentials or real personal information.

### Screenshot 2: Synthetic schema and data inventory

**Screenshot:**  
*Insert a redacted screenshot here after implementation.*

**Explanation:**  
Show selected non-sensitive tables, fictional sample rows and roles. Record what the screenshot demonstrates, the corresponding test or configuration reference and any relevant limitation. Do not expose credentials or real personal information.

### Screenshot 3: Restore or permission evidence

**Screenshot:**  
*Insert a redacted screenshot here after implementation.*

**Explanation:**  
Show recorded results of a backup restoration or access test. Record what the screenshot demonstrates, the corresponding test or configuration reference and any relevant limitation. Do not expose credentials or real personal information.

## 11. Conclusion and Summary

VM07 provides the postgresql database server function in the planned MineNet V1 environment. Its provisional inherent risk rating is **Critical (20/25)**, reflecting its expected role and potential business/security impact. The synthetic document inventory, proposed specifications and planned security validations provide the basis for implementation, monitoring and future controlled evaluation. Deployment, evidence collection and residual-risk reassessment remain outstanding.

## 12. Appendix A - Asset Record and Evidence Checklist

### A.1 Asset record

| Field | Value |
| --- | --- |
| Asset ID | VM07 |
| Proposed hostname | mn-db01 |
| Owner/function | Database Administration / IT |
| Zone | Database — 10.10.70.0/24 |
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

