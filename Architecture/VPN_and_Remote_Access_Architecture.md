# MineNet V1 | VPN and Remote Access Architecture Report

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

The VPN architecture is designed to provide secure remote administration of MineNet through a WireGuard tunnel terminating on OPNsense. Restricted routing, peer authentication and firewall authorisation limit access to approved management resources rather than exposing administrative services directly to the internet.

## 2. Introduction and Scope

The initial design supports a personal administrative laptop connecting to VM01 through encrypted UDP transport. The intended access boundary is the Management Zone, 10.10.90.0/24, with explicitly permitted paths to authorised IT resources and the security dashboard. The VPN address pool, peer configuration, exposed UDP port and final routing policy remain implementation decisions. Site-to-site connectivity is future work.

## 3. Architecture Diagram

**Figure 1: VPN and Remote Access Architecture Report**

[Open the original architecture diagram](./VPN_and_Remote_Access_Architecture.drawio)

The diagram is maintained in editable Draw.io format. Download the original `.drawio` file from GitHub, open [Draw.io (diagrams.net)](https://app.diagrams.net/), and select **File → Open From → Device** to view it. Figure 1 represents the intended logical design, not a verified deployment.

## 4. Key Components and Responsibilities

| Component | Responsibility |
|---|---|
| Personal laptop | WireGuard client and protected private key. |
| Internet and Azure public IP | Reachability to the published VPN endpoint. |
| WireGuard tunnel | Encrypted communication and key-based peer authentication. |
| VM01 OPNsense | VPN termination, peer management and firewall policies. |
| VPN access controls | Allowed address ranges, routes and authorised service paths. |
| Management Zone | Restricted administrative entry point. |
| Authorised IT resources and VM08 dashboard | Destination services, independently authenticated. |

## 5. Architecture and Communication Flow

1. The authorised laptop establishes a WireGuard tunnel to the published OPNsense endpoint.
2. WireGuard authenticates configured peers using cryptographic keys.
3. Tunnel routes and the allowed-address configuration determine intended traffic forwarding.
4. Firewall policies restrict the peer to approved management destinations and ports.
5. The destination service applies its own authentication and authorisation.
6. Relevant VPN and firewall events are forwarded to the SOC where supported.

VPN connectivity does not grant implicit access to every enterprise zone. Direct public RDP, SSH or dashboard exposure is not part of the intended design.

## 6. Design Rationale and Security Considerations

Remote administration over an encrypted tunnel reduces the need for public exposure of internal services. Each authorised peer should have distinct protected keys; private keys must not enter GitHub or screenshots. Access should be narrowly scoped and revoked when no longer needed.

The VPN control plane must remain protected from disruptive automated responses. A break-glass method independent of OPNsense is necessary in case a faulty configuration interrupts management connectivity. A second branch will require separate routing and trust-boundary decisions when introduced.

## 7. Risks and Open Design Decisions

| Risk or decision | Mitigation or next step |
|---|---|
| VPN IP range overlaps another network | Select a non-overlapping address pool and verify routes. |
| Peer key compromised | Revoke affected peer and rotate credentials. |
| VPN rules grant broad internal access | Use explicit management destinations and service restrictions. |
| External endpoint blocked or misconfigured | Verify approved UDP reachability and Azure controls. |
| Firewall change causes lockout | Validate independent recovery access. |

## 8. Testing and Validation Plan

| Test ID | Planned verification | Expected outcome |
|---|---|---|
| VPN-01 | Establish tunnel from authorised peer | Connection and handshake verified. |
| VPN-02 | Access approved management service | Connection succeeds and destination authentication remains required. |
| VPN-03 | Attempt unauthorised zone access | Connection denied. |
| VPN-04 | Verify invalid or revoked peer cannot connect | No authorised tunnel established. |
| VPN-05 | Review VPN/firewall telemetry | Relevant connection evidence available. |
| VPN-06 | Rehearse management recovery | Independent recovery method documented and verified. |

## 9. Conclusion

The VPN design supports restricted administration without broad public service exposure. Its success will be evaluated through secure peer connectivity, approved service access, denied unauthorised paths and recoverable management access.

## 10. Appendix A - Related Documentation and Evidence

- Architecture directory overview: [README.md](./README.md).
- Primary diagram: [VPN_and_Remote_Access_Architecture.drawio](./VPN_and_Remote_Access_Architecture.drawio).
- Design reference: MineNet V1 Project Plan, version 1.0.
- Evidence to retain after implementation: redacted configuration extracts, labelled screenshots, relevant logs, completed test records and documented design changes.

No implementation screenshots, measured results or completed test outcomes are claimed at this stage.

---

*MineNet V1 — Enterprise Architecture Documentation*

