# Case 02: PowerShell Execution Investigation

## 1. Case Overview

| Field | Value |
|---|---|
| Case ID | SOC-2026-002 |
| Category | Windows Process Execution |
| Affected host | Windows-SOC-Endpoint |
| Wazuh agent | 003 |
| Agent IP | 192.168.56.102 |
| Sysmon Event ID | 1 — Process Create |
| Wazuh rule | 92021 |
| Alert severity | Level 3 |
| Status | Investigated — benign-looking agent activity |
| Executing account | NT AUTHORITY\SYSTEM |

## 2. Alert Description

Wazuh generated a low-level alert with the description:

Powershell was used to delete files or directories.

The event originated from Sysmon Operational telemetry and recorded a PowerShell process creation.

## 3. Event Evidence

- Timestamp: 2026-12-19 10:21:03 UTC
- Host: Windows-SOC-Endpoint
- Event Record ID: 4016
- Process: powershell.exe
- Process ID: 7056
- Parent process: wazuh-agent.exe
- Parent process ID: 3444
- Executing user: NT AUTHORITY\SYSTEM
- Integrity level: System
- Wazuh rule: 92021
- Rule level: 3

### Observed command line

    powershell secedit /export /cfg $env:TEMP\secpol.cfg; Get-Content $env:TEMP\secpol.cfg | Select-String "ResetLockoutCount"; Remove-Item $env:TEMP\secpol.cfg

## 4. Command Analysis

The recorded command performs three operations:

1. Exports the local Windows security policy to a temporary configuration file using secedit.
2. Searches the exported configuration for the ResetLockoutCount setting.
3. Deletes the temporary configuration file after inspection.

The parent process was the Wazuh agent executable, and the child process ran under NT AUTHORITY\SYSTEM.

These details are consistent with an agent-related security-policy inspection.

## 5. Detection and MITRE Context

Wazuh rule: 92021

Rule description: Powershell was used to delete files or directories.

MITRE ATT&CK metadata: T1070.004 — File Deletion.

The rule metadata provides investigative context. The observed command deletes a temporary configuration file created during the policy inspection. This alone does not demonstrate malicious evidence destruction or defense evasion.

## 6. Investigation Assessment

**Observed:** PowerShell process creation and deletion of a temporary security-policy export.

**Parent process:** Wazuh agent executable.

**Execution context:** Local SYSTEM account.

**Assessment:** Activity appears consistent with legitimate Wazuh agent operation. No evidence of malicious execution is established by this event alone.

**Disposition:** Investigated; no confirmed security incident.

## 7. Visual Evidence

![Wazuh PowerShell process creation event](../screenshots/case-02-powershell-policy-inspection.png)

## 8. Conclusion

This investigation demonstrates the importance of examining process command lines, parent-child relationships, execution accounts, and event context before classifying PowerShell activity as malicious.

A rule match is an investigative lead, not proof of compromise.
