# Project 12: Privileged Account Monitoring and IAM Security Auditing

![Platform](https://img.shields.io/badge/Platform-Windows%20Server%202025-blue)
![SIEM](https://img.shields.io/badge/SIEM-Wazuh%204.14.11-005571)
![Domain](https://img.shields.io/badge/Active%20Directory-phoenixlab.local-blue)
![Focus](https://img.shields.io/badge/Focus-IAM%20%7C%20SOC%20Monitoring-orange)

## 1. Project Overview

Privileged accounts represent some of the highest-risk identities in an enterprise environment. These accounts have elevated permissions that allow them to administer systems, modify security configurations, manage users, access sensitive resources, and perform other security-critical operations.

If privileged accounts are misused, compromised, or inadequately monitored, an attacker may be able to obtain extensive access to an organization's infrastructure.

This project demonstrates the practical implementation of privileged-account monitoring and Identity and Access Management (IAM) security auditing in a Windows Server Active Directory environment.

The lab combines Active Directory administration, Windows Security auditing, and Wazuh SIEM monitoring to demonstrate how privileged identities and their associated activities can be reviewed and investigated.

The exercise involved:

- Reviewing privileged Active Directory accounts.
- Examining Domain Admins and Administrators group membership.
- Inspecting the domain Administrator account.
- Reviewing Windows Sensitive Privilege Use auditing.
- Monitoring privileged service and object operations.
- Forwarding Windows Security events to Wazuh.
- Investigating security alerts and their underlying event data.
- Reviewing detection rules and MITRE ATT&CK mappings.

The project focuses on understanding what happened, which identity was involved, what privilege was requested, which process was associated with the event, and how the SIEM classified the activity.

## 2. Project Objectives

The primary objectives were to:

1. Understand how privileged identities are managed in Active Directory.
2. Review membership of security-sensitive administrative groups.
3. Inspect administrative account properties and group assignments.
4. Understand the principle of least privilege.
5. Configure and review Windows Sensitive Privilege Use auditing.
6. Investigate Windows Security Event IDs 4673 and 4674.
7. Collect Windows Security events through the Wazuh agent.
8. Investigate privileged-operation alerts in the Wazuh dashboard.
9. Interpret Windows audit outcomes without automatically classifying them as attacks.
10. Understand how Windows security telemetry supports IAM and SOC investigations.

## 3. Lab Architecture

The environment consisted of a Windows Server Active Directory domain controller connected to a Wazuh SIEM manager through a host-only virtual network.

### Architecture

```text
+-------------------------------------------+
|           Windows Server VM              |
|                                           |
|  Host: IAM-DC01                           |
|  OS: Windows Server 2025                  |
|  Domain: phoenixlab.local                 |
|                                           |
|  Active Directory                        |
|  - Administrator account                 |
|  - Domain Admins group                    |
|  - Administrators group                   |
|                                           |
|  Windows Security Auditing                |
|  - Event ID 4673                          |
|  - Event ID 4674                          |
|                                           |
|  Wazuh Agent 004                          |
|  IP: 192.168.56.20                        |
+--------------------+----------------------+
                     |
                     | Windows Security events
                     |
                     v
+-------------------------------------------+
|             Ubuntu Wazuh VM               |
|                                           |
|  Wazuh Manager 4.14.11                    |
|  IP: 192.168.56.10                        |
|                                           |
|  Event decoding                           |
|  Rule matching                            |
|  Alert generation                         |
|  Security investigation                   |
+-------------------------------------------+
                     |
                     v
+-------------------------------------------+
|             Wazuh Dashboard               |
|                                           |
|  Threat Hunting                           |
|  Events                                   |
|  Rule investigation                       |
|  Event field analysis                     |
+-------------------------------------------+
```

### Lab components

| Component | Configuration |
|---|---|
| SIEM platform | Wazuh 4.14.11 |
| SIEM operating system | Ubuntu 24.04 |
| Windows endpoint | Windows Server 2025 Standard Evaluation |
| Windows hostname / agent name | IAM-DC01 |
| Active Directory domain | phoenixlab.local |
| NetBIOS domain | PHOENIXLAB |
| Windows agent ID | 004 |
| Windows endpoint IP | 192.168.56.20 |
| Wazuh manager IP | 192.168.56.10 |
| Windows event source | Security |
| Virtualization | Oracle VirtualBox |

## 4. Active Directory and IAM Administration

The first phase focused on reviewing privileged identities and administrative group assignments in Active Directory.

The purpose was to understand which identities have elevated access and where administrative privileges are assigned.

### 4.1 Domain Admins Membership Review

The Domain Admins group is a highly privileged Active Directory security group.

Its members have extensive administrative privileges within the domain.

Using Active Directory Users and Computers, the group's membership was inspected to identify the accounts assigned to this privileged group.

**Investigation considerations:**

- Are all listed members expected to have domain-wide administrative access?
- Are privileged memberships limited to authorized administrative identities?
- Are there unnecessary or unexpected accounts?
- Should administrative access be reviewed periodically?

Evidence:

![Domain Admins group membership](screenshots/01-domain-admins-membership.png)

### 4.2 Administrator Account Review

The domain Administrator account was inspected through Active Directory Users and Computers.

The review focused on account properties and group memberships.

Important IAM considerations include:

- Account ownership and purpose.
- Administrative group assignments.
- Whether elevated access is justified.
- Whether privileged identities are appropriately managed.
- Whether unnecessary privileges can be removed.

Evidence:

![Administrator account properties](screenshots/02-administrator-account-properties.png)

### 4.3 Administrators Group Membership Review

The built-in Administrators group was also inspected.

This review helps identify accounts with local or domain-controller administrative permissions through group membership.

Administrative membership should be restricted to authorized identities and reviewed regularly.

Evidence:

![Administrators group membership](screenshots/03-administrators-group-membership.png)

### 4.4 IAM Security Considerations

The review demonstrates several important IAM principles:

**Least privilege:** Users should receive only the permissions required to perform their responsibilities.

**Privileged access review:** Administrative group membership should be periodically examined.

**Account accountability:** Privileged actions should be traceable to the identity and logon session involved.

**Separation of duties:** Administrative responsibilities should be appropriately distributed where operational requirements allow.

**Monitoring:** Privileged identities require additional monitoring because of the potential impact of misuse.

This phase focused on reviewing the existing lab configuration rather than unnecessarily changing privileged group membership.

## 5. Windows Security Auditing Configuration

The second phase focused on Windows security telemetry.

Windows Advanced Audit Policy provides granular control over which security activities are recorded in the Security event log.

For this project, the Sensitive Privilege Use subcategory was reviewed.

### 5.1 Audit Policy Configuration

The configuration was accessed through:

```text
Local Security Policy
  > Advanced Audit Policy Configuration
    > System Audit Policies
      > Privilege Use
        > Audit Sensitive Privilege Use
```

The audit policy was configured for:

- Success
- Failure

This allows Windows to record relevant successful and unsuccessful sensitive privilege-use operations.

Evidence:

![Sensitive Privilege Use audit policy](screenshots/04-sensitive-privilege-audit-policy.png)

### 5.2 Events Selected for Investigation

Two Windows Security event IDs formed the primary focus of this project.

| Event ID | Event description | Monitoring purpose |
|---|---|---|
| 4673 | A privileged service was called | Monitor privileged service operations |
| 4674 | An operation was attempted on a privileged object | Monitor privileged object operations |

These events provide useful investigation context, including:

- Subject account.
- Account SID.
- Account domain.
- Logon ID.
- Process name.
- Process ID.
- Requested privilege.
- Audit outcome.

An audit event is not automatically evidence of malicious activity. Its significance depends on the account, process, requested operation, outcome, and surrounding events.

## 6. Event Analysis: Event ID 4673

### 6.1 Event Description

Windows Security Event ID 4673 records an attempt to perform a privileged service operation.

It can help analysts investigate sensitive privilege usage and identify the account and process associated with the operation.

### 6.2 Observed Event

The following event was collected from the Windows Server endpoint:

| Field | Observed value |
|---|---|
| Event ID | 4673 |
| Event record ID | 4084 |
| Computer | WIN-U9FFT9296MF.phoenixlab.local |
| Account | PHOENIXLAB\Administrator |
| Privilege | SeTcbPrivilege |
| Process | C:\Windows\System32\svchost.exe |
| Process ID | 0x3d8 |
| Logon ID | 0x365169 |
| Audit outcome | AUDIT_FAILURE |
| Event time | 2026-12-21 13:49:53 UTC |

The event identified the domain Administrator account as the subject of the operation.

The requested privilege was `SeTcbPrivilege`, and the associated process was `svchost.exe`.

The event outcome was `AUDIT_FAILURE`.

### 6.3 Security Significance

`SeTcbPrivilege` is a highly sensitive Windows privilege associated with acting as part of the operating system.

Its presence in an event deserves contextual investigation.

An analyst should examine:

- Whether the operation was expected.
- Whether the account was legitimately performing administrative activity.
- Which process requested the privilege.
- Whether related events occurred in the same logon session.
- Whether the activity correlates with other suspicious behavior.

The recorded audit failure does not establish that the privilege was successfully exercised.

### 6.4 Windows Event Evidence

![Windows Event ID 4673 privileged service operation](screenshots/05-event-4673-privileged-service.png)

## 7. Event Analysis: Event ID 4674

### 7.1 Event Description

Windows Security Event ID 4674 records an attempt to perform an operation on a privileged object.

It provides information about the subject, object server, requested access, process, and associated privileges.

### 7.2 Observed Event

The investigated Administrator event contained the following information:

| Field | Observed value |
|---|---|
| Event ID | 4674 |
| Event record ID | 3948 |
| Account | PHOENIXLAB\Administrator |
| Privilege | SeTcbPrivilege |
| Process | C:\Windows\System32\winlogon.exe |
| Process ID | 0xf84 |
| Logon ID | 0x365169 |
| Object server | Security |
| Access mask | 0 |
| Audit outcome | AUDIT_FAILURE |
| Event time | 2026-12-21 12:52:59 UTC |

The event recorded an unsuccessful privileged-object operation associated with the domain Administrator account.

### 7.3 Security Significance

Event 4674 is useful when investigating privileged access to security-sensitive objects.

The analyst should consider:

- Which account requested the operation?
- What object server was involved?
- What access was requested?
- Which process initiated the operation?
- Was the operation expected?
- Are there related events associated with the same logon ID?

The access mask and requested privilege should be interpreted together with the complete event context.

The observed `AUDIT_FAILURE` outcome does not demonstrate that the requested operation succeeded.

### 7.4 Windows Event Evidence

![Windows Event ID 4674 privileged object operation](screenshots/06-event-4674-privileged-object.png)

## 8. Wazuh SIEM Integration

The third phase focused on collecting and investigating Windows Security events through Wazuh.

The Windows Server endpoint was enrolled as a Wazuh agent.

### Agent information

| Field | Value |
|---|---|
| Agent name | IAM-DC01 |
| Agent ID | 004 |
| Agent IP | 192.168.56.20 |
| Manager | Ubuntu-24-04-5-LTS |
| Log source | Windows Security EventChannel |

The Wazuh agent collected Windows Security events and forwarded them to the manager.

The Wazuh Windows EventChannel decoder processed the incoming records, allowing the rules engine to evaluate their fields.

### Processing workflow

```text
Windows Security Log
        |
        v
Wazuh Windows Agent
        |
        v
Wazuh Manager
        |
        v
Windows EventChannel Decoder
        |
        v
Wazuh Detection Rules
        |
        v
Wazuh Alerts
        |
        v
SOC Investigation
```

## 9. Wazuh Detection Analysis

The live investigation confirmed that Wazuh classified the observed privileged-operation events using its built-in Windows Security rules.

### 9.1 Event 4673 — Wazuh Rule 60107

| Field | Value |
|---|---|
| Windows Event ID | 4673 |
| Wazuh rule ID | 60107 |
| Rule description | Failed attempt to perform a privileged operation |
| Alert level | 4 |
| Account | PHOENIXLAB\Administrator |
| Privilege | SeTcbPrivilege |
| Process | svchost.exe |
| Audit outcome | AUDIT_FAILURE |

Wazuh rule `60107` classified the event as a failed privileged operation.

The alert included the MITRE ATT&CK mapping:

- Technique: T1078 — Valid Accounts
- Associated tactics: Defense Evasion, Persistence, Privilege Escalation, Initial Access.

This mapping is provided by the Wazuh detection rule. It does not independently prove that the account was compromised or that an attacker was present.

**Live Wazuh evidence:**

![Wazuh detection of privileged service operation](screenshots/07-privileged-service-detection.png)

### 9.2 Event 4674 — Wazuh Rule 60104

| Field | Value |
|---|---|
| Windows Event ID | 4674 |
| Wazuh rule ID | 60104 |
| Rule description | Windows audit failure event |
| Alert level | 5 |
| Account | PHOENIXLAB\Administrator |
| Privilege | SeTcbPrivilege |
| Process | winlogon.exe |
| Audit outcome | AUDIT_FAILURE |

Wazuh rule `60104` classified the investigated Event ID 4674 as a Windows audit failure.

Unlike rule `60107`, this is a general Windows audit-failure classification rather than a dedicated privileged-object detection rule.

The event fields were therefore important for identifying the specific operation and account involved.

**Live Wazuh evidence:**

![Wazuh detection of privileged object operation](screenshots/08-privileged-object-detection.png)

### 9.3 Alert Investigation

The alert investigation examined the decoded event fields and Wazuh classification.

The following information was reviewed:

- Agent identity.
- Windows event ID.
- Event record ID.
- Subject username and domain.
- Subject SID.
- Logon ID.
- Process name and process ID.
- Requested privilege.
- Windows audit outcome.
- Wazuh rule ID.
- Alert description and severity.
- MITRE ATT&CK metadata where available.

This demonstrates how an analyst can move from a SIEM alert to the underlying Windows event context.

Evidence:

![Privileged account investigation details](screenshots/09-privileged-account-investigation.png)

## 10. Investigation Findings

The investigation confirmed that Windows generated privileged-operation audit events associated with the domain Administrator account.

Wazuh successfully received and classified the events.

### Key observations

1. Event ID 4673 recorded an unsuccessful privileged service operation involving `SeTcbPrivilege`.
2. Event ID 4674 recorded an unsuccessful privileged-object operation involving the same requested privilege.
3. Both investigated events were associated with `PHOENIXLAB\Administrator`.
4. Both events contained the logon ID `0x365169`.
5. The events involved different Windows processes.
6. Wazuh classified Event 4673 using rule `60107`.
7. Wazuh classified Event 4674 using rule `60104`.

### Correlation considerations

The shared logon ID provides a useful correlation point because it identifies the logon session associated with both events.

However, the events occurred at different times and involved different processes.

Their shared account and logon ID do not independently establish a malicious sequence.

### Analyst assessment

The observed events represent security-relevant privileged-operation failures that warrant contextual review.

There is insufficient evidence from these two events alone to conclude that:

- The Administrator account was compromised.
- An attacker successfully exercised `SeTcbPrivilege`.
- Privilege escalation occurred.
- A malicious process executed.

The correct SOC approach is to preserve the evidence, examine surrounding activity, and correlate additional authentication and system events before assigning a malicious classification.

## 11. Custom Wazuh Rules

Two Project 12 custom rules were configured in:

```text
/var/ossec/etc/rules/project12_privileged_account.xml
```

### Rule 100601

Intended to identify Administrator-related Event ID 4673 records.

| Property | Configuration |
|---|---|
| Custom rule ID | 100601 |
| Parent rule | 60107 |
| Windows Event ID | 4673 |
| Username condition | Administrator |
| Configured alert level | 10 |

### Rule 100602

Intended to identify Administrator-related Event ID 4674 records.

| Property | Configuration |
|---|---|
| Custom rule ID | 100602 |
| Parent rule | 60104 |
| Windows Event ID | 4674 |
| Username condition | Administrator |
| Configured alert level | 10 |

Both rules were configured and passed Wazuh analysis configuration validation.

However, neither custom rule produced a confirmed live alert during this exercise.

The live evidence presented in this project therefore uses the built-in Wazuh rules `60107` and `60104`.

The custom rules are included as configuration work, not as verified operational detections.

## 12. MITRE ATT&CK Mapping

The live Wazuh detection for Event ID 4673 included the following mapping:

| Technique | Name | Context |
|---|---|---|
| T1078 | Valid Accounts | Wazuh's classification of the privileged operation |

The mapping provides a useful investigation reference for activity involving legitimate account identities.

It should not be interpreted as proof of adversarial use of a valid account.

## 13. Recommended SOC Investigation Workflow

When investigating privileged-operation alerts in a production environment, an analyst should:

1. Identify the account associated with the event.
2. Verify whether the account is expected to perform privileged operations.
3. Examine the requested privilege and operation.
4. Identify the process associated with the event.
5. Review the Windows audit outcome.
6. Correlate the event with the associated logon ID.
7. Review relevant authentication events, including 4624 and 4625.
8. Examine other privileged activity and administrative group changes.
9. Establish whether the activity is expected, unusual, or unauthorized.
10. Document findings and escalate when additional evidence supports suspicious activity.

Potential follow-up event IDs include:

| Event ID | Investigation value |
|---|---|
| 4624 | Successful logon |
| 4625 | Failed logon |
| 4648 | Explicit credentials used |
| 4672 | Special privileges assigned to a new logon |
| 4673 | Privileged service operation |
| 4674 | Privileged object operation |

These events provide additional context and should be correlated rather than interpreted independently.

## 14. Project Limitations

This was a controlled lab exercise, not a production incident.

The following limitations are important:

- The investigation focused on selected privileged-operation events.
- The observed 4673 and 4674 Administrator events had audit-failure outcomes.
- An audit failure does not automatically indicate malicious behavior.
- The custom rules passed configuration validation but were not confirmed as live detections.
- The investigation did not establish account compromise or successful privilege escalation.
- Further correlation would be required for a real incident assessment.

These limitations are documented to ensure that the conclusions accurately reflect the available evidence.

## 15. Skills Demonstrated

### Identity and Access Management

- Active Directory administration.
- Privileged account inspection.
- Domain Admins membership review.
- Administrators group review.
- Administrative access auditing.
- Least-privilege principles.
- Privileged identity risk awareness.

### Windows Security

- Advanced Audit Policy configuration.
- Sensitive Privilege Use auditing.
- Windows Security Event ID analysis.
- Account and logon-session investigation.
- Process and privilege context analysis.

### Security Operations

- Wazuh SIEM monitoring.
- Windows EventChannel collection.
- Event decoding and rule classification.
- SIEM alert investigation.
- Event correlation.
- MITRE ATT&CK interpretation.
- Custom Wazuh rule configuration and validation.
- Security investigation documentation.

## 16. Project Evidence Gallery

All nine screenshots collected during the exercise are included below.

### Active Directory and IAM

**01 — Domain Admins Membership**

![Domain Admins membership](screenshots/01-domain-admins-membership.png)

**02 — Administrator Account Properties**

![Administrator account properties](screenshots/02-administrator-account-properties.png)

**03 — Administrators Group Membership**

![Administrators group membership](screenshots/03-administrators-group-membership.png)

### Windows Security Auditing

**04 — Sensitive Privilege Use Audit Policy**

![Sensitive Privilege Use audit policy](screenshots/04-sensitive-privilege-audit-policy.png)

**05 — Windows Event ID 4673**

![Windows Event ID 4673](screenshots/05-event-4673-privileged-service.png)

**06 — Windows Event ID 4674**

![Windows Event ID 4674](screenshots/06-event-4674-privileged-object.png)

### Wazuh SIEM Monitoring

**07 — Wazuh Privileged Service Detection**

![Wazuh privileged service detection](screenshots/07-privileged-service-detection.png)

**08 — Wazuh Privileged Object Detection**

![Wazuh privileged object detection](screenshots/08-privileged-object-detection.png)

**09 — Privileged Account Investigation**

![Privileged account investigation](screenshots/09-privileged-account-investigation.png)

## 17. Project Structure

```text
12-privileged-account-monitoring/
├── README.md
├── investigation-report.md
└── screenshots/
    ├── 01-domain-admins-membership.png
    ├── 02-administrator-account-properties.png
    ├── 03-administrators-group-membership.png
    ├── 04-sensitive-privilege-audit-policy.png
    ├── 05-event-4673-privileged-service.png
    ├── 06-event-4674-privileged-object.png
    ├── 07-privileged-service-detection.png
    ├── 08-privileged-object-detection.png
    └── 09-privileged-account-investigation.png
```

## 18. Conclusion

This project demonstrates a practical workflow for reviewing privileged identities, auditing sensitive Windows operations, collecting endpoint security telemetry, and investigating privileged-account activity through a SIEM.

The IAM exercises provided visibility into administrative identities and group memberships, while Windows Advanced Audit Policy supplied the security events needed for monitoring.

Wazuh successfully collected and classified the investigated privileged-operation events, providing an additional layer of visibility into administrative activity.

An important outcome of this exercise was learning to distinguish an audit failure from a confirmed security incident. Effective SOC analysis requires understanding the underlying event, validating its context, and correlating evidence before reaching conclusions.

The project demonstrates practical IAM administration, Windows security auditing, Wazuh SIEM investigation, and evidence-based security reporting.
