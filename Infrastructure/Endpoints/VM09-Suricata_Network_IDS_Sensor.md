# MineNet V1 | VM09 – Suricata Network IDS Sensor

> **Author:** Ha Dong (`hadong123411`)  
> **Date created:** 2 December 2026  
> **Last updated:** 2 December 2026  
> **Version:** 1.0  
> **Document type:** VM Asset and Security Assessment Report  
> **Asset ID:** VM09  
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

Provides network intrusion detection for traffic deliberately delivered to the sensor. VM09 is intended to complement endpoint logs with network observations and forward relevant IDS events to Wazuh.

The provisional inherent risk rating is **High (12/25)**. The asset will store or represent synthetic documentation appropriate to its function. Specifications, security controls and verification evidence are planned, not observed deployment results.

## 2. Asset Overview

| Field | Proposed value |
| --- | --- |
| Asset ID | VM09 |
| Asset name | Suricata Network IDS Sensor |
| Hostname | `mn-ids01` (proposed naming convention) |
| Responsible function | Security Operations / Network Security |
| Primary role | Suricata Network IDS Sensor |
| Network zone | SOC — 10.10.50.0/24 |
| Business data | Entirely fictional/synthetic; simulated sensitivity classifications |
| Deployment status | Not yet verified |

## 3. Technical Specifications

| Specification | Proposed configuration |
| --- | --- |
| Hosting | Microsoft Azure virtual machine |
| Operating system/platform | Linux Server; supported distribution/version TBD |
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

- Inspect approved network traffic delivered through the validated Azure design.
- Produce IDS events and network metadata.
- Support detection-rule review and sensor health monitoring.
- Forward relevant alerts to VM08.

### Planned software and services

Suricata, EVE JSON logging, approved log forwarding; Wazuh agent if required.

Final versions, configuration settings and service rollout will be recorded after deployment.

## 5. Data and Document Inventory

The following filenames and contents are **proposed fictional assets**, not existing files or generated datasets. They are intended to represent realistic business or operational data while protecting real-world privacy. The classification models the sensitivity that comparable real records would have.

| Sample file or document | Expected synthetic contents | Simulated classification |
| --- | --- | --- |
| Sensor_Coverage_Matrix.csv | Fictional zone and traffic observation coverage | Internal |
| IDS_Rule_Review.md | Sanitised rule descriptions, purpose and review status | Internal |
| Synthetic_EVE_Events.json | Mock IDS alert records and timestamps | Restricted |
| Sensor_Health_Register.xlsx | Synthetic sensor metrics and availability history | Internal |
| Traffic_Classification_Summary.md | Synthetic network event categories and observed protocol summaries | Confidential |

Use clearly labelled fictitious records, invented IDs and non-operational examples. Do not store real personal information, production credentials, API keys, private keys or unsanitised system exports in this inventory. Keep controlled test data recoverable and restrict access according to its modeled sensitivity.

## 6. Network Placement and Dependencies

**Assigned network:** SOC — 10.10.50.0/24.

| Dependency or integration | Approved purpose / requirement |
| --- | --- |
| Azure network and VM01 | Supported traffic delivery and validated visibility. |
| VM08 | Ingestion of relevant network alerts. |
| Approved lab traffic sources | Representative test and benign observations. |

These are logical dependencies. Verify actual Azure NSGs, effective routes, appliance policies and service-level permissions before treating any path as available. The final firewall rule matrix belongs in the network security documentation.

## 7. Security Controls

- Restrict sensor administration and avoid unnecessary packet retention.
- Use redacted/synthetic network captures in public evidence.
- Validate actual traffic delivery; subnet placement alone does not establish coverage.
- Monitor dropped events and alert quality; protect sensor availability.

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
| Rating rationale | The sensor is a restricted SOC component, but insufficient visibility or event integrity can materially weaken detection. |
| Residual risk | TBD after implementation and evidence-based control validation |

### Key risk scenarios

| Risk | Potential consequence | Planned treatment |
| --- | --- | --- |
| Incomplete visibility | Events not observed, creating detection blind spots | Validate supported delivery and coverage |
| Misclassification or noise | False positives or missed detections | Rule review and benign/test comparisons |
| Sensor data disclosure | Exposure of network metadata or captured contents | Restricted access and minimal retention |

Risk scores are comparative planning judgements for the fictional enterprise. They do not establish whether a host is authorised for testing.

## 9. Testing Scope and Validation Plan

### Authorised scope

Protected security sensor, not an offensive target. Verify telemetry using approved representative traffic and non-disruptive tests.

The original approved architecture targets VM11 only. Expansion to departmental user VMs is a proposed design change, not an already authorised execution path. Before expansion, document scope, owners, allowed actions, containment, protected assets, test data, stop conditions and recovery evidence. Use only owned lab systems and ensure tests cannot reach unrelated resources.

### Planned validation matrix

| Test ID | Verification | Expected result | Status |
| --- | --- | --- | --- |
| VM09-T01 | Validate traffic visibility | Known approved traffic is observed as expected. | Not run |
| VM09-T02 | Verify event forwarding | Representative IDS event appears in VM08. | Not run |
| VM09-T03 | Review sensor coverage | Observed versus expected traffic sources documented. | Not run |

Record actual outcomes, timestamps, relevant log references and any deviations after testing. Never describe a test as passed without evidence.

## 10. Screenshot Evidence

### Screenshot 1: Sensor service and interface overview

**Screenshot:**  
*Insert a redacted screenshot here after implementation.*

**Explanation:**  
Show approved deployment and relevant service status. Record what the screenshot demonstrates, the corresponding test or configuration reference and any relevant limitation. Do not expose credentials or real personal information.

### Screenshot 2: Coverage and rule evidence

**Screenshot:**  
*Insert a redacted screenshot here after implementation.*

**Explanation:**  
Show sanitised observation scope and representative enabled detection. Record what the screenshot demonstrates, the corresponding test or configuration reference and any relevant limitation. Do not expose credentials or real personal information.

### Screenshot 3: IDS alert forwarding evidence

**Screenshot:**  
*Insert a redacted screenshot here after implementation.*

**Explanation:**  
Show correlated Suricata and Wazuh event references. Record what the screenshot demonstrates, the corresponding test or configuration reference and any relevant limitation. Do not expose credentials or real personal information.

## 11. Conclusion and Summary

VM09 provides the suricata network ids sensor function in the planned MineNet V1 environment. Its provisional inherent risk rating is **High (12/25)**, reflecting its expected role and potential business/security impact. The synthetic document inventory, proposed specifications and planned security validations provide the basis for implementation, monitoring and future controlled evaluation. Deployment, evidence collection and residual-risk reassessment remain outstanding.

## 12. Appendix A - Asset Record and Evidence Checklist

### A.1 Asset record

| Field | Value |
| --- | --- |
| Asset ID | VM09 |
| Proposed hostname | mn-ids01 |
| Owner/function | Security Operations / Network Security |
| Zone | SOC — 10.10.50.0/24 |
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

