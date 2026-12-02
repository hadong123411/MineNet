# MineNet V1 | VM11 – Vulnerable Web Application Target

> **Author:** Ha Dong (`hadong123411`)  
> **Date created:** 2 December 2026  
> **Last updated:** 2 December 2026  
> **Version:** 1.0  
> **Document type:** VM Asset and Security Assessment Report  
> **Asset ID:** VM11  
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

Provides the deliberately vulnerable application used for the original authorised MineNet security testing baseline. It is separate from the secure application and intended to generate traceable, controlled security events using entirely fictional data.

The provisional inherent risk rating is **High (15/25)**. The asset will store or represent synthetic documentation appropriate to its function. Specifications, security controls and verification evidence are planned, not observed deployment results.

## 2. Asset Overview

| Field | Proposed value |
| --- | --- |
| Asset ID | VM11 |
| Asset name | Vulnerable Web Application Target |
| Hostname | `mn-test01` (proposed naming convention) |
| Responsible function | Security Testing / SOC |
| Primary role | Vulnerable Web Application Target |
| Network zone | Isolated Testing — 10.10.100.0/24 |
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

- Host an intentionally vulnerable application only inside the approved test environment.
- Provide recoverable synthetic target content.
- Generate application and system evidence for authorised scenarios.
- Support repeatable evaluation against a known baseline.

### Planned software and services

Ubuntu Server, isolated test web application, Wazuh agent and application logging.

Final versions, configuration settings and service rollout will be recorded after deployment.

## 5. Data and Document Inventory

The following filenames and contents are **proposed fictional assets**, not existing files or generated datasets. They are intended to represent realistic business or operational data while protecting real-world privacy. The classification models the sensitivity that comparable real records would have.

| Sample file or document | Expected synthetic contents | Simulated classification |
| --- | --- | --- |
| Fictional_Test_User_Records.csv | Invented test accounts and role labels; no real credentials | Confidential |
| Synthetic_Test_Documents/ | Fictional sample business documents designed for test evidence | Confidential |
| Test_Scenario_Register.md | Approved scenario IDs, objectives and limits | Internal |
| Baseline_Data_Manifest.csv | Expected synthetic records, checksums and reset references | Internal |
| Lab_Event_Samples.json | Synthetic application events for controlled evaluation | Restricted |

Use clearly labelled fictitious records, invented IDs and non-operational examples. Do not store real personal information, production credentials, API keys, private keys or unsanitised system exports in this inventory. Keep controlled test data recoverable and restrict access according to its modeled sensitivity.

## 6. Network Placement and Dependencies

**Assigned network:** Isolated Testing — 10.10.100.0/24.

| Dependency or integration | Approved purpose / requirement |
| --- | --- |
| VM12 | Only approved test-controller communication within defined scope. |
| VM01 | Enforcement of testing-zone isolation. |
| VM08 | Approved telemetry collection path. |

These are logical dependencies. Verify actual Azure NSGs, effective routes, appliance policies and service-level permissions before treating any path as available. The final firewall rule matrix belongs in the network security documentation.

## 7. Security Controls

- No public exposure or uncontrolled connectivity to enterprise services.
- Use explicit approved test scope, synthetic data and a resettable baseline.
- Keep credentials and real business data outside the testing zone.
- Maintain stop control and log all approved test executions.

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
| Likelihood | 5/5 |
| Impact | 3/5 |
| Inherent risk | **15/25 — High** |
| Rating rationale | The application is intentionally vulnerable, so likelihood is assumed very high; impact is scored moderate because the design confines it to synthetic data and an isolated lab. |
| Residual risk | TBD after implementation and evidence-based control validation |

### Key risk scenarios

| Risk | Potential consequence | Planned treatment |
| --- | --- | --- |
| Intentionally vulnerable workload misused | Impact beyond intended test environment if containment fails | Isolate, restrict egress and verify boundaries |
| Test data altered or destroyed | Loss of repeatable evaluation baseline | Resettable synthetic data and integrity manifest |
| Incomplete telemetry | Experiment yields misleading findings | Validate logs before and after test |

Risk scores are comparative planning judgements for the fictional enterprise. They do not establish whether a host is authorised for testing.

## 9. Testing Scope and Validation Plan

### Authorised scope

Original designated authorised test target. Remains the reference target while departmental endpoint testing is evaluated and explicitly scoped.

The original approved architecture targets VM11 only. Expansion to departmental user VMs is a proposed design change, not an already authorised execution path. Before expansion, document scope, owners, allowed actions, containment, protected assets, test data, stop conditions and recovery evidence. Use only owned lab systems and ensure tests cannot reach unrelated resources.

### Planned validation matrix

| Test ID | Verification | Expected result | Status |
| --- | --- | --- | --- |
| VM11-T01 | Validate isolation | Only approved testing and monitoring paths are available; no public exposure. | Not run |
| VM11-T02 | Verify baseline recovery | Synthetic documents and application state return to known baseline. | Not run |
| VM11-T03 | Trace controlled experiment evidence | Expected test record and corresponding telemetry retained. | Not run |

Record actual outcomes, timestamps, relevant log references and any deviations after testing. Never describe a test as passed without evidence.

## 10. Screenshot Evidence

### Screenshot 1: Isolated VM placement

**Screenshot:**  
*Insert a redacted screenshot here after implementation.*

**Explanation:**  
Show VM11 network placement and absence of unintended public exposure. Record what the screenshot demonstrates, the corresponding test or configuration reference and any relevant limitation. Do not expose credentials or real personal information.

### Screenshot 2: Synthetic target file inventory

**Screenshot:**  
*Insert a redacted screenshot here after implementation.*

**Explanation:**  
Show fictional documents and baseline inventory. Record what the screenshot demonstrates, the corresponding test or configuration reference and any relevant limitation. Do not expose credentials or real personal information.

### Screenshot 3: Controlled experiment evidence

**Screenshot:**  
*Insert a redacted screenshot here after implementation.*

**Explanation:**  
Show a sanitised test ID, timestamps and observed alert. Record what the screenshot demonstrates, the corresponding test or configuration reference and any relevant limitation. Do not expose credentials or real personal information.

## 11. Conclusion and Summary

VM11 provides the vulnerable web application target function in the planned MineNet V1 environment. Its provisional inherent risk rating is **High (15/25)**, reflecting its expected role and potential business/security impact. The synthetic document inventory, proposed specifications and planned security validations provide the basis for implementation, monitoring and future controlled evaluation. Deployment, evidence collection and residual-risk reassessment remain outstanding.

## 12. Appendix A - Asset Record and Evidence Checklist

### A.1 Asset record

| Field | Value |
| --- | --- |
| Asset ID | VM11 |
| Proposed hostname | mn-test01 |
| Owner/function | Security Testing / SOC |
| Zone | Isolated Testing — 10.10.100.0/24 |
| Risk rating | High — 15/25 |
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

