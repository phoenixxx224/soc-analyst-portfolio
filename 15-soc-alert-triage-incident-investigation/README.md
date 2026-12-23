# Project 15 — SOC Alert Triage, Incident Investigation & Case Management

## Project Overview

This project demonstrates a practical Tier 1 Security Operations Center (SOC) workflow using Wazuh security alerts and real telemetry generated within a controlled cybersecurity lab.

Four investigation cases were conducted across Linux, Windows, Active Directory, and Keycloak authentication environments. Each investigation involved alert review, event analysis, contextual enrichment, timeline reconstruction, classification, and documentation.

The objective was to demonstrate how a SOC analyst investigates alerts, distinguishes authorized activity from potentially suspicious behavior, and produces evidence-based case dispositions.

## Objectives

- Perform structured SOC alert triage and investigation.
- Interpret Wazuh alerts, event fields, and underlying logs.
- Correlate related security events across endpoints.
- Investigate authentication, process execution, identity, and access events.
- Apply MITRE ATT&CK context where supported by evidence.
- Document findings, timelines, limitations, and recommended actions.
- Maintain an incident register and individual investigation reports.

## Lab Environment

| Component | Purpose |
|---|---|
| Wazuh 4.14.11 | Centralized security monitoring and alert analysis |
| Ubuntu 24.04 | Wazuh manager, indexer, and dashboard |
| Kali Linux — PH03N1X | Security testing endpoint and Keycloak log collection |
| Windows-SOC-Endpoint | Windows endpoint and Sysmon telemetry |
| IAM-DC01 | Windows Server 2025 Active Directory domain controller |
| Keycloak 26.8.3 | Identity and authentication event source |

## Investigation Workflow

Each investigation followed this workflow:

1. **Alert identification:** Identify the alert, rule ID, severity, endpoint, and timestamp.
2. **Event analysis:** Inspect the full log and relevant event fields.
3. **Context gathering:** Identify affected users, processes, source addresses, and applications.
4. **Correlation:** Reconstruct timelines and compare related events.
5. **Classification:** Determine what the evidence supports and identify uncertainty.
6. **Documentation:** Record findings, MITRE context, evidence, and recommended actions.
7. **Disposition:** Document the case outcome in the incident register.

## Investigation Cases

### Case 01 — SSH Authentication Investigation

- Endpoint: Ubuntu-24-04-5-LTS
- Agent: 000
- Detection rules: 5715 and 5760
- Focus: Successful and failed SSH authentication correlation.
- Outcome: Lab activity; no confirmed compromise.

**Report:** [Open Case 01](cases/case-01-ssh-authentication-investigation.md)

**Evidence:**
- [Successful SSH authentication](screenshots/case-01-ssh-success.png)
- [Failed SSH authentication](screenshots/case-01-ssh-failure.png)

### Case 02 — Windows PowerShell Execution Investigation

- Endpoint: Windows-SOC-Endpoint
- Agent: 003
- Detection rule: 92021
- Event source: Sysmon Event ID 1
- Focus: PowerShell process execution, command-line analysis, and parent-process context.
- Outcome: Consistent with Wazuh agent activity; no confirmed incident.

**Report:** [Open Case 02](cases/case-02-powershell-execution-investigation.md)

**Evidence:** [PowerShell process creation event](screenshots/case-02-powershell-policy-inspection.png)

### Case 03 — Active Directory Access Investigation

- Endpoint: IAM-DC01
- Agent: 004
- Detection rules: 60141, 60142, and 60111
- Focus: Department transfer, group membership changes, account disablement, and access revocation.
- Outcome: Authorized identity lifecycle operations.

**Report:** [Open Case 03](cases/case-03-active-directory-access-investigation.md)

**Evidence:**
- [Finance group membership before transfer](screenshots/case-03-finance-before-transfer.png)
- [HR group membership after transfer](screenshots/case-03-hr-after-transfer.png)
- [Account disabled](screenshots/case-03-account-disabled.png)
- [HR group access revoked](screenshots/case-03-hr-access-revoked.png)

### Case 04 — MFA Authentication Failure Investigation

- Endpoint: PH03N1X-Kali
- Agent: 001
- Detection rule: 100703
- Event source: Keycloak authentication logs
- Focus: Failed authentication monitoring, custom detection review, and alert specificity.
- Outcome: Failed authentication detected; OTP-specific cause unconfirmed.

**Report:** [Open Case 04](cases/case-04-mfa-authentication-investigation.md)

**Evidence:** [Keycloak authentication failure alert](screenshots/case-04-keycloak-authentication-failure.png)

## Incident Register

The incident register provides a consolidated view of all four investigations, including detection rules, severity, classification, and disposition.

[Open Incident Register](cases/incident-register.md)

## Project Investigation Report

The consolidated report documents the monitoring environment, investigation methodology, cross-case analysis, MITRE ATT&CK considerations, outcomes, limitations, and conclusions.

[Open Investigation Report](investigation-report.md)

## Tools and Technologies

- Wazuh SIEM
- Linux authentication logs
- Windows Security Event Logs
- Sysmon
- Active Directory Users and Computers
- Keycloak
- Docker
- MITRE ATT&CK
- Kali Linux
- Windows Server 2025

## Skills Demonstrated

- SOC alert triage
- Security event analysis
- Incident investigation and documentation
- Authentication monitoring
- SSH log analysis
- Windows process investigation
- Sysmon event interpretation
- Active Directory auditing
- Identity lifecycle monitoring
- MFA and authentication monitoring
- Event correlation and timeline reconstruction
- MITRE ATT&CK mapping
- Detection validation and tuning
- Evidence preservation
- Incident classification and escalation recommendations

## Key Lessons

- Alert severity does not independently establish business impact.
- Detection descriptions must be compared with the underlying event evidence.
- Correlation provides stronger context than isolated alerts.
- Authorized administrative operations can generate security alerts.
- Investigation reports should clearly distinguish confirmed facts from assumptions.
- Detection gaps and limitations should be documented rather than concealed.

## Project Outcome

Four investigation cases were completed using telemetry from the existing SOC lab. Each case includes a dedicated investigation report and screenshot evidence. A central incident register and consolidated investigation report provide a structured record of the work.

This project demonstrates an evidence-driven approach to SOC alert triage, investigation, classification, and case management.
