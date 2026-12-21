# Project 11 — Investigation Report
## Active Directory Account Management and Privileged Group Change Monitoring

## 1. Executive summary

This investigation evaluated identity-management activity in the `phoenixlab.local` Active Directory lab and validated Wazuh monitoring of privileged group membership changes.

The Windows Server 2025 domain controller was monitored by Wazuh agent `004` (`IAM-DC01`). Account-management and security-group-management auditing were enabled for both successful and failed operations. During validation, a test user was added to the highly privileged `Domain Admins` group and then removed. Wazuh generated custom rule `100501` at Level 14 for both operations.

**Outcome:** Both privileged membership change operations were detected and the temporary group membership was removed after the test.

## 2. Environment and scope

| Field | Value |
|---|---|
| Domain | `phoenixlab.local` |
| NetBIOS domain | `PHOENIXLAB` |
| Domain controller computer name | `WIN-U9FFT9296MF.phoenixlab.local` |
| Domain controller IP | `192.168.56.20` |
| Wazuh agent | `IAM-DC01` |
| Agent ID | `004` |
| Wazuh version | `4.14.11` |
| Relevant Windows log | Security |
| Collection mechanism | Windows EventChannel |

The scope covered Active Directory user and group administration, selected NTFS permissions, Advanced Audit Policy configuration, Wazuh event collection, and privileged group membership detection.

## 3. IAM configuration reviewed

### 3.1 Directory objects

The lab included organizational units for users, groups, service accounts, and workstations. The `LabUsers` container screenshot shows the test user objects present at the time of capture.

![LabUsers container](evidence/LabUsers.png)

### 3.2 Security groups and membership

The `LabGroups` container shows the four configured security groups: `GG_Finance`, `GG_HR`, `GG_IT`, and `GG_Backup_Operators`.

![LabGroups security groups](evidence/LabGroups.png)

The supplied `GG_IT` properties screenshot shows David Miller listed as a member.

![GG_IT membership](evidence/membership_IT_group.png)

### 3.3 Finance resource permissions

The Finance folder ACL screenshot shows explicit Allow entries for `GG_Finance` with Modify and `Domain Admins` with Full control. Both entries show no inherited source and apply to the folder, subfolders, and files.

![Finance folder ACL](evidence/finance_folder_permission_settings.png)

This is evidence of the configured ACL. No claim is made here that a non-administrator user's effective access was successfully validated.

## 4. Audit policy configuration

The Account Management audit policy screenshot shows:

- Audit Security Group Management — Success and Failure
- Audit User Account Management — Success and Failure

These settings provide Windows Security auditing for relevant identity and security-group operations.

![Account Management audit policy](evidence/acct_mgmt_config.png)

## 5. Account lifecycle event review

The following event screenshots were collected from Wazuh:

### Event ID 4720 — user account created

Windows Security Event ID `4720` records a user account creation. The screenshot is included as evidence of account provisioning activity.

![Event 4720 user created](evidence/4720-user-created.png)

### Event ID 4722 — user account enabled

Windows Security Event ID `4722` records an account being enabled.

![Event 4722 user enabled](evidence/4722-user-enabled.png)

### Event ID 4726 — user account deleted

Windows Security Event ID `4726` records a user account deletion.

![Event 4726 user deleted](evidence/4726-user-deleted.png)

These events demonstrate that the domain controller's identity lifecycle operations were visible to the monitoring platform.

## 6. Privileged group membership investigation

### 6.1 Detection logic

The custom Wazuh rule is:

| Attribute | Value |
|---|---|
| Rule ID | `100501` |
| Level | `14` |
| Description | Critical Domain Admins membership change detected |
| MITRE technique | `T1098` — Account Manipulation |
| Parent rule | `60159` |

The custom rule is included in `project11_privileged_group.xml`.

### 6.2 Test 1 — member added (Event ID 4728)

**Observed event:** Windows Security Event ID `4728`.

**Activity:** David Miller was added to the `Domain Admins` security-enabled global group.

**Event fields observed:**
- `agent.name`: `IAM-DC01`
- `agent.id`: `004`
- `agent.ip`: `192.168.56.20`
- `data.win.system.eventID`: `4728`
- `data.win.eventdata.subjectUserName`: `Administrator`
- `data.win.eventdata.targetUserName`: `Domain Admins`
- `data.win.eventdata.memberName`: `CN=David Miller,OU=LabUsers,DC=phoenixlab,DC=local`
- `rule.id`: `100501`
- `rule.level`: `14`
- `rule.description`: `Critical Domain Admins membership change detected`
- `rule.mitre.id`: `T1098`

**Interpretation:** The event records a successful addition to a highly privileged group. Wazuh correlated the event with the custom rule and generated a Level 14 alert. The alert provides the initiating account, affected group, and added member for investigation.

**Evidence:**

![Event 4728 Windows event fields](evidence/4728-1.png)

![Event 4728 custom Wazuh alert](evidence/4728-2.png)

### 6.3 Test 2 — member removed (Event ID 4729)

**Observed event:** Windows Security Event ID `4729`.

**Activity:** David Miller was removed from the `Domain Admins` security-enabled global group.

**Event fields observed:**
- `agent.name`: `IAM-DC01`
- `agent.id`: `004`
- `agent.ip`: `192.168.56.20`
- `data.win.system.eventID`: `4729`
- `data.win.eventdata.subjectUserName`: `Administrator`
- `data.win.eventdata.targetUserName`: `Domain Admins`
- `data.win.eventdata.memberName`: `CN=David Miller,OU=LabUsers,DC=phoenixlab,DC=local`
- `rule.id`: `100501`
- `rule.level`: `14`
- `rule.description`: `Critical Domain Admins membership change detected`
- `rule.mitre.id`: `T1098`

**Interpretation:** The event records the successful removal of the member from Domain Admins. The same custom Level 14 rule fired, demonstrating that the detection covered both membership additions and removals. The temporary privileged membership was removed immediately after the test.

**Evidence:**

![Event 4729 Windows event fields](evidence/4729-1.png)

![Event 4729 custom Wazuh alert](evidence/4729-2.png)

## 7. Findings

| Finding | Evidence | Result |
|---|---|---|
| Account creation was logged | Event ID `4720` | Observed in Wazuh |
| Account enablement was logged | Event ID `4722` | Observed in Wazuh |
| Account deletion was logged | Event ID `4726` | Observed in Wazuh |
| Domain Admins addition was detected | Event ID `4728`, rule `100501` | Level 14 alert |
| Domain Admins removal was detected | Event ID `4729`, rule `100501` | Level 14 alert |
| Custom detection matched both test operations | Rule `100501` | Both tests passed |

## 8. Security assessment

Membership changes to `Domain Admins` can materially affect the security of an Active Directory domain. Unexpected additions may grant broad administrative privileges, while removals can also be important evidence of administrative activity or incident containment.

The lab demonstrates a monitoring control that makes these changes visible in the SIEM and raises a high-severity alert for review. In a production environment, an analyst would correlate the alert with an approved change request, verify the identity and authorization of the initiator, establish whether the membership change was expected, and document any remediation.

The test itself was authorized and performed in a controlled lab. The temporary membership was removed after validation.

## 9. Conclusion

The investigation validated Windows Security event collection from the domain controller and confirmed that custom Wazuh rule `100501` detected both Event ID `4728` and Event ID `4729` at Level 14.

The project also provided practical experience with Active Directory user administration, security groups, group membership, NTFS permissions, and audit policy configuration. It therefore demonstrates both IAM administration fundamentals and SOC monitoring/detection engineering in one integrated lab.

## 10. Included evidence

All screenshots referenced in this report are stored in the `evidence/` directory:

- `LabUsers.png`
- `LabGroups.png`
- `membership_IT_group.png`
- `finance_folder_permission_settings.png`
- `acct_mgmt_config.png`
- `4720-user-created.png`
- `4722-user-enabled.png`
- `4726-user-deleted.png`
- `4728-1.png`
- `4728-2.png`
- `4729-1.png`
- `4729-2.png`
