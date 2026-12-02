# MineNet V1 | Network Architecture Report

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

MineNet uses a Microsoft Azure virtual network with dedicated /24 subnets for departmental and infrastructure workloads. This design provides explicit logical separation and supports centralised routing and access control through OPNsense. The network architecture establishes the addressing baseline for all other project components, including identity, monitoring, database services, remote access and isolated testing.

## 2. Introduction and Scope

The scope covers the VNet address space, subnet allocation, VM placement, traffic forwarding and dependencies between network zones. Azure subnets are logically segmented networks, not traditional tagged VLANs. Final NIC addresses, firewall transit/interface topology, route tables and forwarding configurations remain to be validated against the chosen Azure deployment model.

## 3. Architecture Diagram

**Figure 1: Network Architecture Report**

[Open the original architecture diagram](./Network_Architecture.drawio)

The diagram is maintained in editable Draw.io format. Download the original `.drawio` file from GitHub, open [Draw.io (diagrams.net)](https://app.diagrams.net/), and select **File → Open From → Device** to view it. Figure 1 represents the intended logical design, not a verified deployment.

## 4. Key Components and Responsibilities

**VNet address space:** `10.10.0.0/16`

| Network zone | Subnet | Assigned resources |
|---|---|---|
| IT | 10.10.10.0/24 | VM02 |
| HR | 10.10.20.0/24 | VM03 |
| Finance | 10.10.30.0/24 | VM04 |
| Operations | 10.10.40.0/24 | VM05 |
| SOC | 10.10.50.0/24 | VM08, VM09, VM13 |
| Shared Server | 10.10.60.0/24 | VM06 |
| Database | 10.10.70.0/24 | VM07 |
| DMZ | 10.10.80.0/24 | VM10 |
| Management | 10.10.90.0/24 | Restricted administration |
| Isolated Testing | 10.10.100.0/24 | VM11, VM12 |

VM01 provides OPNsense routing, security filtering, NAT and VPN termination. Its edge/transit addressing is a separate open implementation decision, not an additional assigned subnet in the diagram.

Azure NSGs, UDRs and NIC IP forwarding support the intended network control model.

## 5. Architecture and Communication Flow

| Source | Intended destination | Purpose |
|---|---|---|
| Department endpoints | VM06 shared services | Approved DNS, domain authentication and file access. |
| Approved application or administrator | VM07 | Restricted database access. |
| Authorised remote administrator | Management resources | Administration through VPN and approved rules. |
| Enterprise hosts and sensors | VM08 | Monitoring and security telemetry. |
| VM12 | VM11 | Approved tests confined to the testing zone. |
| DMZ | Explicitly approved internal services only | Application dependencies where required. |

Azure system routing can allow direct intra-VNet communication unless restricted. UDRs associated with relevant subnets, NIC forwarding and symmetric return paths must be designed so selected flows traverse VM01 in both directions. No unrestricted cross-department or testing-zone access is intended.

## 6. Design Rationale and Security Considerations

Departmental segmentation limits unnecessary connectivity and creates clearly identifiable policy boundaries. Dedicated Shared Server and Database zones separate identity and file services from data storage, while the DMZ and testing zone separate application exposure from experimentation.

The management subnet must be accessible only through authorised administrative paths. Azure-level and appliance-level controls must be consistent; subnet separation by itself is not a firewall policy. IP planning should reserve Azure-managed addresses and account for potential future subnet expansion.

## 7. Risks and Open Design Decisions

| Risk or decision | Mitigation or next step |
|---|---|
| Routes bypass the firewall | Validate effective routes and packet paths in both directions. |
| Asymmetric routing disrupts stateful inspection | Design and verify return routes for selected flows. |
| Finance duplicated in enterprise overview | Adopt 10.10.30.0/24 per detailed diagram. |
| OPNsense NIC and transit layout not finalised | Confirm supported topology and appliance image before provisioning. |
| Traffic sensor lacks visibility | Establish supported traffic delivery to VM09 and verify coverage. |

## 8. Testing and Validation Plan

| Test ID | Planned verification | Expected outcome |
|---|---|---|
| NET-01 | Inspect subnet and NIC assignments | Addresses match the approved allocation. |
| NET-02 | Verify effective routes for inspected flows | Traffic traverses intended firewall path symmetrically. |
| NET-03 | Test authorised domain/DNS paths | Approved communications succeed. |
| NET-04 | Attempt unauthorised HR-to-Finance connection | Connection denied and evidence retained. |
| NET-05 | Verify testing-zone restrictions | Target access is limited to approved test paths. |
| NET-06 | Validate approved outbound connectivity | Egress operates according to firewall and cloud policy. |

## 9. Conclusion

The network design creates a scalable addressing structure with separate boundaries for each department and infrastructure function. Its effectiveness must be demonstrated using route inspection and connectivity testing, not inferred solely from diagrams.

## 10. Appendix A - Related Documentation and Evidence

- Architecture directory overview: [README.md](./README.md).
- Primary diagram: [Network_Architecture.drawio](./Network_Architecture.drawio).
- Design reference: MineNet V1 Project Plan, version 1.0.
- Evidence to retain after implementation: redacted configuration extracts, labelled screenshots, relevant logs, completed test records and documented design changes.

No implementation screenshots, measured results or completed test outcomes are claimed at this stage.

---

*MineNet V1 — Enterprise Architecture Documentation*

