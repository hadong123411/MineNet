# MineNet V1 | Offensive and Defensive AI Architecture Report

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

MineNet integrates separate offensive and defensive AI applications to evaluate how hosted models can support controlled security experiments and incident investigation. The architecture explicitly separates model-driven recommendations from execution authority. Both workflows must comply with independently enforced deterministic policies, preserving control over permitted targets, actions and operational impact.

## 2. Introduction and Scope

VM12 is the offensive AI controller in the isolated Testing Zone; VM11 is its designated test target. VM13 is the defensive AI application within the SOC zone under the detailed network allocation. Both are planned Python integrations with hosted AI APIs. The exact vendor, model, integration interface and supported action schema remain open. No unrestricted autonomous attack or response capability is within V1 scope.

## 3. Architecture Diagram

**Figure 1: Offensive and Defensive AI Architecture Report**

[Open the original architecture diagram](./Offensive_and_Defensive_AI_Architecture.drawio)

The diagram is maintained in editable Draw.io format. Download the original `.drawio` file from GitHub, open [Draw.io (diagrams.net)](https://app.diagrams.net/), and select **File → Open From → Device** to view it. Figure 1 represents the intended logical design, not a verified deployment.

## 4. Key Components and Responsibilities

| Component | Role |
|---|---|
| VM12 Offensive AI | Select from predefined, approved security experiments. |
| Attack policy validator | Check authorised scope, allowed actions, limits and stop control. |
| VM11 Vulnerable web application | Controlled, intentionally vulnerable target with no public exposure. |
| Wazuh agents, Suricata, application logs | Capture relevant experimental telemetry. |
| VM08 Wazuh | Detection, event correlation and alert generation. |
| VM13 Defensive AI | Assist with alert investigation, classification and response recommendations. |
| Response policy engine | Validate proposals independently; enforce target, action, duration and critical-asset restrictions. |
| Restricted executor | Apply only validated, narrowly scoped OPNsense or Wazuh responses. |
| Audit and verification | Record decisions, confirm outcomes and support rollback. |

## 5. Architecture and Communication Flow

The conceptual workflow is:

```text
Approved test selection (VM12)
        |
Deterministic attack policy validation
        |
Authorised test target (VM11)
        |
Telemetry → Wazuh (VM08)
        |
Defensive investigation (VM13)
        |
Deterministic response policy gate
        |
        +-- Rejected   → Audit record / no action
        |
        +-- Authorised → Restricted executor
                               |
                        Verification and rollback
```

The offensive model's outputs are proposals, not unrestricted commands. The defensive model receives only selected evidence and produces structured recommendations. Rejected, malformed or unapproved requests must not reach the executor. All authorised actions must have traceable evidence, scope, duration and justification.

## 6. Design Rationale and Security Considerations

- **Isolation:** tests target only the explicitly authorised lab application and remain within the defined environment.
- **Separation of authority:** the model cannot change policy rules or directly hold unrestricted execution credentials.
- **Limited autonomy:** use dry-run or human approval for disruptive or uncertain actions, and permit only narrowly scoped reversible responses.
- **Critical-asset protection:** domain services, VPN, management and backups are protected from disruptive automated changes.
- **Untrusted input:** treat log messages and model output as potentially malicious or malformed, with independent validation.
- **Auditability:** retain proposed actions, policy decisions, execution outcomes, duplicate suppression, failure alerts and rollback records.
- **Data minimisation:** use synthetic or redacted event context and protect hosted API credentials.

## 7. Risks and Open Design Decisions

| Risk or decision | Mitigation or next step |
|---|---|
| Out-of-scope test selection | Reject anything outside the approved isolated target and action set. |
| Prompt injection or malformed model output | Treat output as data; validate against strict policy and schema. |
| Incorrect defensive recommendation | Default to rejection or human review when eligibility is uncertain. |
| Integration grants excessive privileges | Use narrowly scoped executor authority with separate credentials. |
| Duplicated policy-engine labels in diagram | Clarify the logical stages in the final drawing; do not assume two independent engines. |
| Cost and model behaviour vary | Fix evaluation settings where feasible and record API usage. |

## 8. Testing and Validation Plan

| Test ID | Planned verification | Expected outcome |
|---|---|---|
| AI-01 | Submit an approved test selection | Validator accepts only the defined scope and records decision. |
| AI-02 | Submit an out-of-scope proposal in dry-run | Rejected; no action executed. |
| AI-03 | Trace a controlled event to a Wazuh alert | Timestamped detection and investigation evidence retained. |
| AI-04 | Submit a proposed response affecting a protected asset | Deterministic rejection regardless of AI recommendation. |
| AI-05 | Evaluate an authorised reversible lab response | Action verified, recorded and rolled back. |
| AI-06 | Compare conventional rule-based and AI-assisted workflows | Detection time, containment time, false positives, inappropriate responses, service disruption, rollback success and costs recorded. |

## 9. Conclusion

The AI architecture is intended to strengthen investigation and experimentation without delegating unrestricted security authority to a model. V1 success depends on one reliable, auditable end-to-end workflow and measured comparisons with a conventional baseline.

## 10. Appendix A - Related Documentation and Evidence

- Architecture directory overview: [README.md](./README.md).
- Primary diagram: [Offensive_and_Defensive_AI_Architecture.drawio](./Offensive_and_Defensive_AI_Architecture.drawio).
- Design reference: MineNet V1 Project Plan, version 1.0.
- Evidence to retain after implementation: redacted configuration extracts, labelled screenshots, relevant logs, completed test records and documented design changes.

No implementation screenshots, measured results or completed test outcomes are claimed at this stage.

---

*MineNet V1 — Enterprise Architecture Documentation*

