# MineNet V1 | Backup and Disaster Recovery Architecture Report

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

MineNet's resilience architecture combines cloud-level recovery, application data backup and version-controlled infrastructure preservation. The design protects key enterprise data and makes it possible to archive and later reconstruct the environment without maintaining unnecessary always-on compute resources after the initial development period.

## 2. Introduction and Scope

The initial scope covers selected critical VM recovery using Azure Backup, PostgreSQL logical exports with pg_dump, file and application backup using Restic, protected backup storage and GitHub-based preservation of safe project artefacts. Recovery point and recovery time objectives, scheduling, retention and exact storage configurations are to be confirmed.

## 3. Architecture Diagram

**Figure 1: Backup and Disaster Recovery Architecture Report**

[Open the original architecture diagram](./Backup_and_Disaster_Recovery_Architecture.drawio)

The diagram is maintained in editable Draw.io format. Download the original `.drawio` file from GitHub, open [Draw.io (diagrams.net)](https://app.diagrams.net/), and select **File → Open From → Device** to view it. Figure 1 represents the intended logical design, not a verified deployment.

## 4. Key Components and Responsibilities

| Component | Protection and responsibility |
|---|---|
| VM06 Windows Server | Protect critical identity, DNS and shared file service data with supported backup/recovery procedures. |
| VM07 PostgreSQL | Logical database exports and restoration validation. |
| Linux application and configuration data | Restic and appropriate file-level backup workflows. |
| Azure Backup and protected storage | Selected VM recovery points, retention and restricted access. |
| GitHub | Safe deployment definitions, source code, diagrams and documentation. |
| Terraform and Ansible | Proposed reproducible infrastructure and configuration artefacts. |
| Separate secrets storage | Protect keys, credentials and sensitive state outside source control. |
| Recovery procedures | Document dependencies, restoration steps and verification. |

## 5. Architecture and Communication Flow

### Backup lifecycle

1. Identify critical services and data requiring protection.
2. Create selected VM recovery points and application-level data backups.
3. Store backups separately from the isolated offensive testing environment with restricted permissions and retention.
4. Check job status and maintain recovery instructions.
5. Restore representative data or a critical VM and verify integrity and service operation.

### Archive and reactivation

Preserve infrastructure definitions, configurations, synthetic datasets, source code, redacted evidence and backups before deleting recreatable paid resources. On reactivation, restore required infrastructure dependencies, recover data and verify identity, network connectivity and service availability. Do not delete the only recoverable copy of any required data.

## 6. Design Rationale and Security Considerations

Infrastructure definitions make rebuilding repeatable but do not replace data backups. VM recovery and application-level recovery address different failure modes; both require practical restoration tests. AD recovery must follow an appropriate supported directory-aware procedure rather than assuming an arbitrary file copy is sufficient.

Backup credentials, sensitive Terraform state and private keys must be kept outside the public repository and outside offensive systems. Monitor disks, snapshots, vault/storage retention and public IP costs even when compute is stopped. Recovery testing is necessary before archiving infrastructure.

## 7. Risks and Open Design Decisions

| Risk or decision | Mitigation or next step |
|---|---|
| Backup exists but cannot restore | Test representative recovery and verify recovered data. |
| Backup compromised alongside source system | Separate access and storage permissions from workloads and testing zone. |
| Incomplete application or identity backup | Record dependencies and confirm supported recovery procedure. |
| RPO/RTO and retention undefined | Establish achievable targets and cost assumptions before deployment. |
| Unexpected archive costs | Review separately billed retained resources and retention settings. |
| Rebuild fails due to changed versions or dependencies | Record versions and periodically rehearse reactivation. |

## 8. Testing and Validation Plan

| Test ID | Planned verification | Expected outcome |
|---|---|---|
| DR-01 | Restore PostgreSQL export to authorised test instance | Required records and database integrity verified. |
| DR-02 | Restore representative backed-up file | Expected content and integrity confirmed. |
| DR-03 | Restore selected critical VM or perform supported recovery test | Required services recover according to documented procedure. |
| DR-04 | Verify backup permissions | Testing-zone and unauthorised identities cannot access backups. |
| DR-05 | Rehearse archived environment reactivation | Required service dependencies restored and connectivity validated. |
| DR-06 | Review retained cloud resources | Expected ongoing expenditure and retention recorded. |

## 9. Conclusion

Disaster recovery is a core component of MineNet's lifecycle. The project will be considered recoverable only after restoration and reactivation procedures are documented and tested, with configuration artefacts and critical data securely preserved.

## 10. Appendix A - Related Documentation and Evidence

- Architecture directory overview: [README.md](./README.md).
- Primary diagram: [Backup_and_Disaster_Recovery_Architecture.drawio](./Backup_and_Disaster_Recovery_Architecture.drawio).
- Design reference: MineNet V1 Project Plan, version 1.0.
- Evidence to retain after implementation: redacted configuration extracts, labelled screenshots, relevant logs, completed test records and documented design changes.

No implementation screenshots, measured results or completed test outcomes are claimed at this stage.

---

*MineNet V1 — Enterprise Architecture Documentation*

