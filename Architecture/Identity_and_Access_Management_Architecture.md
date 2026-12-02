# MineNet V1 | Identity and Access Management Architecture Report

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

The identity and access management architecture centralises enterprise authentication, user and computer administration and resource permissions using Windows Server Active Directory Domain Services. It supports consistent management of departmental workstations and helps enforce least privilege across shared enterprise resources.

## 2. Introduction and Scope

The initial design places VM06 in the Shared Server Zone, providing AD DS, DNS, Group Policy and SMB file sharing. Windows workstations VM02, VM03 and VM04 are intended to join the domain. Linux identity integration is planned for Operations but its exact mechanism is not confirmed. Hybrid Microsoft Entra integration is deferred.

## 3. Architecture Diagram

**Figure 1: Identity and Access Management Architecture Report**

[Open the original architecture diagram](./Identity_and_Access_Management_Architecture.drawio)

The diagram is maintained in editable Draw.io format. Download the original `.drawio` file from GitHub, open [Draw.io (diagrams.net)](https://app.diagrams.net/), and select **File → Open From → Device** to view it. Figure 1 represents the intended logical design, not a verified deployment.

## 4. Key Components and Responsibilities

| Component | Responsibility |
|---|---|
| VM06 Windows Server | Centralised directory, DNS, Group Policy and SMB. |
| AD DS | Users, computers, security groups and directory objects. |
| DNS | Domain service discovery and name resolution. |
| Kerberos | Domain authentication. |
| Group Policy | Consistent configuration and security policy application. |
| SMB and NTFS | Departmental share access and filesystem permissions. |
| Windows event logs, Sysmon and Wazuh | Security telemetry for account and endpoint investigations. |

| Organisational unit | Intended scope |
|---|---|
| IT | IT users and computers. |
| HR | HR users and computers. |
| Finance | Finance users and computers. |
| Operations | Operational users and planned Linux integration. |
| SOC | Security personnel and relevant access assignments. |

## 5. Architecture and Communication Flow

1. Windows endpoints use approved DNS and domain-service paths to locate VM06.
2. Domain authentication establishes the user's identity and available security group memberships.
3. Group Policy applies configuration according to appropriate organisational scope and filtering.
4. File share access is evaluated using both share permissions and NTFS permissions.
5. Directory, authentication and endpoint events are collected for centralised analysis.

An OU provides an administrative and policy scope; it is not by itself a network security boundary. Security groups and explicit resource permissions govern access, alongside NSGs and firewall rules.

## 6. Design Rationale and Security Considerations

Centralised accounts improve accountability and consistency. Separate departmental groups support role-based access to synthetic business records. Administrative identities should be separated from routine user identities, and privileged operations should be auditable.

The domain controller combines multiple shared-service functions for V1 cost and scope. This increases its importance as a protected asset and recovery dependency. AI response policies must prohibit disruptive actions against VM06 and required identity paths.

## 7. Risks and Open Design Decisions

| Risk or decision | Mitigation or next step |
|---|---|
| Domain name and account naming not final | Record naming conventions before promotion and endpoint join. |
| DNS or firewall dependencies block domain operation | Validate required service paths and domain discovery. |
| Over-permissive shared folders | Test both share and NTFS effective access. |
| Administrative privileges granted too broadly | Use separate roles and review group memberships. |
| Linux identity scope not final | Define integration method and test separately. |
| Single shared server failure | Use protected backups and verify directory-aware recovery. |

## 8. Testing and Validation Plan

| Test ID | Planned verification | Expected outcome |
|---|---|---|
| IAM-01 | Join representative Windows endpoints | Computer accounts and domain authentication verified. |
| IAM-02 | Authenticate with valid and invalid credentials | Valid access succeeds; invalid attempt fails and is logged. |
| IAM-03 | Verify applicable Group Policy | Intended settings applied to target users or computers. |
| IAM-04 | Access authorised departmental share | Eligible group receives required access. |
| IAM-05 | Access unauthorised departmental share | Access denied. |
| IAM-06 | Review authentication events in Wazuh | Selected identity events ingested with useful context. |

## 9. Conclusion

The identity architecture provides a foundation for consistent enterprise access management. Its validation will demonstrate domain authentication, least-privilege resource access, policy application and monitoring rather than simply successful server installation.

## 10. Appendix A - Related Documentation and Evidence

- Architecture directory overview: [README.md](./README.md).
- Primary diagram: [Identity_and_Access_Management_Architecture.drawio](./Identity_and_Access_Management_Architecture.drawio).
- Design reference: MineNet V1 Project Plan, version 1.0.
- Evidence to retain after implementation: redacted configuration extracts, labelled screenshots, relevant logs, completed test records and documented design changes.

No implementation screenshots, measured results or completed test outcomes are claimed at this stage.

---

*MineNet V1 — Enterprise Architecture Documentation*

