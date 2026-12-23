# Case 03: Active Directory Access and Group Membership Investigation

## 1. Case Overview

| Field | Value |
|---|---|
| Case ID | SOC-2026-003 |
| Category | Identity and Access Management |
| Domain | phoenixlab.local |
| Domain controller | IAM-DC01 |
| Wazuh agent | 004 |
| Agent IP | 192.168.56.20 |
| Affected account | David Wilson |
| Administrative actor | PHOENIXLAB\Administrator |
| Status | Investigated — authorized administrative activity |

## 2. Investigation Objective

Review Active Directory account and group membership changes associated with a department transfer and subsequent employee offboarding.

The investigation correlates Windows Security events collected by Wazuh from the domain controller.

## 3. Correlated Event Timeline

| Timestamp (UTC) | Event ID | Activity | Wazuh Rule |
|---|---:|---|---:|
| 17:43:18 | 4729 | David Wilson removed from GG_Finance | 60142 |
| 17:43:29 | 4728 | David Wilson added to GG_HR | 60141 |
| 18:01:59 | 4725 | David Wilson account disabled | 60111 |
| 18:06:09 | 4729 | David Wilson removed from GG_HR | 60142 |

## 4. Event Analysis

### 4.1 Department Transfer — Finance to HR

The first two events recorded the removal of David Wilson from GG_Finance and addition to GG_HR.

This demonstrates a change in department-based access through Active Directory security group membership.

### 4.2 Account Disablement

Event ID 4725 recorded the successful disablement of the David Wilson account.

- Timestamp: 2026-12-23 18:01:59 UTC
- Wazuh rule: 60111
- Rule level: 8
- Actor: Administrator
- Target account: david.wilson

The account was disabled rather than deleted.

### 4.3 Remaining Group Access Revocation

Event ID 4729 recorded the removal of David Wilson from GG_HR.

- Timestamp: 2026-12-23 18:06:09 UTC
- Event record ID: 4468
- Wazuh rule: 60142
- Rule level: 5
- Group: GG_HR
- Member: CN=David Wilson,OU=LabUsers,DC=phoenixlab,DC=local
- Actor: PHOENIXLAB\Administrator
- Audit result: AUDIT_SUCCESS

This confirms that the remaining department group membership was removed after account disablement.

## 5. Detection and MITRE ATT&CK Context

Relevant Windows Security events:

- 4728 — Member added to a security-enabled global group.
- 4729 — Member removed from a security-enabled global group.
- 4725 — User account disabled.

Relevant investigation context:

- T1098 — Account Manipulation.
- T1531 — Account Access Removal.

Wazuh rule 60142 includes T1484 in its metadata. However, removing a member from a global security group does not, by itself, demonstrate domain policy modification. T1484 is therefore not claimed as a confirmed technique.

## 6. Investigation Assessment

**Confirmed observations:**
- Department group membership was changed.
- The account was subsequently disabled.
- Remaining HR group membership was removed.
- The events were collected from IAM-DC01 by Wazuh agent 004.
- The recorded administrative actor was Administrator.

**Assessment:** The events demonstrate successful identity lifecycle operations and effective monitoring of Active Directory changes.

**Disposition:** Authorized lab activity. No confirmed security incident.

## 7. Visual Evidence

### Initial Finance Group Membership

![Finance membership before transfer](../screenshots/case-03-finance-before-transfer.png)

### HR Group Membership After Transfer

![HR membership after transfer](../screenshots/case-03-hr-after-transfer.png)

### Account Disablement

![David Wilson account disabled](../screenshots/case-03-account-disabled.png)

### HR Group Access Revocation

![David Wilson removed from HR group](../screenshots/case-03-hr-access-revoked.png)

## 8. Conclusion

This investigation demonstrates how a SOC analyst can correlate Active Directory account and group membership events to reconstruct an identity lifecycle.

The evidence shows the department transfer, account disablement, and removal of remaining group access. It also demonstrates the importance of reviewing event details and validating the actual administrative action rather than relying exclusively on built-in rule metadata.
