# MineNet V1 | Enterprise Architecture Report

> **Author:** Ha Dong (`hadong123411`)  
> **Date created:** 2 December 2026  
> **Last updated:** 2 December 2026  
> **Document version:** 1.0  
> **Document type:** Technical Architecture Report  
> **Project:** MineNet V1 — Cloud Enterprise Cybersecurity Range  
> **Status:** Proposed design / pre-implementation  

## Table of Contents

- [1. Executive Summary](#1-executive-summary)
- [2. Introduction and Scope](#2-introduction-and-scope)
- [3. Architecture Diagram](#3-architecture-diagram)
- [4. Key Components and Responsibilities](#4-key-components-and-responsibilities)
- [5. Architecture and Communication Flow](#5-architecture-and-communication-flow)
- [6. Design Rationale and Security Considerations](#6-design-rationale-and-security-considerations)
- [7. Risks and Open Design Decisions](#7-risks-and-open-design-decisions)
- [8. Testing and Validation Plan](#8-testing-and-validation-plan)
- [9. Conclusion](#9-conclusion)
- [10. Appendix A - Related Documentation and Evidence](#10-appendix-a---related-documentation-and-evidence)

---

## 1. Executive Summary

MineNet V1 is a cloud-hosted simulated enterprise designed to combine network engineering, business infrastructure, identity services, security operations and controlled AI-assisted security experimentation. Its target design contains 13 virtual machines across ten logical network zones within Microsoft Azure. The architecture establishes distinct trust boundaries while retaining the connectivity required for legitimate enterprise activities.

The first development cycle prioritises a functioning end-to-end demonstration: segmented enterprise services, centralised telemetry, an authorised security experiment and a verified, reversible response. The infrastructure is intended to be archived and reactivated after the initial three-month development period.

## 2. Introduction and Scope

The enterprise overview describes how business, shared-service, application, management and security workloads interact. Five departments are represented: IT, Human Resources, Finance, Operations and SOC. The SOC also hosts shared monitoring and defensive AI capabilities.

The scope includes the Azure VNet, OPNsense firewall, domain services, PostgreSQL, separate secure and vulnerable web applications, dedicated offensive and defensive AI systems, remote administration and recovery. High availability, a second branch and hybrid cloud identity are future enhancements.

## 3. Architecture Diagram

**Figure 1: Enterprise Architecture Report**

[Open the original architecture diagram](./Enterprise_MineNet.drawio)

The diagram is maintained in editable Draw.io format. Download the original `.drawio` file from GitHub, open [Draw.io (diagrams.net)](https://app.diagrams.net/), and select **File → Open From → Device** to view it. Figure 1 represents the intended logical design, not a verified deployment.

## 4. Key Components and Responsibilities

| Layer | Components | Responsibility |
|---|---|---|
| Cloud edge | Azure public IP, VM01 OPNsense | Controlled external connectivity, routing, NAT and VPN. |
| Departments | VM02 IT, VM03 HR, VM04 Finance, VM05 Operations | Representative business and administrative endpoints. |
| Shared infrastructure | VM06 Windows Server | AD DS, DNS, Group Policy and SMB. |
| Database zone | VM07 PostgreSQL | Synthetic enterprise records and database access control. |
| SOC | VM08 Wazuh, VM09 Suricata, VM13 Defensive AI | Centralised monitoring, investigation and constrained response. |
| DMZ | VM10 secure web application | Segregated application hosting. |
| Testing zone | VM11 vulnerable application, VM12 Offensive AI | Controlled, explicitly authorised security evaluation. |
| Management zone | VPN-restricted administration | Protected access to approved management resources. |
| Recovery | Azure Backup, Restic, pg_dump, GitHub | Recover data and preserve deployment artefacts. |

## 5. Architecture and Communication Flow

1. Azure external connectivity reaches VM01, which is intended to enforce approved routing and firewall policies.
2. Departmental workstations consume explicitly permitted identity, file and application services. Database access is limited to authorised clients or application paths.
3. Endpoint, firewall, network and application events are forwarded to VM08 for investigation.
4. VM12 selects approved tests against VM11 within the isolated environment. Resulting telemetry is analysed by the SOC.
5. VM13 proposes response actions; the deterministic policy engine accepts or rejects them before any restricted executor operates.
6. Backups, configuration definitions and recovery evidence support restoration and later reactivation.

This is a conceptual relationship map. Actual traffic traversal depends on the network design, effective routes and firewall policies.

## 6. Design Rationale and Security Considerations

- **Separation of duties:** departmental endpoints, centralised identity, databases and SOC workloads have different trust and access requirements.
- **Defence in depth:** Azure-native controls, OPNsense, identity permissions and monitoring complement one another.
- **Controlled experimentation:** the secure business application and deliberately vulnerable target remain separate; the latter must not be publicly exposed.
- **Resilience:** configuration versioning and protected backups support repeatability without permanent cloud compute expenditure.
- **Manageable scope:** the 13-VM target is retained, but deployment and operating hours can be staged around the minimum viable demonstration.

## 7. Risks and Open Design Decisions

| Risk or decision | Mitigation or next step |
|---|---|
| Overview and detailed diagram disagree on Finance addressing | Use the detailed network diagram: Finance 10.10.30.0/24; Operations 10.10.40.0/24. Reconcile the overview. |
| Defensive AI shown as a separate zone in the overview | Working allocation: VM13 in SOC 10.10.50.0/24; confirm before finalising diagrams. |
| Single firewall or domain controller becomes unavailable | Document recovery and independent administrative access; HA is deferred. |
| Three-month scope and cloud cost | Deploy progressively, validate actual SKUs and set budgets before provisioning. |

## 8. Testing and Validation Plan

| Test ID | Planned verification | Expected outcome |
|---|---|---|
| ENT-01 | Compare deployed resources with inventory | All intended VM roles and zones accounted for. |
| ENT-02 | Verify approved business-service connectivity | Legitimate services reachable; unnecessary cross-zone paths denied. |
| ENT-03 | Trace a controlled event from test target to SOC | Correlated, timestamped evidence available. |
| ENT-04 | Exercise one authorised reversible response | Policy decision, action, verification and rollback recorded. |
| ENT-05 | Rehearse recovery and reactivation | Key services restored using documented dependencies. |

## 9. Conclusion

The enterprise architecture provides the integration foundation for MineNet. Its value will depend on demonstrable communication boundaries, functional shared services, reliable telemetry and verified response behaviour rather than VM count alone.

## 10. Appendix A - Related Documentation and Evidence

- Architecture directory overview: [README.md](./README.md).
- Primary diagram: [Enterprise_MineNet.drawio](./Enterprise_MineNet.drawio).
- Design reference: MineNet V1 Project Plan, version 1.0.
- Evidence to retain after implementation: redacted configuration extracts, labelled screenshots, relevant logs, completed test records and documented design changes.

No implementation screenshots, measured results or completed test outcomes are claimed at this stage.

---

*MineNet V1 — Enterprise Architecture Documentation*

