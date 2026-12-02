# MineNet V1 | SOC and Security Monitoring Architecture Report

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

MineNet's SOC is designed to centralise endpoint, network, firewall and service telemetry to support threat detection and investigation. Wazuh provides the core SIEM capabilities, Sysmon supplies detailed Windows endpoint events and Suricata provides visibility into traffic deliberately delivered to its sensor. Defensive AI extends the investigation workflow through policy-governed recommendations.

## 2. Introduction and Scope

The SOC architecture covers telemetry sources, collection, ingestion, detection and investigation. The intended deployment places VM08, VM09 and VM13 in 10.10.50.0/24. Monitoring is introduced in stages; advanced rules, vulnerability information, enrichment and incident workflows are planned and not assumed to be available immediately.

## 3. Architecture Diagram

**Figure 1: SOC and Security Monitoring Architecture Report**

[Open the original architecture diagram](./SOC_and_Security_Monitoring_Architecture.drawio)

The diagram is maintained in editable Draw.io format. Download the original `.drawio` file from GitHub, open [Draw.io (diagrams.net)](https://app.diagrams.net/), and select **File → Open From → Device** to view it. Figure 1 represents the intended logical design, not a verified deployment.

## 4. Key Components and Responsibilities

| Layer | Components and functions |
|---|---|
| Windows sources | VM02, VM03, VM04, VM06; Windows security events and Sysmon. |
| Linux sources | VM05, VM07, VM10, VM11; authentication, system and application events. |
| Network sources | VM01 OPNsense firewall logs and VM09 Suricata IDS alerts. |
| Collection | Wazuh agents and validated log-forwarding integrations. |
| SIEM | VM08 Wazuh; ingestion, detection rules, correlation, file integrity and vulnerability monitoring. |
| Investigation | SOC workflow and VM13 AI-assisted analysis. |
| Response | Separate deterministic policy engine and restricted OPNsense/Wazuh integration. |

## 5. Architecture and Communication Flow

1. Endpoints and infrastructure generate representative security events.
2. Agents and approved forwarding paths collect relevant logs and transmit them to VM08.
3. Wazuh applies configured decoding and detection logic, creating alerts for qualifying events.
4. A selected alert and necessary context are provided to VM13 for additional analysis.
5. The SOC reviews the evidence and recommended response. Any automated action is evaluated by the policy engine independently of model output.
6. The result, timestamps, decision and verification evidence are retained for evaluation.

Suricata must receive traffic through a deliberate, supported network design. Its placement in the SOC subnet alone does not provide complete VNet visibility.

## 6. Design Rationale and Security Considerations

Centralisation supports correlation across host and network observations. Custom rules should be validated against both representative malicious test events and benign activity to understand false positives. Time synchronisation, asset identifiers and consistent event fields are important for reconstructing timelines.

Monitoring access should be restricted to authorised personnel. Synthetic or redacted events are used for the hosted AI workflow; irrelevant credentials or sensitive log fields must not be transmitted. Log retention and index sizing should balance investigation value against storage and operating cost.

## 7. Risks and Open Design Decisions

| Risk or decision | Mitigation or next step |
|---|---|
| Missing Suricata traffic visibility | Select a supported delivery method and validate observed flows. |
| Incomplete logs or decoder failures | Test representative events from every intended source. |
| High false-positive volume | Tune rules against benign and controlled test events. |
| Log growth and resource constraints | Set retention targets, monitor resource usage and size VM08 appropriately. |
| Alert-to-AI integration not finalised | Validate a narrowly scoped forwarding/callback path. |

## 8. Testing and Validation Plan

| Test ID | Planned verification | Expected outcome |
|---|---|---|
| SOC-01 | Generate representative Windows events | Relevant Sysmon and native logs received. |
| SOC-02 | Generate Linux authentication events | Agent data ingested with correct host identity. |
| SOC-03 | Produce representative firewall decisions | Relevant OPNsense events received. |
| SOC-04 | Observe approved traffic through sensor design | Suricata visibility verified for intended flows. |
| SOC-05 | Evaluate a custom detection with test and benign events | Detection and false-positive results recorded. |
| SOC-06 | Trace selected alert to AI investigation | Context and timestamped investigation output retained. |

## 9. Conclusion

The SOC provides the observation layer required to evaluate MineNet's security controls. Its effectiveness will be assessed through telemetry coverage, detection quality, reproducibility and evidence-driven investigations.

## 10. Appendix A - Related Documentation and Evidence

- Architecture directory overview: [README.md](./README.md).
- Primary diagram: [SOC_and_Security_Monitoring_Architecture.drawio](./SOC_and_Security_Monitoring_Architecture.drawio).
- Design reference: MineNet V1 Project Plan, version 1.0.
- Evidence to retain after implementation: redacted configuration extracts, labelled screenshots, relevant logs, completed test records and documented design changes.

No implementation screenshots, measured results or completed test outcomes are claimed at this stage.

---

*MineNet V1 — Enterprise Architecture Documentation*

