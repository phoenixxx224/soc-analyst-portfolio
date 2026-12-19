# Project 10 — Analyst Findings

## Finding 01: PowerShell process execution

**Status:** Confirmed  
**Source:** Sysmon Event ID 1  
**Wazuh rule:** 92027  
**MITRE ATT&CK:** T1059.001 — PowerShell

A PowerShell process was observed spawning another PowerShell process. The event included process IDs, executable path, user context, integrity level, command line, parent process information, and SHA-256 hash.

The process executed a controlled test that created a marker file on the Windows endpoint.

**Assessment:** PowerShell process execution was successfully detected and forwarded to Wazuh. The event is not, by itself, evidence of malicious activity.

## Finding 02: PowerShell script-block telemetry

**Status:** Confirmed  
**Source:** Microsoft-Windows-PowerShell/Operational  
**Event ID:** 4104

A controlled PowerShell script-block event containing the marker `SOC-P10-4104-INGESTION-TEST` was found in the Wazuh manager archives.

**Assessment:** PowerShell Script Block Logging telemetry successfully reached the Wazuh manager after the event channel was configured on the agent.

## Finding 03: Event collection configuration gap

**Status:** Resolved  
**Affected component:** Windows Wazuh agent

The PowerShell Operational event channel was initially absent from the agent's configuration. It was added with the `eventchannel` log format, and the agent service was restarted.

A fresh test subsequently confirmed successful Event ID 4104 ingestion.

**Assessment:** The investigation identified and corrected a telemetry collection gap.

## Analyst conclusion

The controlled investigation validated process monitoring, PowerShell script-block collection, SIEM ingestion, and basic event triage.

No confirmed compromise was established. All test activity was intentionally generated within the lab.
