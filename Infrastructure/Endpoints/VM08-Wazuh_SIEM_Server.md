# MineNet V1 | VM08 – Wazuh SIEM Server

> **Author:** Ha Dong (`hadong123411`)  
> **Date created:** 2 December 2026  
> **Last updated:** 2 December 2026  
> **Version:** 1.0  
> **Document type:** VM Asset and Security Assessment Report  
> **Asset ID:** VM08  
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

Central collection and analysis platform for Windows, Linux, application and network security telemetry. It supports detection rules, alert correlation, file integrity monitoring, investigation and the planned defensive AI workflow.

The provisional inherent risk rating is **High (15/25)**. The asset will store or represent synthetic documentation appropriate to its function. Specifications, security controls and verification evidence are planned, not observed deployment results.

## 2. Asset Overview

| Field | Proposed value |
| --- | --- |
| Asset ID | VM08 |
| Asset name | Wazuh SIEM Server |
| Hostname | `mn-siem01` (proposed naming convention) |
| Responsible function | Security Operations |
| Primary role | Wazuh SIEM Server |
| Network zone | SOC — 10.10.50.0/24 |
| Business data | Entirely fictional/synthetic; simulated sensitivity classifications |
| Deployment status | Not yet verified |

## 3. Technical Specifications

| Specification | Proposed configuration |
| --- | --- |
| Hosting | Microsoft Azure virtual machine |
| Operating system/platform | Linux Server; supported distribution/version TBD |
| vCPU | 4 |
| Memory | 16 GB |
| Managed disk budget | 128 GB initial provisioned capacity; validate OS/image requirements |
| Compute tier | Lab-sized pay-as-you-go; exact Azure SKU and region TBD |
| IP allocation | Private IP, final host address TBD; public exposure only where separately approved |
| Availability | Single instance for V1; recovery planning instead of HA |
| Sizing status | Planning estimate; validate compatibility, capacity, licensing and cost |

Sizing is an initial planning assumption, not a minimum vendor requirement or confirmed resource allocation. Increase capacity if workload, OS image, logging volume or storage requires it.

## 4. Functions and Installed Services

### Primary functions

- Collect and correlate approved endpoint and infrastructure events.
- Host Wazuh central components for a small lab deployment.
- Support custom detection rules and investigation dashboards.
- Provide selected alert context to VM13 through a validated integration.

### Planned software and services

Wazuh manager, indexer and dashboard (planned single-node deployment), log integrations.

Final versions, configuration settings and service rollout will be recorded after deployment.

## 5. Data and Document Inventory

The following filenames and contents are **proposed fictional assets**, not existing files or generated datasets. They are intended to represent realistic business or operational data while protecting real-world privacy. The classification models the sensitivity that comparable real records would have.

| Sample file or document | Expected synthetic contents | Simulated classification |
| --- | --- | --- |
| Monitoring_Asset_Register.csv | Fictional monitored hosts, agent IDs and coverage status | Internal |
| Detection_Rule_Catalogue.md | Sanitised rule descriptions and intended detection objectives | Internal |
| Synthetic_Alert_Samples.json | Fictional events and alerts with test IDs and timestamps | Restricted |
| Incident_Case_Register.xlsx | Mock incident severity, case status and investigation notes | Restricted |
| Log_Retention_Policy.md | Proposed retention, redaction and evidence handling requirements | Internal |

Use clearly labelled fictitious records, invented IDs and non-operational examples. Do not store real personal information, production credentials, API keys, private keys or unsanitised system exports in this inventory. Keep controlled test data recoverable and restrict access according to its modeled sensitivity.

## 6. Network Placement and Dependencies

**Assigned network:** SOC — 10.10.50.0/24.

| Dependency or integration | Approved purpose / requirement |
| --- | --- |
| VM02–VM07, VM10–VM11 | Endpoint and service telemetry as configured. |
| VM01 and VM09 | Firewall and IDS log forwarding. |
| VM13 | Selected alert context and policy-governed investigation integration. |

These are logical dependencies. Verify actual Azure NSGs, effective routes, appliance policies and service-level permissions before treating any path as available. The final firewall rule matrix belongs in the network security documentation.

## 7. Security Controls

- Restrict dashboard and administrative access; separate analyst and administrator roles.
- Protect log integrity, retention and service credentials.
- Monitor ingestion health and verify event timestamps and coverage.
- Redact sensitive fields before sharing evidence or sending context to a hosted model.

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
| Impact | 5/5 |
| Inherent risk | **15/25 — High** |
| Rating rationale | Although restricted to the SOC, compromise or loss of this central evidence source has critical security impact. |
| Residual risk | TBD after implementation and evidence-based control validation |

### Key risk scenarios

| Risk | Potential consequence | Planned treatment |
| --- | --- | --- |
| Monitoring service unavailable | Loss of detection and investigation visibility | Monitor health and maintain recoverable configuration |
| Unauthorised access to log data | Disclosure of modeled security evidence | Restricted dashboard access and redaction |
| Unreliable alerts or missing telemetry | Incorrect investigation and response decisions | Detection tests and ingestion validation |

Risk scores are comparative planning judgements for the fictional enterprise. They do not establish whether a host is authorised for testing.

## 9. Testing Scope and Validation Plan

### Authorised scope

Protected monitoring infrastructure; not an offensive target. Test representative telemetry and alert quality without disrupting monitoring.

The original approved architecture targets VM11 only. Expansion to departmental user VMs is a proposed design change, not an already authorised execution path. Before expansion, document scope, owners, allowed actions, containment, protected assets, test data, stop conditions and recovery evidence. Use only owned lab systems and ensure tests cannot reach unrelated resources.

### Planned validation matrix

| Test ID | Verification | Expected result | Status |
| --- | --- | --- | --- |
| VM08-T01 | Verify agent and log ingestion | Representative expected sources report events. | Not run |
| VM08-T02 | Validate selected detection logic | Controlled event produces traceable alert; benign comparison recorded. | Not run |
| VM08-T03 | Validate selected alert forwarding | Approved context reaches VM13 without unnecessary sensitive data. | Not run |

Record actual outcomes, timestamps, relevant log references and any deviations after testing. Never describe a test as passed without evidence.

## 10. Screenshot Evidence

### Screenshot 1: Wazuh dashboard and VM overview

**Screenshot:**  
*Insert a redacted screenshot here after implementation.*

**Explanation:**  
Show service status and sanitised asset visibility. Record what the screenshot demonstrates, the corresponding test or configuration reference and any relevant limitation. Do not expose credentials or real personal information.

### Screenshot 2: Agent and data source inventory

**Screenshot:**  
*Insert a redacted screenshot here after implementation.*

**Explanation:**  
Show representative configured sources and coverage. Record what the screenshot demonstrates, the corresponding test or configuration reference and any relevant limitation. Do not expose credentials or real personal information.

### Screenshot 3: Detection and investigation evidence

**Screenshot:**  
*Insert a redacted screenshot here after implementation.*

**Explanation:**  
Show a labelled alert correlated to a controlled test. Record what the screenshot demonstrates, the corresponding test or configuration reference and any relevant limitation. Do not expose credentials or real personal information.

## 11. Conclusion and Summary

VM08 provides the wazuh siem server function in the planned MineNet V1 environment. Its provisional inherent risk rating is **High (15/25)**, reflecting its expected role and potential business/security impact. The synthetic document inventory, proposed specifications and planned security validations provide the basis for implementation, monitoring and future controlled evaluation. Deployment, evidence collection and residual-risk reassessment remain outstanding.

## 12. Appendix A - Asset Record and Evidence Checklist

### A.1 Asset record

| Field | Value |
| --- | --- |
| Asset ID | VM08 |
| Proposed hostname | mn-siem01 |
| Owner/function | Security Operations |
| Zone | SOC — 10.10.50.0/24 |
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

