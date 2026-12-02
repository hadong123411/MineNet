# MineNet V1 | Architecture Documentation

> **Document information**  
> **Author:** Ha Ham (GitHub: `hadong123411`)  
> **Date created:** 2 December 2026  
> **Last updated:** 2 December 2026  
> **Project:** MineNet V1  
> **Document version:** 1.0  
> **Document type:** Enterprise Architecture and Technical Design  
> **Deployment platform:** Microsoft Azure  
> **Project status:** Architecture design / pre-implementation  

## Table of Contents

- [1. Introduction](#1-introduction)
- [2. Accessing the Architecture Diagrams](#2-accessing-the-architecture-diagrams)
- [3. Enterprise Architecture Overview](#3-enterprise-architecture-overview)
- [4. Network Architecture](#4-network-architecture)
- [5. Virtual Machine Inventory](#5-virtual-machine-inventory)
- [6. Network Security Architecture](#6-network-security-architecture)
- [7. Identity and Access Management](#7-identity-and-access-management)
- [8. SOC and Security Monitoring](#8-soc-and-security-monitoring)
- [9. Offensive and Defensive AI Architecture](#9-offensive-and-defensive-ai-architecture)
- [10. VPN and Remote Access](#10-vpn-and-remote-access)
- [11. Backup and Disaster Recovery](#11-backup-and-disaster-recovery)
- [12. Architecture Design Principles](#12-architecture-design-principles)
- [13. Design Status and Validation](#13-design-status-and-validation)

---

## 1. Introduction

MineNet V1 is a cloud-hosted simulated enterprise environment designed to integrate network engineering, infrastructure management, cybersecurity operations and artificial intelligence within a single interconnected system.

The project models the operational and security requirements of an enterprise through departmental workstations, centralised identity services, databases, business applications and dedicated security infrastructure. These resources are distributed across segmented Azure networks and governed by centralised security policies.

A key objective of MineNet is to evaluate how AI-assisted offensive and defensive security can operate alongside conventional security controls. The environment is designed to support controlled security experimentation, centralised threat detection, investigation and policy-governed incident response without compromising essential enterprise services.

This directory documents the intended architecture and establishes the technical foundation for subsequent deployment, configuration, integration and validation. The capabilities described represent planned functionality rather than completed implementation.

## 2. Accessing the Architecture Diagrams

The architecture diagrams are maintained as editable `.drawio` files. To view them correctly, use **[Draw.io (diagrams.net)](https://app.diagrams.net/)**.

### Viewing a diagram

1. Select the required architecture file from the table below.
2. Download the original `.drawio` file from GitHub.
3. Open [Draw.io](https://app.diagrams.net/).
4. Select **File → Open From → Device** and choose the downloaded file.

The original files allow readers to inspect the full architecture, including connections, component labels and security boundaries.

### Diagram repository

| Diagram | Description |
|---|---|
| [Enterprise_MineNet.drawio](./Enterprise_MineNet.drawio) | Overall enterprise infrastructure and system relationships. |
| [Network_Architecture.drawio](./Network_Architecture.drawio) | Azure virtual network, subnet segmentation and resource allocation. |
| [Network_Security_Architecture.drawio](./Network_Security_Architecture.drawio) | Network security controls, routing enforcement and security boundaries. |
| [Identity_and_Access_Management_Architecture.drawio](./Identity_and_Access_Management_Architecture.drawio) | Active Directory, authentication, group policies and access permissions. |
| [SOC_and_Security_Monitoring_Architecture.drawio](./SOC_and_Security_Monitoring_Architecture.drawio) | Centralised security telemetry, detection and incident investigation. |
| [Offensive_and_Defensive_AI_Architecture.drawio](./Offensive_and_Defensive_AI_Architecture.drawio) | Controlled security testing and AI-assisted detection, investigation and response. |
| [VPN_and_Remote_Access_Architecture.drawio](./VPN_and_Remote_Access_Architecture.drawio) | Secure remote connectivity and restricted administrative access. |
| [Backup_and_Disaster_Recovery_Architecture.drawio](./Backup_and_Disaster_Recovery_Architecture.drawio) | Data protection, recovery testing and infrastructure preservation. |

---

## 3. Enterprise Architecture Overview

### Diagram:
[Enterprise_MineNet.drawio](./Enterprise_MineNet.drawio)

### Purpose

The enterprise architecture provides a high-level representation of MineNet's infrastructure and illustrates the relationships between business departments, shared services, security zones and AI-assisted security systems.

### Key components

| Infrastructure layer | Responsibilities |
|---|---|
| Azure cloud infrastructure | Provides virtual machines, networking and cloud-level security controls. |
| Departmental networks | Simulate IT, HR, Finance and Operations business functions. |
| Shared infrastructure | Provides centralised identity, DNS, file sharing and database services. |
| Security operations | Collects security telemetry, identifies threats and supports incident investigation. |
| DMZ | Hosts a secured web application with restricted access to internal services. |
| Management zone | Separates authorised administrative access from general enterprise traffic. |
| Isolated testing zone | Contains controlled offensive security experimentation and its designated target. |
| AI security systems | Support security test orchestration, alert analysis and policy-controlled response. |

### Architecture and communication flow

External connectivity enters through Azure's public-facing network infrastructure and the OPNsense firewall. Approved routes and firewall policies govern communication between the departmental and infrastructure zones.

Enterprise endpoints consume authorised shared services while generating security telemetry for centralised analysis. The isolated testing environment produces controlled security events, enabling the SOC and defensive AI to evaluate detection and response capabilities.

The separation of business, management, application and testing environments provides a foundation for defence in depth and reduces the potential impact of a security incident.

## 4. Network Architecture

### Diagram: 

[Network_Architecture.drawio](./Network_Architecture.drawio)

### Purpose

The network architecture defines the logical organisation of MineNet within Microsoft Azure. Departmental separation is implemented using dedicated Azure subnets within a virtual network, with controlled routing through the OPNsense firewall where required.

- **Virtual network:** `10.10.0.0/16`
- **Subnet allocation:** Dedicated `/24` networks for enterprise departments and infrastructure zones.
- **Routing and firewall platform:** OPNsense (VM01).
- **Cloud-level controls:** Azure Network Security Groups (NSGs), route tables, user-defined routes (UDRs) and IP forwarding.

### Network segmentation

| Zone | Network address | Resources | Function |
|---|---|---|---|
| IT | `10.10.10.0/24` | VM02 | IT operations and authorised administration. |
| HR | `10.10.20.0/24` | VM03 | Human resources workstation. |
| Finance | `10.10.30.0/24` | VM04 | Finance workstation. |
| Operations | `10.10.40.0/24` | VM05 | Linux operational workstation. |
| SOC | `10.10.50.0/24` | VM08, VM09, VM13 | Security monitoring, detection and defensive AI. |
| Shared Server | `10.10.60.0/24` | VM06 | Active Directory, DNS and SMB file services. |
| Database | `10.10.70.0/24` | VM07 | PostgreSQL and enterprise data. |
| DMZ | `10.10.80.0/24` | VM10 | Secure web application. |
| Management | `10.10.90.0/24` | Administrative access | Restricted remote management. |
| Isolated Testing | `10.10.100.0/24` | VM11, VM12 | Controlled attack simulation and security evaluation. |

### Routing and design rationale

The intended design uses UDRs and OPNsense to enforce inspection and policy decisions for selected traffic flows, supported by Azure NSGs at the cloud network layer. Communication between zones is permitted only where required for an approved business, management or monitoring function.

Separate server and database zones preserve distinct trust boundaries around enterprise services and data. The DMZ reduces direct exposure of internal infrastructure, while the testing zone limits the potential impact of offensive experiments.

The table reflects the detailed network diagram. Firewall interface addressing, transit requirements, individual host addresses and effective routes remain subject to deployment validation.

## 5. Virtual Machine Inventory

MineNet V1 defines thirteen virtual machines, each supporting a specific enterprise or security function.

| VM | Operating system / platform | Role | Network zone |
|---|---|---|---|
| VM01 | OPNsense | Stateful firewall, routing, NAT and WireGuard VPN. | Network edge / transit |
| VM02 | Windows 11 | IT workstation. | IT |
| VM03 | Windows 11 | HR workstation. | HR |
| VM04 | Windows 11 | Finance workstation. | Finance |
| VM05 | Ubuntu Desktop | Operations workstation. | Operations |
| VM06 | Windows Server | AD DS, DNS, Group Policy and SMB file sharing. | Shared Server |
| VM07 | Ubuntu Server | PostgreSQL database and enterprise data. | Database |
| VM08 | Wazuh SIEM platform | Centralised log collection, analysis and alerting. | SOC |
| VM09 | Suricata IDS platform | Network security monitoring and intrusion detection. | SOC |
| VM10 | Ubuntu Server | Secure Flask application and Nginx web server. | DMZ |
| VM11 | Ubuntu Server | Intentionally vulnerable web application for authorised testing. | Isolated Testing |
| VM12 | Python / hosted AI API | Offensive AI controller and test policy validation. | Isolated Testing |
| VM13 | Python / hosted AI API | Defensive AI application and response policy engine. | SOC |

The operating systems for the security and AI platforms are not specified here where they have not yet been finalised. The allocation above describes the logical target design, not an inventory of deployed instances.

## 6. Network Security Architecture

### Diagram:

[Network_Security_Architecture.drawio](./Network_Security_Architecture.drawio)

### Purpose

The network security architecture applies layered controls to regulate enterprise connectivity, restrict unauthorised access and reduce the risk of lateral movement between network zones.

### Security controls

| Control | Responsibility |
|---|---|
| Azure NSGs | Restrict inbound and outbound traffic at the cloud network layer. |
| Azure UDRs and IP forwarding | Support intended traffic forwarding through the firewall. |
| OPNsense | Provides stateful filtering, inter-subnet routing, NAT and firewall logging. |
| Least-privilege policies | Restrict access to necessary services, destinations and approved ports. |
| Departmental isolation | Limits unnecessary communication between business networks. |
| DMZ restrictions | Constrain access between public-facing applications and internal services. |
| Testing-zone restrictions | Limit offensive activities to explicitly authorised resources. |
| Centralised security logging | Supports investigation of firewall, endpoint and network events through Wazuh. |

### Design rationale

Security enforcement is distributed across Azure and OPNsense rather than depending on a single control. A default-deny approach permits explicitly authorised traffic, with exceptions documented according to operational requirements.

The effectiveness of these controls will depend on validating Azure's effective routes, firewall policies and actual traffic paths. Network segmentation alone does not guarantee traffic inspection or isolation.

## 7. Identity and Access Management

### Diagram:

[Identity_and_Access_Management_Architecture.drawio](./Identity_and_Access_Management_Architecture.drawio)

### Purpose

The identity architecture centralises the management of enterprise users, computers, authentication and resource permissions through Windows Server Active Directory Domain Services (AD DS).

### Key components

| Component | Responsibility |
|---|---|
| Active Directory | Centralised user accounts, computer accounts and security groups. |
| Organisational units (OUs) | Logical administration of departmental users and computers. |
| DNS | Supports domain discovery, name resolution and directory services. |
| Kerberos | Provides domain authentication. |
| Group Policy | Supports consistent security configuration and workstation management. |
| SMB and NTFS permissions | Controls access to departmental file shares using group membership and filesystem permissions. |
| Windows event logs, Sysmon and Wazuh | Provide visibility into identity and endpoint activity. |

### Organisational structure

| Organisational unit | Intended scope |
|---|---|
| IT | IT users and administrative workstations. |
| HR | HR users and computers. |
| Finance | Finance users and computers. |
| Operations | Operations users and planned Linux identity integration. |
| SOC | Security personnel and role-specific permissions. |

### Authentication and access flow

VM02, VM03 and VM04 are intended to join the enterprise domain hosted by VM06. Users authenticate through domain services and receive access according to their security group memberships and applicable Group Policies. Access to departmental shares is governed by SMB and NTFS permissions.

Linux identity integration is a separate implementation consideration. Centralised identity management is intended to improve policy consistency, accountability and access governance while preserving least privilege.

## 8. SOC and Security Monitoring

### Diagram:

[SOC_and_Security_Monitoring_Architecture.drawio](./SOC_and_Security_Monitoring_Architecture.drawio)

### Purpose

The Security Operations Centre (SOC) provides centralised security visibility across Windows and Linux systems, network infrastructure and authorised security testing activities.

### Telemetry sources

| Source | Intended monitoring coverage |
|---|---|
| Windows endpoints | Windows event logs, Sysmon process and connection events, authentication activity. |
| Linux endpoints | System logs, authentication events and file integrity monitoring. |
| OPNsense | Firewall events and network traffic decisions. |
| Suricata | Network intrusion detection alerts and inspected traffic events. |
| Applications | Relevant application and security events. |
| Wazuh agents | Endpoint telemetry collection and forwarding. |

### Detection and investigation flow

Security telemetry is collected and forwarded to VM08, the Wazuh SIEM, where events are analysed using detection rules, alert correlation, vulnerability monitoring and file integrity monitoring.

VM13, the defensive AI application, is intended to use relevant security alerts and supporting context to assist with investigation, threat classification and response recommendations. Any consequential response must pass the separate response policy engine.

This architecture establishes a feedback loop between enterprise activity, security monitoring and incident investigation. Suricata's visibility will depend on the traffic collection method implemented in Azure; its placement in the SOC subnet alone does not provide visibility into all enterprise traffic.

## 9. Offensive and Defensive AI Architecture

### Diagram:

[Offensive_and_Defensive_AI_Architecture.drawio](./Offensive_and_Defensive_AI_Architecture.drawio)

### Purpose

The AI security architecture is designed to evaluate AI-assisted security testing, threat investigation and incident response in a controlled enterprise environment.

### Offensive security system

VM12 hosts a Python controller integrated with a cloud-hosted AI API. The AI is intended to assist with the selection of approved security tests, while a separate execution policy validates the target, permitted action and execution limits.

VM11 is the designated vulnerable application and authorised testing target. Offensive activities must remain confined to the isolated testing environment; enterprise workstations, identity services, production-like database services and external systems are outside the authorised testing scope.

### Defensive security system

VM13 uses a Python application and cloud-hosted AI API to analyse security alerts, assist with threat classification and propose incident response actions. The response policy engine performs deterministic validation independently of the AI before any approved response can be executed through OPNsense or Wazuh.

| Safeguard | Intended purpose |
|---|---|
| Target allowlists | Restrict testing and response actions to explicitly permitted assets. |
| Action validation | Prevent execution of unsupported or unauthorised actions. |
| Execution time limits | Bound the duration and impact of approved operations. |
| Critical asset protection | Prevent automated remediation from disrupting essential infrastructure. |
| Audit logging | Maintain records of proposed, authorised and rejected actions. |
| Verification and rollback | Validate outcomes and reverse temporary responses when appropriate. |

### End-to-end security workflow

```text
VM12 Offensive AI
        |
Attack Policy Validation
        |
VM11 Authorised Testing Target
        |
Security Telemetry (Wazuh / Suricata / Application Logs)
        |
VM08 Wazuh SIEM
        |
VM13 Defensive AI and Investigation
        |
Deterministic Response Policy Engine
        |
        +-- Rejected   --> Audit Log / No Action
        |
        +-- Authorised --> OPNsense / Wazuh Response
                                 |
                          Verification / Audit
                                 |
                          Rollback as Required
```

### Evaluation objective

MineNet aims to compare conventional rule-based security operations with AI-assisted investigation and response. Evaluation will consider detection coverage, investigation quality, response time, false positives, policy compliance and the operational impact of authorised actions.

The AI components are intended to complement existing security controls rather than replace them or receive unrestricted administrative privileges.

## 10. VPN and Remote Access

**Diagram:** [VPN_and_Remote_Access_Architecture.drawio](./VPN_and_Remote_Access_Architecture.drawio)

### Purpose

The remote access architecture provides a controlled mechanism for authorised administrators to manage the cloud-hosted enterprise without directly exposing administrative services to the internet.

### Connection flow

```text
Authorised Laptop
        |
Encrypted WireGuard Tunnel
        |
VM01 OPNsense VPN Endpoint
        |
VPN Access Control and Firewall Policies
        |
Management Zone (10.10.90.0/24)
        |
Authorised Management Resources / SOC Dashboard
```

WireGuard uses public/private key pairs for peer authentication and encrypted communication over UDP. Allowed address ranges, restricted routes and firewall policies determine which resources an authenticated peer can access.

Remote access does not imply unrestricted connectivity to all enterprise subnets. Management services remain protected by their own authentication and access controls.

A site-to-site VPN connecting an additional branch network is identified as a future extension, rather than a core V1 implementation requirement.

## 11. Backup and Disaster Recovery

### Diagram:

[Backup_and_Disaster_Recovery_Architecture.drawio](./Backup_and_Disaster_Recovery_Architecture.drawio)

### Purpose

The backup and recovery architecture protects enterprise data, system configurations and project artefacts from accidental loss, infrastructure failure and security incidents. It also supports the preservation of MineNet for future reactivation without maintaining every cloud resource continuously.

### Backup strategy

| Component | Intended protection mechanism |
|---|---|
| Windows infrastructure | Azure VM backup and recovery points for critical server infrastructure. |
| PostgreSQL | Logical database backups using `pg_dump`. |
| Linux application data and configuration | Restic and application-level backups. |
| Protected backup storage | Azure Backup and Azure Storage, with restricted permissions and retention controls. |
| Infrastructure definitions | Version-controlled deployment definitions, including planned Terraform and Ansible artefacts. |
| Project documentation and applications | GitHub repository containing diagrams, documentation and Python source code. |
| Secrets and credentials | Separately protected storage; no plaintext credentials in the repository. |

### Recovery and preservation

Recovery validation is intended to cover virtual machine restoration, database restoration, file recovery, data integrity verification and connectivity testing. Backup scheduling and retention requirements will be confirmed during implementation.

The project preservation strategy retains infrastructure definitions, protected backups and recovery procedures to enable future reconstruction and reactivation of MineNet. Source control supports reproducibility but is not a substitute for protected business-data backups.

## 12. Architecture Design Principles

| Principle | Application within MineNet |
|---|---|
| Defence in depth | Combine cloud security, firewall enforcement, identity controls and endpoint monitoring. |
| Network segmentation | Separate departmental resources, critical services, public-facing applications and security testing. |
| Least privilege | Grant only the permissions and network access necessary for legitimate functions. |
| Centralised visibility | Aggregate relevant security events for correlation and investigation. |
| Controlled automation | Validate AI recommendations with deterministic policy controls before execution. |
| Operational resilience | Maintain recoverable backups and documented restoration procedures. |
| Reproducibility | Preserve deployment definitions, configurations and documentation in version control. |
| Scalability | Support future infrastructure and security enhancements without abandoning existing trust boundaries. |

## 13. Design Status and Validation

MineNet V1 is currently documented as a target architecture. Detailed configurations, implementation procedures, test evidence and operational findings will be maintained in the corresponding project documentation as development progresses.

The following areas remain subject to implementation and validation:

- Azure firewall interface design, effective routes and inter-subnet traffic inspection.
- Departmental access rules, service dependencies and isolation of critical infrastructure.
- Domain authentication, Group Policy and resource permissions.
- Endpoint log collection, detection accuracy and Suricata traffic visibility.
- AI integration, policy enforcement, auditability and controlled response behaviour.
- Restricted VPN connectivity and backup restoration.
- Infrastructure costs, availability requirements and recovery objectives.

The detailed logical network diagram is used as the working reference for the subnet table, including Finance at `10.10.30.0/24` and VM13 within the SOC subnet. Minor differences in the enterprise overview will be reconciled before the architecture is finalised.

---

**MineNet V1 — Enterprise Infrastructure, Cybersecurity Operations and AI-Assisted Security.**
