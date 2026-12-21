# Project 11 — Active Directory Security Monitoring and IAM Administration

## Overview

This project combines practical Identity and Access Management (IAM) administration with Security Operations Center (SOC) monitoring. A Windows Server 2025 domain controller was deployed, Active Directory identities and security groups were configured, NTFS permissions were assigned to a departmental folder, and Windows account/group-management auditing was enabled. The domain controller was then integrated with Wazuh for centralized event collection and investigation.

A custom Wazuh rule was used to raise a critical alert when membership of the **Domain Admins** group changed. Both the addition and subsequent removal of a test user were detected.

## Lab environment

| Component | Value |
|---|---|
| Windows server | Windows Server 2025 |
| Wazuh agent name | `IAM-DC01` |
| Windows computer name | `WIN-U9FFT9296MF` |
| Active Directory DNS domain | `phoenixlab.local` |
| NetBIOS domain | `PHOENIXLAB` |
| Domain controller host-only IP | `192.168.56.20` |
| Wazuh agent ID | `004` |
| Wazuh version | `4.14.11` |
| Wazuh manager | Ubuntu 24.04 |
| Virtualization | Oracle VirtualBox |

## IAM administration performed

### 1. Active Directory structure and identities

Active Directory Domain Services was installed and the server was promoted to a domain controller for `phoenixlab.local`. Organizational units were created to separate lab identities and groups, including `LabUsers`, `LabGroups`, `ServiceAccounts`, and `LabWorkstations`.

Test user accounts were provisioned and managed in Active Directory. The lab included account creation, account enablement, account modification, and deletion of a temporary test account. The screenshots below show the user container and account-management events.

![Active Directory LabUsers container](evidence/LabUsers.png)

### 2. Security groups and group membership

The following security groups were created under `LabGroups`:

- `GG_Finance`
- `GG_HR`
- `GG_IT`
- `GG_Backup_Operators`

Users were assigned to groups according to their lab roles. The supplied membership screenshot shows David Miller as a member of `GG_IT`.

![Active Directory security groups](evidence/LabGroups.png)

![GG_IT membership showing David Miller](evidence/membership_IT_group.png)

### 3. NTFS resource permissions

A Finance folder was created at `C:\CompanyData\Finance`. Its Advanced Security Settings show explicit permissions for:

- `GG_Finance` — Modify
- `Domain Admins` — Full control

The screenshot demonstrates the configured ACL entries. It documents the permission configuration; it does not, by itself, prove a successful end-user access test.

![Finance folder Advanced Security Settings](evidence/finance_folder_permission_settings.png)

### 4. Windows security auditing

Advanced Audit Policy was configured in the Default Domain Controllers Policy. Both **Audit User Account Management** and **Audit Security Group Management** were set to **Success and Failure**.

![Account Management audit policy configuration](evidence/acct_mgmt_config.png)

## Wazuh integration and detection

The Wazuh agent was installed on the Windows Server domain controller and registered as agent `004` (`IAM-DC01`). Windows Security events were collected through the Windows EventChannel integration.

The following account and group-management event IDs were generated and investigated:

| Windows Event ID | Meaning | Evidence |
|---|---|---|
| `4720` | A user account was created | `4720-user-created.png` |
| `4722` | A user account was enabled | `4722-user-enabled.png` |
| `4726` | A user account was deleted | `4726-user-deleted.png` |
| `4728` | A member was added to a security-enabled global group | `4728-1.png`, `4728-2.png` |
| `4729` | A member was removed from a security-enabled global group | `4729-1.png`, `4729-2.png` |

### Custom privileged-group detection

A custom rule was created in `/var/ossec/etc/rules/project11_privileged_group.xml`:

- **Rule ID:** `100501`
- **Severity:** Level `14`
- **Description:** `Critical Domain Admins membership change detected`
- **MITRE ATT&CK:** `T1098` — Account Manipulation
- **Parent detection:** Wazuh built-in rule `60159` for Domain Admins group changes

The rule file is included in this project directory as `project11_privileged_group.xml`.

### Test 1 — adding a member to Domain Admins

David Miller was temporarily added to the `Domain Admins` group for a controlled test. Windows generated Security Event ID `4728`. Wazuh received the event from agent `004` and generated custom rule `100501` at Level 14.

The event identified `Administrator` as the account performing the change, `David Miller` as the added member, and `Domain Admins` as the target group.

![Event 4728 details](evidence/4728-1.png)

![Event 4728 Wazuh alert](evidence/4728-2.png)

### Test 2 — removing the member from Domain Admins

David Miller was removed from `Domain Admins` immediately after the addition test. Windows generated Security Event ID `4729`. Wazuh again generated custom rule `100501` at Level 14.

This confirmed that the custom detection also identified the removal operation. The temporary privileged membership was removed after testing.

![Event 4729 details](evidence/4729-1.png)

![Event 4729 Wazuh alert](evidence/4729-2.png)

## Results

The lab demonstrated the complete monitoring path:

1. An administrator performs an identity or group-management operation in Active Directory.
2. Windows records the operation in the Security event log.
3. The Wazuh agent forwards the event to the Wazuh manager.
4. Wazuh decodes and evaluates the event against its rules.
5. The custom privileged-group rule generates a Level 14 alert for Domain Admins membership changes.

Both the addition (Event ID `4728`) and removal (Event ID `4729`) tests triggered rule `100501`.

## Skills demonstrated

**IAM and Windows administration**
- Active Directory Domain Services deployment
- Domain and Organizational Unit administration
- User account provisioning, enablement, modification, and deletion
- Security group creation and membership management
- Group-based access control
- NTFS permission configuration
- Group Policy and Advanced Audit Policy configuration

**SOC and detection engineering**
- Windows Security event analysis
- Wazuh agent deployment and event collection
- SIEM alert investigation
- Custom Wazuh rule development and validation
- Privileged group change monitoring
- MITRE ATT&CK mapping
- Evidence capture and technical documentation

## Limitations and scope

This was a controlled, single-domain lab environment. The Finance folder screenshot verifies the configured permission entries, not effective access for a logged-in Finance user. The project demonstrates monitoring of selected account and group-management events; it is not a complete production IAM governance or access-certification implementation.

## Conclusion

This project provided hands-on experience across both IAM administration and SOC monitoring. It demonstrated how Active Directory can manage identities and access while Wazuh provides centralized visibility into identity-related security events. The successful detection of both privileged group addition and removal validates the custom Domain Admins membership alert in this lab.
