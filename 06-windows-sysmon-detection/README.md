# Project 06: Windows Sysmon Detection with Wazuh

## 1. Project Overview

This project demonstrates the development, testing and validation of a custom Wazuh detection rule for Windows Sysmon Process Creation events.

The objective was to detect executions of `Notepad.exe` using Sysmon Event ID 1 and generate a corresponding Wazuh security alert.

**Environment**
- SIEM: Wazuh 4.14.11
- Endpoint telemetry: Windows Sysmon
- Detection engine: Wazuh Analysis Engine
- Event decoder: JSON
- Custom rule ID: 100100
- Severity: Level 5

## 2. Detection Objective

Identify process creation events satisfying all three conditions:

1. Event provider is `Microsoft-Windows-Sysmon`.
2. Sysmon Event ID is `1` (Process Create).
3. Process image ends with `notepad.exe`, case-insensitively.

## 3. Custom Detection Rule

Configuration file:

`/var/ossec/etc/rules/local_rules.xml`

```xml
<rule id="100100" level="5">
  <field name="win.system.providerName">Microsoft-Windows-Sysmon</field>
  <field name="win.system.eventID">1</field>
  <field name="win.eventdata.image" type="pcre2">(?i)notepad\.exe$</field>
  <description>Windows Sysmon: Notepad process creation detected</description>
  <group>windows,sysmon,process_creation,</group>
</rule>
```

The rule was validated using Wazuh's `wazuh-logtest` utility.

## 4. Three-Phase Wazuh Event Analysis

### Phase 1 — Pre-decoding

The event was submitted to Wazuh for analysis. The pre-decoding stage processes the incoming event and identifies available event metadata before field decoding.

![Phase 1 - Wazuh pre-decoding](docs/images/sysmon-notepad-alert.png)

### Phase 2 — Decoding

Wazuh's JSON decoder successfully extracted the Sysmon event fields.

Relevant fields included:

- `win.system.providerName`
- `win.system.eventID`
- `win.system.eventRecordID`
- `win.eventdata.image`
- `win.eventdata.parentImage`
- `win.eventdata.commandLine`

![Phase 2 - Wazuh JSON decoding](docs/images/sysmon-notepad-alert_2.png)

### Phase 3 — Rule Filtering

The decoded event matched custom rule `100100`.

The resulting detection was:

- Rule ID: `100100`
- Level: `5`
- Description: Windows Sysmon: Notepad process creation detected

![Phase 3 - Wazuh rule matching](docs/images/sysmon-notepad-alert_3.png)

## 5. End-to-End Alert Pipeline Validation

After confirming the three analysis phases, I performed an additional test to verify actual alert generation and indexing.

A genuine archived Windows Sysmon event was recovered from the Wazuh archive.

**Original event details**

| Field | Value |
|---|---|
| Original Windows agent ID | 003 |
| Original endpoint | Windows-SOC-Endpoint |
| Computer | phoenix |
| Event ID | 1 |
| Event record ID | 986 |
| Process | Notepad.exe |
| Parent process | PowerShell.exe |

The archived event was replayed through a temporary JSON localfile collector on the Ubuntu Wazuh manager.

The event successfully passed through:

1. Wazuh Logcollector
2. Wazuh Analysis Engine
3. Custom rule 100100
4. Alert generation
5. Filebeat
6. Wazuh Indexer
7. Wazuh Dashboard

The generated alert was confirmed in:

`/var/ossec/logs/alerts/alerts.json`

It was also indexed in:

`wazuh-alerts-4.x-2026.12.13`

## 6. Alert Investigation Details

The archived event contained useful process-investigation context:

| Field | Value |
|---|---|
| Sysmon event | Process Create |
| Event record | 986 |
| Process image | Notepad.exe |
| Parent image | PowerShell.exe |
| Process ID | 4372 |
| Parent process ID | 4576 |
| Integrity level | High |
| Original user | phoenix\gbenu |

The event's SHA256 hash was preserved in the alert for investigation and correlation.

## 7. Important Event Attribution Note

The original archived event originated from Windows agent `003`.

However, the validation replay was ingested locally through the Ubuntu Wazuh manager. Consequently, the generated alert was attributed to agent `000` (`Ubuntu-24-04-5-LTS`).

This distinction is important:

- The original event metadata identifies the Windows endpoint.
- The generated alert's agent identifies the manager-local replay source.

The test validates custom rule matching and the manager-side ingestion-to-indexing pipeline. It does not independently prove live Windows-agent forwarding.

## 8. Custom Rule Evidence

![Custom Wazuh detection rule](docs/images/custom-rule-100100.png)

## 9. Service Health and Cleanup

After validation, the temporary replay collector configuration and replay log file were removed.

The custom detection rule and indexed alert evidence were retained.

All four Wazuh services were confirmed active:

| Service | Status |
|---|---|
| wazuh-manager | Active |
| wazuh-indexer | Active |
| wazuh-dashboard | Active |
| filebeat | Active |

![Wazuh services after cleanup](docs/images/wazuh-services-healthy.png)

## 10. Skills Demonstrated

- Wazuh SIEM administration
- Custom XML detection-rule development
- Windows Sysmon event analysis
- JSON event decoding
- Three-phase Wazuh event analysis
- Security alert validation
- Event ingestion and indexing
- Process creation investigation
- SIEM troubleshooting
- Security evidence documentation

## 11. Conclusion

This project demonstrates the development and validation of a custom Wazuh detection rule for Windows Sysmon process creation events.

The three Wazuh analysis phases confirmed successful pre-decoding, JSON decoding and custom rule matching. The subsequent replay test confirmed that the event generated a persisted and indexed alert visible in the Wazuh Dashboard.

The validation was performed using genuine archived Windows telemetry without booting or modifying the Windows VM.

**Project status: Completed — custom detection and manager-side alert pipeline validated.**
