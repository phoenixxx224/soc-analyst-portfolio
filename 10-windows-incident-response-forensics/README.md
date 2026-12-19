# Project 10 — Windows Incident Response and Forensic Investigation

## Overview

This project demonstrates a practical Windows endpoint investigation using Sysmon, PowerShell logging and Wazuh SIEM.

A controlled investigation was performed against a Windows 11 endpoint to examine process creation telemetry, validate PowerShell Script Block Logging collection, identify a telemetry collection gap and document the investigation findings.

The exercise focused on evidence collection, event analysis, timeline reconstruction and accurate incident assessment.

## Investigation Environment

| Component | Configuration |
|---|---|
| Endpoint | Windows 11 |
| Endpoint hostname | Windows-SOC-Endpoint |
| Endpoint IP | 192.168.56.102 |
| Wazuh agent ID | 003 |
| SIEM | Wazuh 4.14.11 |
| Endpoint monitoring | Sysmon |
| PowerShell logging | PowerShell Operational |
| Virtualisation | Oracle VirtualBox |

## Investigation Objectives

- Examine Windows process creation events.
- Investigate PowerShell execution telemetry.
- Validate PowerShell Event ID 4104 collection.
- Identify and remediate a missing event-channel configuration.
- Correlate endpoint telemetry with Wazuh records.
- Build an investigation timeline and document findings.

## Investigation Workflow

### 1. Establish the Endpoint Baseline

Recorded the initial endpoint state and verified that Sysmon and the Wazuh agent services were running.

The investigation used controlled test activity and dedicated marker strings to distinguish generated events from unrelated system activity.

### 2. Investigate Process Creation

Analysed Sysmon Event ID 1, which records process creation activity.

A controlled PowerShell execution generated process telemetry that was received by Wazuh.

**Wazuh detection:**

| Field | Observation |
|---|---|
| Rule ID | 92027 |
| Severity | Level 4 |
| Description | PowerShell process spawned PowerShell instance |
| Event ID | Sysmon 1 |
| Process | powershell.exe |
| User | phoenix\gbenu |
| Process ID | 5828 |
| Parent process ID | 2656 |
| MITRE ATT&CK | T1059.001 — PowerShell |

The event provided process execution context, including the executable path, user, process identifiers and SHA256 hash.

### 3. Investigate PowerShell Script Block Logging

PowerShell Event ID 4104 records script block content when Script Block Logging is enabled.

The investigation initially identified a collection gap: the Windows Wazuh agent configuration did not include the PowerShell Operational event channel.

The following event-channel configuration was added to the agent configuration:

```xml
<localfile>
  <location>Microsoft-Windows-PowerShell/Operational</location>
  <log_format>eventchannel</log_format>
</localfile>
```

The Wazuh agent service was restarted, and a fresh controlled PowerShell process generated a test marker:

`SOC-P10-4104-INGESTION-TEST`

The resulting Event ID 4104 record was found in the Wazuh manager's raw event archives and attributed to agent 003.

**Validation result:** PowerShell Operational telemetry ingestion was confirmed.

The controlled 4104 event was verified in the manager archives. It was not independently confirmed as a dedicated alert in the Wazuh alerts index.

### 4. Evidence Correlation

The investigation correlated:

- Sysmon process creation telemetry.
- Wazuh Rule 92027 alert records.
- PowerShell Event ID 4104 archive records.
- Endpoint test markers.
- The recorded incident timeline.

The evidence is retained in JSON exports and supporting investigation documents.

## Key Findings

1. **PowerShell process execution detected:** Sysmon Event ID 1 was received and generated Wazuh Rule 92027.
2. **PowerShell logging collection gap identified:** The PowerShell Operational channel was initially absent from the Wazuh agent configuration.
3. **Collection gap remediated:** The event channel was configured and the agent restarted.
4. **Event ingestion validated:** A fresh controlled Event ID 4104 record was confirmed in Wazuh manager archives.

## MITRE ATT&CK Mapping

| Technique | ID | Relevance |
|---|---|---|
| Command and Scripting Interpreter: PowerShell | T1059.001 | PowerShell process execution observed during the controlled investigation |

## Evidence and Investigation Files

| File | Description |
|---|---|
| `investigation/incident-report.md` | Detailed incident investigation report |
| `investigation/findings.md` | Summary of investigation findings |
| `logs/incident-timeline.csv` | Chronological event timeline |
| `evidence/project10-sysmon-wazuh-evidence.json` | Exported Sysmon and Wazuh evidence |
| `evidence/project10-4104-wazuh-evidence.json` | PowerShell Event ID 4104 ingestion evidence |
| `evidence/project10-evidence-manifest.txt` | Evidence integrity manifest |
| `evidence/project10-evidence.tar.gz` | Original evidence archive |
| `evidence/project-10-sysmon-process-investigation.png` | Wazuh process investigation screenshot |
| `evidence/project-10-sysmon-process-investigation-2.png` | Additional process investigation screenshot |

## Security Assessment

The controlled investigation demonstrated that Wazuh could receive and generate an alert for the observed PowerShell process activity.

It also demonstrated the importance of validating event-channel coverage rather than assuming that enabling logging on an endpoint automatically makes the telemetry available to the SIEM.

The missing PowerShell Operational collection configuration was identified and corrected. Subsequent testing confirmed that Event ID 4104 reached the manager archives.

**Incident conclusion:** This was a controlled telemetry and detection validation exercise. The evidence does not establish that the endpoint was compromised.

## Limitations

- The activity was generated in a controlled lab environment.
- The investigation did not establish malicious execution or actual compromise.
- The controlled Event ID 4104 record was confirmed in raw archives, not as a dedicated Wazuh alert.
- Findings are limited to the collected endpoint and SIEM evidence.

## Skills Demonstrated

- Windows endpoint investigation.
- Sysmon process creation analysis.
- PowerShell Script Block Logging.
- Wazuh SIEM monitoring and alert investigation.
- Event-channel configuration and troubleshooting.
- Evidence correlation and timeline reconstruction.
- MITRE ATT&CK mapping.
- Incident reporting and forensic documentation.

---

**Environment:** Controlled personal SOC lab  
**Purpose:** Defensive cybersecurity learning and practical SOC investigation.
