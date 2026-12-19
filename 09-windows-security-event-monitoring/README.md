
# Project 09: Windows Security Event Log Monitoring & Account Activity Detection

## 1. Project Overview

This project demonstrates the collection, monitoring, and analysis of Windows Security Event Logs using Wazuh SIEM.

The objective was to build detection visibility around Windows local account lifecycle activities, including account creation, enablement, password reset attempts, modification, disablement, and deletion.

A Windows 11 endpoint was integrated with a Wazuh manager running on Ubuntu 24.04. Windows Security audit events were forwarded to Wazuh, where custom detection rules were implemented and validated alongside existing Wazuh rules.

The project simulates account administration activity and demonstrates how a SOC analyst can identify who performed an account operation, which account was affected, and what action occurred.

## 2. Lab Architecture

| Component | Configuration |
|---|---|
| SIEM platform | Wazuh 4.14.11 |
| Wazuh manager | Ubuntu 24.04 |
| Endpoint operating system | Windows 11 Home |
| Endpoint hostname | Windows-SOC-Endpoint |
| Wazuh agent ID | 003 |
| Endpoint IP address | 192.168.56.102 |
| Log source | Windows Security Event Channel |
| Detection engine | Wazuh Analysis Engine |

### Log Collection Workflow

1. Windows records account administration activity in its Security event log.
2. The Wazuh agent collects events from the Security event channel.
3. Events are forwarded to the Wazuh manager.
4. Wazuh decodes the Windows events and evaluates them against detection rules.
5. Matching events generate alerts that can be investigated in Threat Hunting.

## 3. Windows Audit Policy Configuration

The following Windows audit subcategories were enabled for both successful and failed events:

- User Account Management
- Security Group Management
- Group Membership
- Other Account Management Events

The audit configuration was applied from an elevated PowerShell session using:

```powershell
auditpol /set /subcategory:"User Account Management" /success:enable /failure:enable

auditpol /set /subcategory:"Security Group Management" /success:enable /failure:enable

auditpol /set /subcategory:"Group Membership" /success:enable /failure:enable

auditpol /set /subcategory:"Other Account Management Events" /success:enable /failure:enable
```

This configuration enables Windows to generate relevant account-management audit records.

The Wazuh agent was already configured to collect the Windows Security event channel.

## 4. Detection Engineering

Three custom Wazuh rules were created for important account activities.

The custom rules were added to the manager's local rules configuration.

### Custom Detection Rules

| Rule ID | Windows Event ID | Detection | Severity |
|---|---:|---|---:|
| 100401 | 4720 | User account created | 10 |
| 100402 | 4722 | User account enabled | 8 |
| 100403 | 4724 | Password reset attempted | 10 |

### Existing Wazuh Detections

Existing Wazuh rules also provided coverage for:

| Rule ID | Windows Event ID | Detection | Severity |
|---|---:|---|---:|
| 60110 | 4738 | User account changed | 8 |
| 60111 | 4725 | User account disabled | 8 |
| 60111 | 4726 | User account deleted | 8 |

This demonstrates how custom rules can extend built-in SIEM detection coverage rather than unnecessarily duplicating existing detections.

### Custom Rule Implementation

The three custom rules are included in:

[`rules/project09_windows_account_rules.xml`](rules/project09_windows_account_rules.xml)

The rules identify the Windows event ID and assign a severity level and MITRE ATT&CK technique mapping.

## 5. Controlled Detection Validation

A temporary local Windows account named `SOC-P09-Test` was used to generate controlled account lifecycle activity.

The following PowerShell operations were performed:

```powershell
$Password = ConvertTo-SecureString 'SocLab-Test2026!' -AsPlainText -Force

New-LocalUser -Name "SOC-P09-Test" -Password $Password -Description "Project 09 detection validation"

Disable-LocalUser -Name "SOC-P09-Test"

Enable-LocalUser -Name "SOC-P09-Test"

Remove-LocalUser -Name "SOC-P09-Test"
```

The resulting Windows Security events were successfully received and processed by Wazuh.

### Verified Detection Results

| Event ID | Observed Activity | Wazuh Rule | Result |
|---|---|---|---|
| 4720 | Account creation | 100401 | Detected |
| 4722 | Account enablement | 100402 | Detected |
| 4724 | Password reset attempt | 100403 | Detected |
| 4725 | Account disablement | 60111 | Detected |
| 4726 | Account deletion | 60111 | Detected |
| 4738 | Account modification | 60110 | Detected |

The password-reset event represents an audited reset attempt; it should not be interpreted as proof of a successful password change.

### Event Investigation

The resulting Wazuh alerts identified:

- **Initiating account:** `gbenu`
- **Target account:** `SOC-P09-Test`
- **Endpoint:** `Windows-SOC-Endpoint`
- **Agent ID:** `003`
- **Endpoint IP:** `192.168.56.102`

This information provides useful investigative context by identifying the account performing the operation and the account affected.

## 6. Wazuh Dashboard Evidence

The following screenshot shows the verified Project 09 alerts in Wazuh Threat Hunting.

![Project 09 Wazuh Dashboard – Windows Account Activity Detection](evidence/project-09-wazuh-account-activity-alerts.png)

The dashboard displays the account activity alerts, including:

- Custom account creation detection.
- Custom account enablement detection.
- Custom password-reset attempt detection.
- Existing account modification detection.
- Existing account disablement and deletion detection.

The dashboard filter used was:

```text
agent.id: "003" AND data.win.eventdata.targetUserName: "SOC-P09-Test"
```

The results showed 10 matching alert records for the controlled test.

## 7. MITRE ATT&CK Mapping

| Technique | Technique Name | Relevance |
|---|---|---|
| T1136.001 | Create Account: Local Account | Detecting local account creation |
| T1098 | Account Manipulation | Monitoring account changes and enablement |
| T1531 | Account Access Removal | Monitoring account disablement and deletion |

## 8. Security Significance

Unexpected account lifecycle activity can indicate suspicious persistence, unauthorized account administration, or attempts to disrupt legitimate access.

For a SOC analyst, monitoring these events helps answer important investigative questions:

- Was a new account created unexpectedly?
- Which user or administrator initiated the operation?
- Was an account enabled or modified?
- Was a password reset attempted?
- Was an account disabled or deleted?
- Which endpoint generated the activity?

Centralizing these records in Wazuh gives analysts a searchable view of Windows account activity and supports further investigation.

## 9. Skills Demonstrated

- Wazuh SIEM configuration and administration
- Windows Security Event Log monitoring
- Windows audit policy configuration
- Custom Wazuh detection engineering
- Windows account lifecycle investigation
- Event ID analysis
- Alert validation and triage
- MITRE ATT&CK mapping
- SIEM dashboard investigation

## 10. Project Outcome

Successfully configured and validated Windows account activity monitoring using Wazuh.

Three custom detection rules were implemented, and existing Wazuh rules provided additional coverage. The controlled test generated the expected alerts, which were confirmed in both the Wazuh manager's alert records and the Wazuh Dashboard.

**Project Status: Completed and Validated.**
