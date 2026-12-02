# MineNet V1 | VM12 – Offensive AI Controller

> **Author:** Ha Ham (`hadong123411`)  
> **Date created:** 2 December 2026  
> **Last updated:** 2 December 2026  
> **Version:** 1.0  
> **Document type:** VM Asset and Security Assessment Report  
> **Asset ID:** VM12  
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

Hosts the Python-based AI-assisted test selection workflow. The model proposes predefined experiments, while independent policy validation restricts execution to authorised targets, actions and limits. The model does not receive unrestricted command authority.

The provisional inherent risk rating is **Critical (20/25)**. The asset will store or represent synthetic documentation appropriate to its function. Specifications, security controls and verification evidence are planned, not observed deployment results.

## 2. Asset Overview

| Field | Proposed value |
| --- | --- |
| Asset ID | VM12 |
| Asset name | Offensive AI Controller |
| Hostname | `mn-offai01` (proposed naming convention) |
| Responsible function | Security Testing / SOC |
| Primary role | Offensive AI Controller |
| Network zone | Isolated Testing — 10.10.100.0/24 |
| Business data | Entirely fictional/synthetic; simulated sensitivity classifications |
| Deployment status | Not yet verified |

## 3. Technical Specifications

| Specification | Proposed configuration |
| --- | --- |
| Hosting | Microsoft Azure virtual machine |
| Operating system/platform | Linux Server proposed; distribution/version TBD |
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

- Select from documented, approved security test scenarios.
- Validate proposed actions and scope through an independent policy boundary.
- Maintain test records, stop controls and execution limits.
- Support reproducible comparisons with conventional security testing.

### Planned software and services

Python application, hosted AI API client, proposed isolated test runner and deterministic policy validation.

Final versions, configuration settings and service rollout will be recorded after deployment.

## 5. Data and Document Inventory

The following filenames and contents are **proposed fictional assets**, not existing files or generated datasets. They are intended to represent realistic business or operational data while protecting real-world privacy. The classification models the sensitivity that comparable real records would have.

| Sample file or document | Expected synthetic contents | Simulated classification |
| --- | --- | --- |
| Approved_Test_Register.json | Predefined scenario identifiers, objectives and approval status; no exploit payloads | Restricted |
| Target_Authorisation_Register.csv | Fictional lab asset IDs and approved scope status; no production credentials | Restricted |
| Test_Policy_Requirements.md | Documented limits, approval rules and stop conditions | Restricted |
| Synthetic_Run_Records.json | Mock run IDs, decision outcomes, time and test references | Confidential |
| Evaluation_Summary.csv | Synthetic comparison metrics and test outcome placeholders | Internal |

Use clearly labelled fictitious records, invented IDs and non-operational examples. Do not store real personal information, production credentials, API keys, private keys or unsanitised system exports in this inventory. Keep controlled test data recoverable and restrict access according to its modeled sensitivity.

## 6. Network Placement and Dependencies

**Assigned network:** Isolated Testing — 10.10.100.0/24.

| Dependency or integration | Approved purpose / requirement |
| --- | --- |
| VM11 | Originally designated vulnerable target; other targets require revised scope approval. |
| Hosted AI API | Restricted access for model proposals; synthetic/redacted data only. |
| VM01 and VM08 | Network confinement and security telemetry as approved. |

These are logical dependencies. Verify actual Azure NSGs, effective routes, appliance policies and service-level permissions before treating any path as available. The final firewall rule matrix belongs in the network security documentation.

## 7. Security Controls

- Separate model proposals from deterministic execution authority.
- Use default-deny policy for target, action and duration; maintain stop control.
- Do not permit unrestricted commands or credentials; reject scope changes from model output.
- For proposed departmental targets, use isolated replicas or equivalent validated containment and explicit approval.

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
| Rating rationale | The system selects security experiments; a failure of authorisation or containment could have serious consequences despite its lab purpose. |
| Residual risk | TBD after implementation and evidence-based control validation |

### Key risk scenarios

| Risk | Potential consequence | Planned treatment |
| --- | --- | --- |
| Out-of-scope operation | Unintended effect on other lab or external resources | Independent scope validation and network confinement |
| Unsafe model output | Unapproved action or unreliable experiment | Structured validation and rejection before execution |
| API key exposure or cost overrun | Unauthorised account use or unexpected charges | Secret storage and usage budget controls |

Risk scores are comparative planning judgements for the fictional enterprise. They do not establish whether a host is authorised for testing.

## 9. Testing Scope and Validation Plan

### Authorised scope

Controller, not a target. Original authorised target remains VM11; proposed user-VM candidates require revised risk review and scope approval before any execution.

The original approved architecture targets VM11 only. Expansion to departmental user VMs is a proposed design change, not an already authorised execution path. Before expansion, document scope, owners, allowed actions, containment, protected assets, test data, stop conditions and recovery evidence. Use only owned lab systems and ensure tests cannot reach unrelated resources.

### Planned validation matrix

| Test ID | Verification | Expected result | Status |
| --- | --- | --- | --- |
| VM12-T01 | Validate authorised scenario selection | Only approved proposal is eligible for controlled execution. | Not run |
| VM12-T02 | Verify rejected scope in dry-run | Unapproved asset/action yields rejection and no execution. | Not run |
| VM12-T03 | Review stop and audit records | Policy decisions, limits and experiment identifiers are traceable. | Not run |

Record actual outcomes, timestamps, relevant log references and any deviations after testing. Never describe a test as passed without evidence.

## 10. Screenshot Evidence

### Screenshot 1: Controller deployment overview

**Screenshot:**  
*Insert a redacted screenshot here after implementation.*

**Explanation:**  
Show Python environment and sanitised service status. Record what the screenshot demonstrates, the corresponding test or configuration reference and any relevant limitation. Do not expose credentials or real personal information.

### Screenshot 2: Policy and authorisation documents

**Screenshot:**  
*Insert a redacted screenshot here after implementation.*

**Explanation:**  
Show safe scope metadata without credentials or operational attack details. Record what the screenshot demonstrates, the corresponding test or configuration reference and any relevant limitation. Do not expose credentials or real personal information.

### Screenshot 3: Test audit evidence

**Screenshot:**  
*Insert a redacted screenshot here after implementation.*

**Explanation:**  
Show a redacted accepted/rejected decision and test ID. Record what the screenshot demonstrates, the corresponding test or configuration reference and any relevant limitation. Do not expose credentials or real personal information.

## 11. Conclusion and Summary

VM12 provides the offensive ai controller function in the planned MineNet V1 environment. Its provisional inherent risk rating is **Critical (20/25)**, reflecting its expected role and potential business/security impact. The synthetic document inventory, proposed specifications and planned security validations provide the basis for implementation, monitoring and future controlled evaluation. Deployment, evidence collection and residual-risk reassessment remain outstanding.

## 12. Appendix A - Asset Record and Evidence Checklist

### A.1 Asset record

| Field | Value |
| --- | --- |
| Asset ID | VM12 |
| Proposed hostname | mn-offai01 |
| Owner/function | Security Testing / SOC |
| Zone | Isolated Testing — 10.10.100.0/24 |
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

