# MineNet V1 | VM13 – Defensive AI Investigation and Response

> **Author:** Ha Dong (`hadong123411`)  
> **Date created:** 2 December 2026  
> **Last updated:** 2 December 2026  
> **Version:** 1.0  
> **Document type:** VM Asset and Security Assessment Report  
> **Asset ID:** VM13  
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

Provides a Python-based investigation workflow using a hosted AI API to interpret selected security events and propose responses. A separate deterministic policy engine evaluates each proposal before a restricted executor may act through validated OPNsense or Wazuh integrations.

The provisional inherent risk rating is **Critical (20/25)**. The asset will store or represent synthetic documentation appropriate to its function. Specifications, security controls and verification evidence are planned, not observed deployment results.

## 2. Asset Overview

| Field | Proposed value |
| --- | --- |
| Asset ID | VM13 |
| Asset name | Defensive AI Investigation and Response |
| Hostname | `mn-defai01` (proposed naming convention) |
| Responsible function | Security Operations |
| Primary role | Defensive AI Investigation and Response |
| Network zone | SOC — 10.10.50.0/24 |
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

- Review selected security alerts and synthesise investigation context.
- Propose structured, scoped response recommendations.
- Enforce protected-asset restrictions independently of the model.
- Record authorisation, outcome verification and rollback evidence.

### Planned software and services

Python application, hosted AI API client, deterministic response policy engine, restricted executor integrations (TBD).

Final versions, configuration settings and service rollout will be recorded after deployment.

## 5. Data and Document Inventory

The following filenames and contents are **proposed fictional assets**, not existing files or generated datasets. They are intended to represent realistic business or operational data while protecting real-world privacy. The classification models the sensitivity that comparable real records would have.

| Sample file or document | Expected synthetic contents | Simulated classification |
| --- | --- | --- |
| Synthetic_Incident_Cases.json | Fictional incident IDs, alert evidence and investigation context | Restricted |
| Response_Policy_Register.md | Approved action categories, protected asset requirements and review process | Restricted |
| Response_Decision_Audit.json | Synthetic model proposal, policy decision and audit event examples | Restricted |
| Incident_Review_Template.docx | Mock analyst investigation and response justification | Confidential |
| Response_Evaluation_Metrics.csv | Synthetic detection/containment timing and rollback outcome placeholders | Internal |

Use clearly labelled fictitious records, invented IDs and non-operational examples. Do not store real personal information, production credentials, API keys, private keys or unsanitised system exports in this inventory. Keep controlled test data recoverable and restrict access according to its modeled sensitivity.

## 6. Network Placement and Dependencies

**Assigned network:** SOC — 10.10.50.0/24.

| Dependency or integration | Approved purpose / requirement |
| --- | --- |
| VM08 | Selected Wazuh alert context and validated integration. |
| Hosted AI API | Redacted and minimal context for analysis. |
| VM01 / Wazuh | Narrowly authorised response execution; not unrestricted administration. |

These are logical dependencies. Verify actual Azure NSGs, effective routes, appliance policies and service-level permissions before treating any path as available. The final firewall rule matrix belongs in the network security documentation.

## 7. Security Controls

- Treat event text and model output as untrusted data.
- Require deterministic independent authorisation and protected-asset checks.
- Default to rejection or human review for uncertain/disruptive proposals.
- Require verification, bounded duration, audit trail and rollback for permitted actions.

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
| Rating rationale | The intended response authority creates high potential operational impact; untrusted inputs and execution integration increase inherent risk. |
| Residual risk | TBD after implementation and evidence-based control validation |

### Key risk scenarios

| Risk | Potential consequence | Planned treatment |
| --- | --- | --- |
| Incorrect or unsafe response | Disruption of essential services or legitimate user access | Policy gate, protected assets and reversible response |
| Prompt injection or malformed response | Misleading analysis or unauthorised proposal | Schema validation and independent policy checks |
| Exposure of security context/API secrets | Confidentiality breach or unauthorised usage | Minimal redacted data and separate secret storage |

Risk scores are comparative planning judgements for the fictional enterprise. They do not establish whether a host is authorised for testing.

## 9. Testing Scope and Validation Plan

### Authorised scope

Protected security orchestration service; not an offensive target. Validate with synthetic cases, dry-run policy rejection and narrowly authorised reversible response tests.

The original approved architecture targets VM11 only. Expansion to departmental user VMs is a proposed design change, not an already authorised execution path. Before expansion, document scope, owners, allowed actions, containment, protected assets, test data, stop conditions and recovery evidence. Use only owned lab systems and ensure tests cannot reach unrelated resources.

### Planned validation matrix

| Test ID | Verification | Expected result | Status |
| --- | --- | --- | --- |
| VM13-T01 | Validate structured alert analysis | Selected synthetic event receives traceable investigation output. | Not run |
| VM13-T02 | Check protected asset rejection | Disruptive or unauthorised proposal rejected and audited. | Not run |
| VM13-T03 | Verify approved reversible response | Authorised action is logged, verified and rolled back safely. | Not run |

Record actual outcomes, timestamps, relevant log references and any deviations after testing. Never describe a test as passed without evidence.

## 10. Screenshot Evidence

### Screenshot 1: Defensive service and integration overview

**Screenshot:**  
*Insert a redacted screenshot here after implementation.*

**Explanation:**  
Show sanitised application and alert integration status. Record what the screenshot demonstrates, the corresponding test or configuration reference and any relevant limitation. Do not expose credentials or real personal information.

### Screenshot 2: Policy and investigation evidence

**Screenshot:**  
*Insert a redacted screenshot here after implementation.*

**Explanation:**  
Show fictional case and accepted/rejected recommendation without secrets. Record what the screenshot demonstrates, the corresponding test or configuration reference and any relevant limitation. Do not expose credentials or real personal information.

### Screenshot 3: Response audit and rollback evidence

**Screenshot:**  
*Insert a redacted screenshot here after implementation.*

**Explanation:**  
Show a labelled verified action and rollback result when implemented. Record what the screenshot demonstrates, the corresponding test or configuration reference and any relevant limitation. Do not expose credentials or real personal information.

## 11. Conclusion and Summary

VM13 provides the defensive ai investigation and response function in the planned MineNet V1 environment. Its provisional inherent risk rating is **Critical (20/25)**, reflecting its expected role and potential business/security impact. The synthetic document inventory, proposed specifications and planned security validations provide the basis for implementation, monitoring and future controlled evaluation. Deployment, evidence collection and residual-risk reassessment remain outstanding.

## 12. Appendix A - Asset Record and Evidence Checklist

### A.1 Asset record

| Field | Value |
| --- | --- |
| Asset ID | VM13 |
| Proposed hostname | mn-defai01 |
| Owner/function | Security Operations |
| Zone | SOC — 10.10.50.0/24 |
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

