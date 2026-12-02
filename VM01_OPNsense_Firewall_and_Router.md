# MineNet V1 | VM01 – OPNsense Firewall and Router

> **Author:** Ha Dong (`hadong123411`)  
> **Date created:** 2 December 2026  
> **Last updated:** 2 December 2026  
> **Version:** 1.0  
> **Document type:** VM Asset and Security Assessment Report  
> **Asset ID:** VM01  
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

Central network security gateway and routing appliance for MineNet. It is responsible for enforcing selected inter-subnet and outbound traffic policies, NAT, firewall logging and future WireGuard termination.

The provisional inherent risk rating is **Critical (20/25)**. The asset will store or represent synthetic documentation appropriate to its function. Specifications, security controls and verification evidence are planned, not observed deployment results.

## 2. Asset Overview

| Field | Proposed value |
| --- | --- |
| Asset ID | VM01 |
| Asset name | OPNsense Firewall and Router |
| Hostname | `mn-fw01` (proposed naming convention) |
| Responsible function | IT Infrastructure / Network Security |
| Primary role | OPNsense Firewall and Router |
| Network zone | Network edge / transit (addressing TBD) |
| Business data | Entirely fictional/synthetic; simulated sensitivity classifications |
| Deployment status | Not yet verified |

## 3. Technical Specifications

| Specification | Proposed configuration |
| --- | --- |
| Hosting | Microsoft Azure virtual machine |
| Operating system/platform | OPNsense; approved Azure-compatible image/version TBD |
| vCPU | 2 |
| Memory | 4 GB |
| Managed disk budget | 32 GB initial provisioned capacity; validate OS/image requirements |
| Compute tier | Lab-sized pay-as-you-go; exact Azure SKU and region TBD |
| IP allocation | Private IP, final host address TBD; public exposure only where separately approved |
| Availability | Single instance for V1; recovery planning instead of HA |
| Sizing status | Planning estimate; validate compatibility, capacity, licensing and cost |

Sizing is an initial planning assumption, not a minimum vendor requirement or confirmed resource allocation. Increase capacity if workload, OS image, logging volume or storage requires it.

## 4. Functions and Installed Services

### Primary functions

- Route approved traffic between enterprise zones and external networks.
- Apply stateful allow/deny rules and controlled egress.
- Record representative policy decisions and forward relevant events to the SOC.
- Provide remote VPN termination once implemented.

### Planned software and services

OPNsense, firewall and NAT services, WireGuard (planned), log forwarding.

Final versions, configuration settings and service rollout will be recorded after deployment.

## 5. Data and Document Inventory

The following filenames and contents are **proposed fictional assets**, not existing files or generated datasets. They are intended to represent realistic business or operational data while protecting real-world privacy. The classification models the sensitivity that comparable real records would have.

| Sample file or document | Expected synthetic contents | Simulated classification |
| --- | --- | --- |
| Network_Asset_Register.csv | Fictional network devices, owners, zones and service descriptions | Internal |
| Firewall_Change_Register.xlsx | Example change IDs, business reasons and approval status | Restricted |
| Network_Policy_Summary.pdf | Sanitised allowed/denied service policies | Internal |
| Firewall_Event_Samples.json | Synthetic allow/deny events without credentials | Restricted |
| VPN_Peer_Inventory.csv | Fictional peer IDs and access roles; no private keys | Restricted |

Use clearly labelled fictitious records, invented IDs and non-operational examples. Do not store real personal information, production credentials, API keys, private keys or unsanitised system exports in this inventory. Keep controlled test data recoverable and restrict access according to its modeled sensitivity.

## 6. Network Placement and Dependencies

**Assigned network:** Network edge / transit (addressing TBD).

| Dependency or integration | Approved purpose / requirement |
| --- | --- |
| Azure VNet, NICs and UDRs | Required for intended forwarding paths; validate symmetric return routing. |
| VM08 | Centralised firewall log collection. |
| Management zone | Restricted administration and independent recovery access. |

These are logical dependencies. Verify actual Azure NSGs, effective routes, appliance policies and service-level permissions before treating any path as available. The final firewall rule matrix belongs in the network security documentation.

## 7. Security Controls

- Restrict management interfaces; apply explicit least-privilege routing and firewall policy.
- Protect configuration backups and retain independent break-glass access.
- Keep VPN keys and real firewall exports outside the public repository.
- Exclude critical firewall, VPN and management paths from automated disruption.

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
| Rating rationale | A network control-plane failure may affect every inspected zone; exposure and change complexity make the pre-control likelihood significant. |
| Residual risk | TBD after implementation and evidence-based control validation |

### Key risk scenarios

| Risk | Potential consequence | Planned treatment |
| --- | --- | --- |
| Unintended policy or route change | Bypass, loss of connectivity or enterprise-wide exposure | Approved changes, route validation and rollback |
| Unauthorised management access | Loss of control over networking | Restricted administration and credential protection |
| Firewall outage | Disruption of inspected services | Configuration recovery and independent access |

Risk scores are comparative planning judgements for the fictional enterprise. They do not establish whether a host is authorised for testing.

## 9. Testing Scope and Validation Plan

### Authorised scope

Protected infrastructure; not an authorised offensive target. Use configuration and non-disruptive control verification only.

The original approved architecture targets VM11 only. Expansion to departmental user VMs is a proposed design change, not an already authorised execution path. Before expansion, document scope, owners, allowed actions, containment, protected assets, test data, stop conditions and recovery evidence. Use only owned lab systems and ensure tests cannot reach unrelated resources.

### Planned validation matrix

| Test ID | Verification | Expected result | Status |
| --- | --- | --- | --- |
| VM01-T01 | Verify intended forwarding path | Approved flows traverse the firewall; return routing works. | Not run |
| VM01-T02 | Test approved and prohibited traffic | Approved services reachable; prohibited path denied. | Not run |
| VM01-T03 | Confirm logging and rollback | Relevant events reach VM08 and a reversible config change can be reverted. | Not run |

Record actual outcomes, timestamps, relevant log references and any deviations after testing. Never describe a test as passed without evidence.

## 10. Screenshot Evidence

### Screenshot 1: Azure appliance and NIC overview

**Screenshot:**  
*Insert a redacted screenshot here after implementation.*

**Explanation:**  
Show VM identity, NICs and approved routing layout. Record what the screenshot demonstrates, the corresponding test or configuration reference and any relevant limitation. Do not expose credentials or real personal information.

### Screenshot 2: Firewall policy interface

**Screenshot:**  
*Insert a redacted screenshot here after implementation.*

**Explanation:**  
Show representative sanitised allow/deny rules and policy ordering. Record what the screenshot demonstrates, the corresponding test or configuration reference and any relevant limitation. Do not expose credentials or real personal information.

### Screenshot 3: Firewall event evidence

**Screenshot:**  
*Insert a redacted screenshot here after implementation.*

**Explanation:**  
Show a redacted event with matching test reference. Record what the screenshot demonstrates, the corresponding test or configuration reference and any relevant limitation. Do not expose credentials or real personal information.

## 11. Conclusion and Summary

VM01 provides the opnsense firewall and router function in the planned MineNet V1 environment. Its provisional inherent risk rating is **Critical (20/25)**, reflecting its expected role and potential business/security impact. The synthetic document inventory, proposed specifications and planned security validations provide the basis for implementation, monitoring and future controlled evaluation. Deployment, evidence collection and residual-risk reassessment remain outstanding.

## 12. Appendix A - Asset Record and Evidence Checklist

### A.1 Asset record

| Field | Value |
| --- | --- |
| Asset ID | VM01 |
| Proposed hostname | mn-fw01 |
| Owner/function | IT Infrastructure / Network Security |
| Zone | Network edge / transit (addressing TBD) |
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

