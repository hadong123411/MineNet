# MineNet V1 | VM10 – Secure Web Application Server

> **Author:** Ha Dong (`hadong123411`)  
> **Date created:** 2 December 2026  
> **Last updated:** 2 December 2026  
> **Version:** 1.0  
> **Document type:** VM Asset and Security Assessment Report  
> **Asset ID:** VM10  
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

Hosts the secure enterprise web application using Flask and Nginx. It models a controlled application service in a DMZ with strictly defined internal dependencies and demonstrates application hardening and monitoring.

The provisional inherent risk rating is **High (16/25)**. The asset will store or represent synthetic documentation appropriate to its function. Specifications, security controls and verification evidence are planned, not observed deployment results.

## 2. Asset Overview

| Field | Proposed value |
| --- | --- |
| Asset ID | VM10 |
| Asset name | Secure Web Application Server |
| Hostname | `mn-web01` (proposed naming convention) |
| Responsible function | Application Services / IT |
| Primary role | Secure Web Application Server |
| Network zone | DMZ — 10.10.80.0/24 |
| Business data | Entirely fictional/synthetic; simulated sensitivity classifications |
| Deployment status | Not yet verified |

## 3. Technical Specifications

| Specification | Proposed configuration |
| --- | --- |
| Hosting | Microsoft Azure virtual machine |
| Operating system/platform | Ubuntu Server; version TBD |
| vCPU | 2 |
| Memory | 2 GB |
| Managed disk budget | 64 GB initial provisioned capacity; validate OS/image requirements |
| Compute tier | Lab-sized pay-as-you-go; exact Azure SKU and region TBD |
| IP allocation | Private IP, final host address TBD; public exposure only where separately approved |
| Availability | Single instance for V1; recovery planning instead of HA |
| Sizing status | Planning estimate; validate compatibility, capacity, licensing and cost |

Sizing is an initial planning assumption, not a minimum vendor requirement or confirmed resource allocation. Increase capacity if workload, OS image, logging volume or storage requires it.

## 4. Functions and Installed Services

### Primary functions

- Serve the intended secure Flask application through Nginx.
- Provide approved synthetic business content.
- Enforce application authentication and access control where required.
- Generate web and application logs for investigation.

### Planned software and services

Ubuntu Server, Flask, Nginx, Wazuh agent; TLS and database connectivity as designed.

Final versions, configuration settings and service rollout will be recorded after deployment.

## 5. Data and Document Inventory

The following filenames and contents are **proposed fictional assets**, not existing files or generated datasets. They are intended to represent realistic business or operational data while protecting real-world privacy. The classification models the sensitivity that comparable real records would have.

| Sample file or document | Expected synthetic contents | Simulated classification |
| --- | --- | --- |
| Application_Service_Catalogue.md | Synthetic service descriptions and user roles | Internal |
| Synthetic_Service_Requests.json | Fictional requests, statuses and references | Confidential |
| Application_Access_Matrix.xlsx | Mock roles and approved application actions | Restricted |
| Application_Release_Notes.md | Planned features, changes and remediation history | Internal |
| Sanitised_Web_Events.json | Synthetic request and application event examples | Confidential |

Use clearly labelled fictitious records, invented IDs and non-operational examples. Do not store real personal information, production credentials, API keys, private keys or unsanitised system exports in this inventory. Keep controlled test data recoverable and restrict access according to its modeled sensitivity.

## 6. Network Placement and Dependencies

**Assigned network:** DMZ — 10.10.80.0/24.

| Dependency or integration | Approved purpose / requirement |
| --- | --- |
| VM01 | Controlled DMZ connectivity and published access if explicitly approved. |
| VM07 | Approved database dependency if implemented; no broad database access. |
| VM08 | Application and system telemetry. |

These are logical dependencies. Verify actual Azure NSGs, effective routes, appliance policies and service-level permissions before treating any path as available. The final firewall rule matrix belongs in the network security documentation.

## 7. Security Controls

- Restrict exposed services and administrative access; keep secrets outside code.
- Implement input validation, access controls and secure configuration.
- Use synthetic data and sanitised logs; avoid retaining sensitive payloads.
- Separate secure application from vulnerable VM11 and test changes in a controlled environment.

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
| Rating rationale | DMZ exposure and application complexity increase assumed likelihood; compromised business functionality or data has major impact. |
| Residual risk | TBD after implementation and evidence-based control validation |

### Key risk scenarios

| Risk | Potential consequence | Planned treatment |
| --- | --- | --- |
| Application security flaw | Unauthorised access or modification of modeled data | Secure implementation and validation |
| Excessive DMZ connectivity | Unnecessary access to internal services | Explicit dependency routes and restrictive rules |
| Application outage | Service unavailability | Recovery procedures and baseline validation |

Risk scores are comparative planning judgements for the fictional enterprise. They do not establish whether a host is authorised for testing.

## 9. Testing Scope and Validation Plan

### Authorised scope

Not a designated offensive target in the current baseline. Only approved non-disruptive application validation or an isolated replica after explicit scope approval.

The original approved architecture targets VM11 only. Expansion to departmental user VMs is a proposed design change, not an already authorised execution path. Before expansion, document scope, owners, allowed actions, containment, protected assets, test data, stop conditions and recovery evidence. Use only owned lab systems and ensure tests cannot reach unrelated resources.

### Planned validation matrix

| Test ID | Verification | Expected result | Status |
| --- | --- | --- | --- |
| VM10-T01 | Verify application availability | Approved client receives intended service response. | Not run |
| VM10-T02 | Validate role and input handling | Unauthorised actions rejected; approved functionality works. | Not run |
| VM10-T03 | Check DMZ boundaries and logs | Only approved paths exist and relevant events arrive at VM08. | Not run |

Record actual outcomes, timestamps, relevant log references and any deviations after testing. Never describe a test as passed without evidence.

## 10. Screenshot Evidence

### Screenshot 1: Nginx and Flask service overview

**Screenshot:**  
*Insert a redacted screenshot here after implementation.*

**Explanation:**  
Show intended secure app and service status. Record what the screenshot demonstrates, the corresponding test or configuration reference and any relevant limitation. Do not expose credentials or real personal information.

### Screenshot 2: Synthetic application content

**Screenshot:**  
*Insert a redacted screenshot here after implementation.*

**Explanation:**  
Show fictional records and approved user functionality. Record what the screenshot demonstrates, the corresponding test or configuration reference and any relevant limitation. Do not expose credentials or real personal information.

### Screenshot 3: Security validation evidence

**Screenshot:**  
*Insert a redacted screenshot here after implementation.*

**Explanation:**  
Show relevant access-control or monitoring test result. Record what the screenshot demonstrates, the corresponding test or configuration reference and any relevant limitation. Do not expose credentials or real personal information.

## 11. Conclusion and Summary

VM10 provides the secure web application server function in the planned MineNet V1 environment. Its provisional inherent risk rating is **High (16/25)**, reflecting its expected role and potential business/security impact. The synthetic document inventory, proposed specifications and planned security validations provide the basis for implementation, monitoring and future controlled evaluation. Deployment, evidence collection and residual-risk reassessment remain outstanding.

## 12. Appendix A - Asset Record and Evidence Checklist

### A.1 Asset record

| Field | Value |
| --- | --- |
| Asset ID | VM10 |
| Proposed hostname | mn-web01 |
| Owner/function | Application Services / IT |
| Zone | DMZ — 10.10.80.0/24 |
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

