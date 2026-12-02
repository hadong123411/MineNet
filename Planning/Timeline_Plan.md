# MineNet V1 | Implementation Timeline

> **Author:** Ha Dong (GitHub: hadong123411)  
> **Date created:** 2 December 2026  
> **Document version:** 1.0  
> **Project:** MineNet V1 — Cloud Enterprise Cybersecurity Range  
> **Planning completion:** 2 December 2026  
> **Core feature completion target:** 24 January 2027  
> **Release target:** 31 January 2027  
> **Final deadline:** 5 February 2027  
> **Status:** Proposed implementation schedule  

## Table of Contents

- [1. Scope and Working Method](#1-scope-and-working-method)
- [2. Implementation Roadmap](#2-implementation-roadmap)
- [3. Detailed Schedule](#3-detailed-schedule)
- [4. Catch-Up and Contingency Rules](#4-catch-up-and-contingency-rules)
- [5. Definition of Done](#5-definition-of-done)

## 1. Scope and Working Method

The planning and architecture write-ups are scheduled for completion on 2 December. From 3 December, work focuses on deployment, configuration, validation, screenshot evidence and brief updates to existing reports; avoid rewriting documentation from scratch.

The target architecture retains all 13 VMs, ten logical subnet zones, separate DMZ and Database Zone, and an isolated security testing environment. WireGuard and remote-access VPN implementation are deferred outside this schedule. The Management Zone remains part of the architecture; establish a secure, approved administrative access method before deployment and avoid direct public management exposure.

The proposed expansion of authorised security testing to departmental workstations requires a documented scope revision, validated containment and recoverable synthetic datasets before any such experiment. VM11 remains the original designated target. Critical infrastructure remains protected.

Suggested working pattern: schedule three or four focused project sessions each week, with lighter screenshot/evidence organisation as time allows. Dates are target windows rather than mandatory daily commitments; designated catch-up blocks may also be used for rest. This schedule is ambitious and assumes Azure image/licensing compatibility, available capacity and progressively staged deployment.

**Standard task workflow:** Deploy → Configure → Test → Screenshot → Brief GitHub update → Deallocate unused compute.

## 2. Implementation Roadmap

| Period | Phase | Milestone | Buffer |
|---|---|---|---|
| 2 Dec | Plan | Architecture and VM reports ready | — |
| 3–6 Dec | Prepare | Azure account, budget, VNet and subnets ready | 6 Dec |
| 7–13 Dec | Build | OPNsense and validated network policy | 12–13 Dec |
| 14–20 Dec | Build | AD, departmental endpoints, shared services | 19–20 Dec |
| 21–27 Dec | Build | PostgreSQL and synthetic records | 24–27 Dec |
| 28 Dec–3 Jan | Build | Secure and isolated test applications | 2–3 Jan |
| 4–10 Jan | Observe | Wazuh, Sysmon and Suricata telemetry | 9–10 Jan |
| 11–17 Jan | Experiment | AI controllers and deterministic policy gates | 16–17 Jan |
| 18–24 Jan | Integrate | End-to-end controlled demonstration | 23–24 Jan |
| 25–31 Jan | Verify and release | Restore, validate, package and release V1 | 30–31 Jan |
| 1–5 Feb | Contingency | Fix blocking defects and finalise release | Entire period |

## 3. Detailed Schedule

### 2 December — Planning closeout

- [x] Complete architecture README and eight architecture reports.
- [ ] Complete the thirteen VM asset reports and master inventory.
- [ ] Reconcile subnet and placement inconsistencies; mark open decisions rather than inventing values.
- [ ] Confirm repository structure, ignore rules and evidence folders.
- [ ] Freeze V1 scope except essential implementation corrections.

**Exit evidence:** GitHub planning baseline and approved scope. No deployment required today.

### 3–6 December — Azure preparation

| Dates | Work package |
|---|---|
| 3 Dec | Confirm Azure subscription, applicable student credits, region, quotas, selected image compatibility, VM licensing and provisional cost estimates. Configure cost budgets and alerts, and decide how machines will be securely administered without WireGuard. |
| 4–5 Dec | Create resource group, VNet (10.10.0.0/16), ten planned subnets and baseline NSGs. Confirm edge/transit topology requirements, naming conventions and infrastructure definitions. |
| 6 Dec | Catch-up, resource review and evidence organisation. |

**Screenshot evidence:** resource group, VNet address space, subnet table and budget configuration (redacted).

**Exit gate:** cloud foundation and safe administrative access ready. No broad public exposure. Validate actual resources against the plan.

### 7–13 December — Network and firewall

| Dates | Work package |
|---|---|
| 7–8 Dec | Provision VM01 OPNsense using a supported Azure deployment pattern; configure approved interfaces, management restrictions and intended forwarding. |
| 9–10 Dec | Configure relevant UDRs, NIC forwarding, NSGs, stateful policies and controlled egress/NAT. Verify both traffic directions where inspection is required. |
| 11 Dec | Validate approved and prohibited flows using representative temporary or final endpoints; confirm firewall logging and independent recovery path. |
| 12–13 Dec | Catch-up, repair routing issues, screenshot configuration and update network diagrams if implementation differs. |

**Screenshot evidence:** appliance status, NICs, effective routes, firewall rules, allowed/denied connectivity and representative logs.

**Exit gate:** intended routing works, unauthorised traffic denied and no route bypass assumed without validation.

### 14–20 December — Identity and departmental workstations

| Dates | Work package |
|---|---|
| 14–15 Dec | Provision VM06 Windows Server; configure AD DS, DNS, departmental OUs, security groups and baseline policies. |
| 16–17 Dec | Provision VM02 IT, VM03 HR and VM04 Finance, join Windows clients to the domain and verify logins and GPO application. |
| 18 Dec | Provision VM05 Ubuntu Operations; configure named accounts, approved network access and essential file permissions. Validate Linux identity integration only if required; otherwise document it as deferred. Configure departmental SMB shares on VM06. |
| 19–20 Dec | Catch-up, test allowed/denied share access, correct DNS or permissions and capture evidence. |

**Screenshot evidence:** domain and OUs, group memberships, GPO result, domain-joined workstations, Linux configuration and share-access validation.

**Exit gate:** all five VMs in this phase are provisioned, representative domain authentication and least-privilege access work.

### 21–27 December — Database and synthetic documents

| Dates | Work package |
|---|---|
| 21–22 Dec | Provision VM07 PostgreSQL in the dedicated Database Zone. Configure roles, approved connectivity, schema and sample data. |
| 23 Dec | Generate the first fictional departmental file sets: IT, HR, Finance and Operations. Label records clearly as synthetic, allocate them according to asset inventories, verify file permissions and create recoverable baselines. |
| 24–27 Dec | Holiday/catch-up block. Finish incomplete AD or database work, populate additional synthetic records only if core services are ready, and take evidence. No new major dependency. |

**Screenshot evidence:** PostgreSQL status, schema and synthetic records, database-access validation, departmental sample files and share permissions. Do not publish sensitive credentials.

**Exit gate:** PostgreSQL operates with role restrictions; departmental assets contain representative synthetic records and recoverable baselines.

### 28 December–3 January — Application services

| Dates | Work package |
|---|---|
| 28–29 Dec | Provision VM10 in the DMZ and deploy the secure Flask/Nginx application with representative fictional business functionality. Validate approved access and security boundaries. |
| 30–31 Dec | Provision VM11 in the Isolated Testing Zone. Deploy the controlled test application and synthetic test files, verify that it has no unintended public exposure and retain a resettable baseline. |
| 1–3 Jan | Allow for New Year scheduling; complete access validation, clarify any intended database dependencies, capture evidence and catch up. |

**Screenshot evidence:** secure application, app service status, isolated test application, approved connectivity, isolation checks and relevant records.

**Exit gate:** two separate functional applications exist, with clearly enforced trust boundaries.

### 4–10 January — SOC and monitoring

| Dates | Work package |
|---|---|
| 4–5 Jan | Provision VM08 Wazuh and verify core manager, indexer/dashboard and administrative access. |
| 6–7 Jan | Enrol relevant Windows and Linux hosts; configure Sysmon where appropriate and collect representative authentication, endpoint, firewall and application events. |
| 8 Jan | Provision VM09 Suricata; implement a supported traffic-delivery design and check actual sensor visibility and alert forwarding. |
| 9–10 Jan | Catch-up and troubleshoot missing logs, resource limitations, parsing and monitoring coverage. Test a small set of detection rules. |

**Screenshot evidence:** Wazuh dashboard, enrolled agents, Sysmon events, representative Linux/firewall events, Suricata observations and correlated alerts.

**Exit gate:** representative endpoint, firewall, application and network telemetry are demonstrably available; gaps are explicitly documented.

### 11–17 January — AI development

| Dates | Work package |
|---|---|
| 11–12 Jan | Provision VM13 and build Python alert ingestion and AI-assisted investigation using synthetic/redacted data. Verify structured output and secure API key handling. |
| 13–14 Jan | Implement deterministic response policy validation, protected-asset restrictions, dry-run rejection, audit records and a narrowly authorised reversible response integration. |
| 15 Jan | Provision VM12 and build the controlled test-selection controller with independently enforced authorised scenario and target scope, time limits and stop controls. |
| 16–17 Jan | Catch-up; review approved/rejected proposals, verify model outputs cannot bypass policy and test failure handling. |

**Screenshot evidence:** application/service status, redacted AI investigation, accepted and rejected policy decisions, and audit evidence. Do not expose secrets.

**Exit gate:** both AI services operate with independent policy validation; no unrestricted execution authority.

### 18–24 January — End-to-end integration

| Dates | Work package |
|---|---|
| 18–19 Jan | Run representative authorised, isolated tests against VM11 and trace telemetry through Wazuh into the investigation workflow. |
| 20–21 Jan | Validate an approved temporary response in a controlled environment, record verification and rollback, and compare against the conventional rule-based baseline. |
| 22 Jan | Review proposed departmental target expansion. Proceed only with explicitly approved, isolated or cloned test assets, verified containment, synthetic records and a recoverable baseline; otherwise retain VM11 as the sole test target. |
| 23–24 Jan | Catch-up and integration fixes. Freeze core functionality, verify all 13 VM roles, record limitations and collect remaining feature evidence. |

**Screenshot evidence:** test ID and scope, event-to-alert sequence, AI recommendation, policy decision, verified approved response and rollback. Record actual results and any failures.

**Exit gate:** all core feature components operational or their blocking issues clearly recorded, with one complete repeatable end-to-end demonstration. No optional functionality added after 24 Jan.

### 25–31 January — Validation, resilience and release

| Dates | Work package |
|---|---|
| 25–26 Jan | Validate selected VM backup procedures, PostgreSQL restoration and test-file recovery. Secure backup credentials and storage outside testing scope. |
| 27 Jan | Rehearse documented infrastructure restoration/reactivation; finalise safe deployment and configuration artefacts; use Terraform/Ansible where implemented and verified. |
| 28 Jan | Execute final cross-zone, domain, application, telemetry and policy validation. Record response time, detection time, false positives, service impact, rollback outcome and cost where measurable. |
| 29 Jan | Complete screenshot placeholders, actual test outcomes, residual risk reassessment, root README, architecture corrections and final summary. |
| 30–31 Jan | Catch-up, final proofread, redaction audit, smoke test, demo recording if feasible and tag MineNet V1 release when acceptance criteria pass. |

**Exit evidence:** verified restoration and validation records, complete evidence links, final asset/architecture documentation, known limitations, release and archive procedure.

### 1–5 February — Final contingency

No new features. This is a reserved five-day recovery window, not a planned implementation phase.

- [ ] Fix remaining release-blocking issues or complete missed validation.
- [ ] Capture missing screenshots and correct documentation.
- [ ] Repeat affected tests and verify integration.
- [ ] Verify backups, secret redaction and archive/reactivation documentation.
- [ ] Finalise release by Friday, 5 February.
- [ ] Deallocate or remove unused paid infrastructure only after necessary data is safely preserved and recovery is tested.

If all acceptance criteria pass by 31 January, finish early.

## 4. Catch-Up and Contingency Rules

- Keep at least one or two buffer days per work period; use them for troubleshooting or rest.
- The Christmas and New Year blocks deliberately carry lighter workloads.
- Resolve blockers before dependent work; meanwhile, prepare synthetic files, sanitised configurations or evidence organisation offline.
- Stop adding features after 24 January.
- Defer advanced dashboards, expanded optional testing, hybrid identity, site-to-site connectivity, WireGuard and additional automation polish rather than sacrificing tested core functionality.
- Treat incomplete items honestly: do not mark a feature complete or a test passed without evidence.
- If a core component is still blocked on 31 January, prioritise the complete minimum viable demonstration during the final contingency. Record any remaining limitation rather than presenting an unfinished component as working.

## 5. Definition of Done

### Core V1 acceptance checklist

- [ ] All 13 planned VM roles provisioned and functionally verified, including both AI services.
- [ ] Ten planned logical subnet zones retained; approved/prohibited connectivity validated.
- [ ] OPNsense routing, NAT and policy enforcement verified for intended traffic paths.
- [ ] AD/DNS, representative domain joins, GPO and departmental SMB permissions validated.
- [ ] PostgreSQL and representative synthetic records operational.
- [ ] Secure DMZ application and isolated test application operational.
- [ ] Wazuh, Sysmon and Suricata deliver representative verified telemetry.
- [ ] Offensive AI controller selects only approved controlled tests; unauthorised proposals rejected.
- [ ] Defensive AI investigation and deterministic response policy work; one authorised reversible response verified, audited and rolled back.
- [ ] Synthetic departmental documents created and tested for appropriate access.
- [ ] At least one repeatable authorised end-to-end scenario demonstrated; aim for three if time permits.
- [ ] Representative file/database restoration and reactivation rehearsal verified.
- [ ] Actual test outcomes, risk updates, redacted screenshots and explanations completed.
- [ ] Root README, architecture and asset reports reflect actual implemented state.
- [ ] Budget review, backups, protected secrets and archive/reactivation runbook complete.
- [ ] WireGuard marked deferred, not claimed as implemented.
- [ ] Final release recorded by 5 February 2027.

**Portfolio milestone:** MineNet V1 is considered release-ready only when its core acceptance criteria are met. Optional extensions may be moved to V1.1, and unverified components must be reported accurately.

