# MineNet V1 | Network Security Architecture Report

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

MineNet's network security architecture combines Azure-native network controls with the OPNsense virtual appliance to enforce layered access restrictions. The design aims to permit essential enterprise communication while reducing unnecessary exposure, lateral movement and uncontrolled connectivity from the isolated testing environment.

## 2. Introduction and Scope

The report covers stateful filtering, routing enforcement, NAT, restricted egress, management access, DMZ boundaries and centralised security logging. It defines policy intent rather than a final rule set. Exact ports, source and destination addresses, rule ordering and exception ownership will be recorded during implementation.

## 3. Architecture Diagram

**Figure 1: Network Security Architecture Report**

[Open the original architecture diagram](./Network_Security_Architecture.drawio)

The diagram is maintained in editable Draw.io format. Download the original `.drawio` file from GitHub, open [Draw.io (diagrams.net)](https://app.diagrams.net/), and select **File → Open From → Device** to view it. Figure 1 represents the intended logical design, not a verified deployment.

## 4. Key Components and Responsibilities

| Security control | Function |
|---|---|
| Azure NSGs | Filter permitted inbound and outbound network flows. |
| Azure UDRs | Direct selected traffic through the intended network appliance. |
| IP forwarding | Enable supported virtual appliance forwarding. |
| VM01 OPNsense | Stateful firewall, NAT, routing, controlled egress and logging. |
| Management zone | Restricted administration and independent recovery planning. |
| DMZ | Segregate VM10 from internal enterprise services. |
| Isolated testing zone | Confine VM11 and VM12 to approved routes. |
| VM08 Wazuh | Centralised collection and correlation of selected security events. |

## 5. Architecture and Communication Flow

The intended policy model is default-deny for unnecessary inter-zone access, backed by explicit exceptions.

| Traffic class | Proposed policy intent |
|---|---|
| Department-to-department | Deny unless a documented business requirement exists. |
| Department-to-shared-server | Permit only required identity, DNS and authorised file services. |
| Application-to-database | Permit only approved clients and service paths. |
| Internet-to-DMZ | Permit only intentionally published application services, if configured. |
| Internet-to-management | Deny direct management exposure; use the approved VPN path. |
| Testing-to-enterprise | Deny unauthorised access; explicitly constrain test and telemetry dependencies. |
| Monitored systems-to-SOC | Permit required monitoring traffic only. |

OPNsense and Azure logging should provide evidence of relevant policy decisions. Logging volume and sensitive fields require review.

## 6. Design Rationale and Security Considerations

Defence in depth reduces dependence on any single enforcement mechanism. Rules should be narrowly scoped by source, destination, service and purpose. A documented exception process should distinguish essential dependencies from temporary test access.

NAT provides address translation but is not a substitute for an access policy. The vulnerable application remains unexposed to the public internet. The AI response executor must not modify critical rules or disrupt identity, backup or management assets. Maintain an administrative break-glass path independent of a working OPNsense configuration.

## 7. Risks and Open Design Decisions

| Risk or decision | Mitigation or next step |
|---|---|
| Inconsistent NSG and firewall policies | Maintain a shared policy matrix and verify actual traffic paths. |
| Rules allow broad inbound or outbound access | Use narrowly scoped approved services and review exceptions. |
| Management locked out after rule change | Retain independent recovery access and configuration backups. |
| Logs arrive without context or timestamps | Validate forwarding, time synchronisation and event fields. |
| Unsafe automated firewall response | Require deterministic validation, protected assets and bounded rollback. |

## 8. Testing and Validation Plan

| Test ID | Planned verification | Expected outcome |
|---|---|---|
| SEC-01 | Test approved service path | Connection permitted with appropriate policy evidence. |
| SEC-02 | Test prohibited departmental access | Connection denied. |
| SEC-03 | Verify public exposure inventory | No unintended public management or test services. |
| SEC-04 | Verify firewall decision logging | Representative allow/deny events reach monitoring pipeline. |
| SEC-05 | Exercise management recovery procedure | Administrative access recoverable without relaxing all policies. |
| SEC-06 | Attempt policy-prohibited response in dry-run | Request rejected and audited. |

## 9. Conclusion

The network security design establishes least-privilege connectivity and layered enforcement. Deployment is considered successful only when approved paths work, prohibited paths fail and evidence confirms the intended control processed the traffic.

## 10. Appendix A - Related Documentation and Evidence

- Architecture directory overview: [README.md](./README.md).
- Primary diagram: [Network_Security_Architecture.drawio](./Network_Security_Architecture.drawio).
- Design reference: MineNet V1 Project Plan, version 1.0.
- Evidence to retain after implementation: redacted configuration extracts, labelled screenshots, relevant logs, completed test records and documented design changes.

No implementation screenshots, measured results or completed test outcomes are claimed at this stage.

---

*MineNet V1 — Enterprise Architecture Documentation*

