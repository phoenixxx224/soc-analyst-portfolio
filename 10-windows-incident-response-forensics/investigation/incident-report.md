# Project 10 — Windows Incident Response & Forensic Investigation

## 1. Investigation overview

**Investigation date:** 19 December 2026  
**Endpoint:** Windows-SOC-Endpoint  
**Wazuh agent ID:** 003  
**Endpoint IP:** 192.168.56.102  
**SIEM:** Wazuh 4.14.11  
**Scope:** Controlled validation of Windows process-creation and PowerShell script-block telemetry.

This investigation evaluated whether Windows endpoint activity could be collected, forwarded, and investigated through Wazuh. The activity was deliberately generated in a controlled lab. It was not a response to a confirmed compromise.

## 2. Objectives

- Capture process-creation activity using Sysmon.
- Collect PowerShell Script Block Logging events (Event ID 4104).
- Confirm endpoint telemetry reaches the Wazuh manager.
- Review process context and relevant MITRE ATT&CK mappings.
- Preserve exported evidence and document its integrity.

## 3. Investigation findings

### Finding 1 — PowerShell process creation

Sysmon Event ID 1 recorded a PowerShell process launched by another PowerShell process.

- Wazuh rule: 92027
- Rule description: Powershell process spawned powershell instance
- Severity: Level 4
- MITRE ATT&CK: T1059.001 — PowerShell
- Endpoint user: phoenix\\gbenu
- Process image: powershell.exe
- Process ID: 5828
- Parent process ID: 2656
- Integrity level: High
- SHA-256: 529EE9D30EEF7E331B24E66D68205AB4554B6EB3487193D53ED3A840CA7DDE5D

The process command line contained the controlled test marker SOC-P10-FRESH-PROCESS-TEST. The marker file was created and its contents verified on the endpoint.

### Finding 2 — PowerShell Script Block Logging

Windows PowerShell Operational Event ID 4104 was successfully collected by the Wazuh agent and received by the manager.

The controlled marker SOC-P10-4104-INGESTION-TEST was verified in the manager's archives.json export.

The event was confirmed as collected telemetry. It is not represented in this report as a dedicated Wazuh alert.

### Finding 3 — Telemetry collection gap identified and corrected

The Windows Wazuh agent configuration initially did not include the Microsoft-Windows-PowerShell/Operational event channel.

The channel was added using the eventchannel log format, and the Wazuh agent service was restarted. A fresh controlled script-block test then confirmed Event ID 4104 ingestion by the manager.

## 4. Evidence preserved

The evidence directory contains:

- project10-sysmon-wazuh-evidence.json — exported Sysmon-related Wazuh records.
- project10-4104-wazuh-evidence.json — exported PowerShell Event ID 4104 records.
- project10-evidence-manifest.txt — SHA-256 integrity values for the exported JSON files.
- project10-evidence.tar.gz — original transferred evidence archive.

The archive's SHA-256 was checked on both Ubuntu and Kali and matched:

6c0d0c77b465c5c5758351242e4c8233bf6f5f6e39ebc42b1bc824376cb1a5d9

## 5. Assessment

The investigation successfully demonstrated:

1. Sysmon process-creation telemetry from the Windows endpoint.
2. Wazuh detection of PowerShell spawning another PowerShell process.
3. MITRE ATT&CK mapping to T1059.001.
4. PowerShell Event ID 4104 collection and forwarding to the Wazuh manager.
5. Identification and remediation of a missing event-channel collection configuration.

The observed activity was generated as part of controlled testing. The detections alone do not establish malicious execution or endpoint compromise.

## 6. Limitations

- The exercise validated selected process and PowerShell telemetry, not a complete enterprise incident-response lifecycle.
- The controlled 4104 marker was verified in the manager archives; it was not located as a matching dashboard alert.
- No claim of malware discovery, persistence, lateral movement, or data exfiltration is made.
- The investigation was performed on a lab endpoint.

## 7. Conclusion

The lab demonstrated an end-to-end Windows telemetry workflow using Sysmon, PowerShell Script Block Logging, the Wazuh agent, and the Wazuh manager. It also demonstrated how a collection gap can be identified, corrected, and validated with fresh endpoint activity.
