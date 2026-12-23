# Project 14: Identity Lifecycle Management and Access Governance

## 1. Project Overview

This project demonstrates identity lifecycle management and access governance in a Windows Active Directory environment monitored by Wazuh.

The objective was to simulate employee movement between departments and subsequent employee offboarding, while monitoring the resulting identity and group membership changes through Windows Security event logs.

The exercise demonstrates how security teams can maintain accountability over identity changes, enforce appropriate access removal, and preserve an audit trail when an employee leaves an organization.

The project uses real Active Directory operations and actual Windows Security events collected and analyzed by Wazuh.

## 2. Objectives

- Demonstrate an employee department transfer through Active Directory group membership changes.
- Verify that outdated department access is removed during a transfer.
- Demonstrate account disablement as part of employee offboarding.
- Revoke the departing employee's remaining department group membership.
- Monitor identity lifecycle events using Wazuh.
- Investigate the account and group changes using Windows Security telemetry.
- Preserve evidence of administrative actions and their outcomes.
- Demonstrate least-privilege and access governance principles.

## 3. Lab Architecture

| Component | Configuration |
|---|---|
| Identity platform | Microsoft Active Directory |
| Domain controller | IAM-DC01 |
| Operating system | Windows Server 2025 Standard Evaluation |
| Active Directory domain | phoenixlab.local |
| Domain NetBIOS name | PHOENIXLAB |
| Domain controller IP | 192.168.56.20 |
| Security monitoring | Wazuh 4.14.11 |
| Wazuh manager | Ubuntu 24.04 |
| Wazuh manager IP | 192.168.56.10 |
| Monitored agent | IAM-DC01 |
| Wazuh agent ID | 004 |
| Log source | Windows Security Event Channel |

### Environment architecture

The Windows Server 2025 domain controller hosts the Active Directory environment. Administrative identity operations generate Windows Security events, which are collected by the Wazuh agent installed on the domain controller.

The events are forwarded to the Wazuh manager for analysis and alert generation. The resulting alerts are reviewed through the Wazuh dashboard.

## 4. Identity Lifecycle Scenario

The exercise followed a simulated employee lifecycle involving David Wilson.

The employee initially belonged to the Finance department security group. A department transfer was then performed, followed by a simulated departure from the organization.

### Stage 1: Department transfer

**Initial state**

- Employee: David Wilson
- Active Directory account: `david.wilson`
- Initial department group: `GG_Finance`

The employee was transferred from Finance to HR.

The following operations were performed through Active Directory Users and Computers:

1. Removed David Wilson from `GG_Finance`.
2. Added David Wilson to `GG_HR`.
3. Verified the resulting group membership.

**Expected security events**

| Event ID | Description | Observed result |
|---|---|---|
| 4729 | Member removed from a security-enabled global group | Confirmed |
| 4728 | Member added to a security-enabled global group | Confirmed |

Wazuh generated the following alerts:

| Event ID | Wazuh rule | Alert level | Description |
|---|---|---:|---|
| 4729 | 60142 | 5 | Security-enabled global group member removed |
| 4728 | 60141 | 5 | Security-enabled global group member added |

Both events originated from `IAM-DC01`, agent `004`.

The events confirmed that the old department membership was removed and the new department membership was established.

### Stage 2: Employee offboarding

The same employee was subsequently used to simulate an organizational departure.

The account was disabled rather than deleted.

This approach preserves the account object and its associated identity information for investigation and audit purposes.

The operation generated:

| Event ID | Description | Observed result |
|---|---|---|
| 4725 | A user account was disabled | Confirmed |

**Wazuh detection**

| Field | Observed value |
|---|---|
| Agent | IAM-DC01 |
| Agent ID | 004 |
| Account | david.wilson |
| Administrative actor | Administrator |
| Event ID | 4725 |
| Wazuh rule ID | 60111 |
| Alert level | 8 |
| Audit result | AUDIT_SUCCESS |

Wazuh identified the account disablement through its existing Windows security detection rule.

### Stage 3: Department group access revocation

After disabling the account, the employee was removed from the HR security group.

This demonstrated the additional access-revocation step in the offboarding process.

The operation generated:

| Event ID | Description | Observed result |
|---|---|---|
| 4729 | Member removed from a security-enabled global group | Confirmed |

**Wazuh detection**

| Field | Observed value |
|---|---|
| Agent | IAM-DC01 |
| Agent ID | 004 |
| Account removed | David Wilson |
| Target group | GG_HR |
| Event ID | 4729 |
| Wazuh rule ID | 60142 |
| Alert level | 5 |
| Audit result | AUDIT_SUCCESS |

The alert confirmed that David Wilson's membership in `GG_HR` was removed successfully.

The account remained disabled. It was not deleted.

## 5. Windows Security Event Monitoring

The project relied on Windows Security auditing and Wazuh's Windows Event Channel collection.

The principal events investigated were:

| Event ID | Security activity | Relevance |
|---|---|---|
| 4728 | Member added to a security-enabled global group | Department access assignment |
| 4729 | Member removed from a security-enabled global group | Department access revocation |
| 4725 | User account disabled | Employee offboarding |

The collected event data provided useful investigation fields, including:

- Subject username and SID.
- Target username and SID.
- Target group name and SID.
- Domain information.
- Event record ID.
- Event timestamp.
- Audit result.
- Source computer.

These fields allow analysts to establish who performed an identity operation, which account or group was affected, and whether the operation succeeded.

## 6. Wazuh Detection Results

The project used existing Wazuh Windows security rules rather than introducing unnecessary duplicate rules.

| Wazuh rule | Event ID | Alert level | Detection |
|---|---|---:|---|
| 60141 | 4728 | 5 | Global group member added |
| 60142 | 4729 | 5 | Global group member removed |
| 60111 | 4725 | 8 | User account disabled or deleted |

All three detection scenarios were validated using real administrative operations in Active Directory and corresponding alerts in the Wazuh dashboard.

No simulated log injection or `wazuh-logtest` validation was used for these results.

### Detection interpretation

The alerts demonstrate that identity changes can be monitored centrally, including:

- Changes to employee department memberships.
- Removal of access from existing security groups.
- Account disablement during offboarding.

The alert levels reflect the existing Wazuh rule configuration. They should not be interpreted as a universal risk rating for every organization.

## 7. Investigation Timeline

The following timeline summarizes the observed operations on December 23, 2026.

| Time (UTC) | Activity | Event ID |
|---|---|---|
| 17:43:18 | David Wilson removed from GG_Finance | 4729 |
| 17:43:29 | David Wilson added to GG_HR | 4728 |
| 18:01:59 | David Wilson's account disabled | 4725 |
| 18:06:09 | David Wilson removed from GG_HR | 4729 |

The sequence demonstrates a department transfer followed by account disablement and group access revocation.

## 8. Identity Governance and Security Considerations

### Least privilege

Department group memberships should reflect an employee's current responsibilities. When an employee changes departments, outdated access should be reviewed and removed.

### Privilege creep

Privilege creep occurs when users accumulate access rights over time that are no longer required for their roles.

Periodic access reviews help identify unnecessary group memberships and excessive permissions.

This lab demonstrated department membership review and removal. It did not constitute a comprehensive audit of every effective permission or privileged entitlement in the domain.

### Offboarding controls

A reliable offboarding process should include:

1. Disable the departing employee's account.
2. Revoke department and application group memberships.
3. Review privileged access and delegated permissions.
4. Revoke active sessions, tokens, credentials, and remote access where applicable.
5. Recover organizational assets.
6. Preserve audit records and relevant investigation evidence.
7. Delete or archive the account only in accordance with the organization's retention policy.

This project demonstrated account disablement and department group membership removal. It did not implement every control in the full offboarding checklist.

### Audit accountability

Windows Security event records provide evidence of administrative identity operations. Wazuh centralizes these records and makes the resulting alerts available for security investigation.

## 9. MITRE ATT&CK Considerations

The observed activity should be mapped carefully rather than relying exclusively on the metadata attached to a built-in Wazuh rule.

| Technique | Name | Relevance |
|---|---|---|
| T1098 | Account Manipulation | Broadly relevant to changes in account and access configuration |
| T1531 | Account Access Removal | Relevant to actions that remove an account's access |

The built-in Wazuh rule 60142 includes T1484 (Domain Policy Modification) in its metadata. However, the observed removal of a member from a global security group does not, by itself, demonstrate domain policy modification. This project therefore does not claim T1484 as a confirmed technique.

MITRE mappings are investigative context, not proof of malicious activity. The operations in this lab were authorized administrative actions.

## 10. Evidence Collected

The following screenshots provide visual evidence of the identity lifecycle activities performed and the corresponding Wazuh detections.

### 10.1 Department Transfer — Finance to HR

**Before transfer: David Wilson was a member of GG_Finance.**

![Finance group membership before transfer](screenshots/01-finance-membership-before-transfer.png)

**After transfer: David Wilson was added to GG_HR.**

![HR group membership after transfer](screenshots/02-hr-membership-after-transfer.png)

### 10.2 Offboarding — Account Disablement

**Wazuh detection: User account disabled (Event ID 4725).**

![Account disablement alert - Part 1](screenshots/03-offboarding-account-disabled.png)

![Account disablement alert - Part 2](screenshots/03-offboarding-account-disabled-2.png)

### 10.3 Offboarding — Group Access Revocation

**Wazuh detection: David Wilson removed from GG_HR (Event ID 4729).**

![HR group access revocation - Part 1](screenshots/04-offboarding-group-access-revoked.png)

![HR group access revocation - Part 2](screenshots/04-offboarding-group-access-revoked-2.png)

## 11. Skills Demonstrated

- Active Directory user and group administration.
- Identity lifecycle management.
- Employee department transfer procedures.
- Access governance and group membership review.
- Least-privilege principles.
- Account disablement and offboarding.
- Windows Security event investigation.
- Wazuh SIEM monitoring and alert analysis.
- Event correlation through timestamps and identity fields.
- Security evidence collection and documentation.
- MITRE ATT&CK interpretation.
- Identity audit and accountability.

## 12. Project Outcome

This project successfully demonstrated how employee identity lifecycle operations can be monitored through a centralized security monitoring platform.

Real Active Directory operations generated Windows Security events that were collected by Wazuh agent 004 and detected through existing Wazuh rules.

The exercise validated three important identity governance activities:

1. Department access reassignment.
2. Account disablement during offboarding.
3. Removal of remaining department group membership.

The results demonstrate the importance of monitoring identity changes, maintaining least-privilege access, and preserving an auditable record of administrative actions.

**Environment:** Windows Server 2025, Active Directory, Ubuntu 24.04, Wazuh 4.14.11.

**Project type:** Hands-on SOC, Identity and Access Management (IAM), and security monitoring lab.

---

*All activities were conducted in an isolated, authorized lab environment. The administrative changes were intentional simulations, not evidence of an actual security incident.*
