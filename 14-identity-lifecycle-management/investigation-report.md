# Identity Lifecycle Management and Access Governance — Investigation Report

## 1. Investigation Summary

**Investigation date:** December 23, 2026  
**Monitored endpoint:** IAM-DC01  
**Endpoint IP:** 192.168.56.20  
**Wazuh agent ID:** 004  
**Domain:** phoenixlab.local  
**Monitoring platform:** Wazuh 4.14.11  
**Investigation category:** Identity and Access Management (IAM)

### Executive Summary

An identity lifecycle exercise was conducted in the PhoenixLab Active Directory environment to evaluate the monitoring of employee department transfers and account offboarding.

David Wilson (`david.wilson`) was transferred from the Finance department to HR. His account was subsequently disabled, and his remaining HR group membership was revoked.

All three stages generated corresponding Windows Security events, which were successfully collected and detected by Wazuh.

The investigation confirmed that identity changes were visible through centralized security monitoring and that the relevant administrative actions could be reconstructed from the available event records.

## 2. Investigation Objectives

- Verify department group membership changes.
- Confirm removal of outdated department access.
- Monitor account disablement during offboarding.
- Verify revocation of remaining department access.
- Identify the administrative account responsible for the changes.
- Validate Windows Security event collection and Wazuh detection.

## 3. Event Timeline and Findings

### Finding 1: Finance group membership removal

**Event ID:** 4729  
**Event record ID:** 4386  
**Timestamp:** December 23, 2026, 17:43:18 UTC

David Wilson was removed from the `GG_Finance` security-enabled global group.

### Finding 2: HR group membership assignment

**Event ID:** 4728  
**Event record ID:** 4388  
**Timestamp:** December 23, 2026, 17:43:29 UTC

David Wilson was added to the `GG_HR` security-enabled global group.

The two events occurred approximately 11 seconds apart, confirming the department transfer.

**Wazuh detections:**

| Event ID | Rule ID | Level |
|---|---|---:|
| 4729 | 60142 | 5 |
| 4728 | 60141 | 5 |

Both alerts originated from `IAM-DC01`, agent 004.

### Finding 3: Employee account disabled

**Event ID:** 4725  
**Event record ID:** 4460  
**Timestamp:** December 23, 2026, 18:01:59 UTC

The `david.wilson` account was successfully disabled.

**Wazuh detection:**

| Field | Value |
|---|---|
| Rule ID | 60111 |
| Alert level | 8 |
| Account | david.wilson |
| Administrative actor | Administrator |
| Audit result | AUDIT_SUCCESS |

The event confirmed successful account disablement.

### Finding 4: HR group access revoked

**Event ID:** 4729  
**Event record ID:** 4468  
**Timestamp:** December 23, 2026, 18:06:09 UTC

David Wilson was removed from the `GG_HR` security-enabled global group after account disablement.

**Wazuh detection:**

| Field | Value |
|---|---|
| Rule ID | 60142 |
| Alert level | 5 |
| Removed member | David Wilson |
| Target group | GG_HR |
| Administrative actor | Administrator |
| Audit result | AUDIT_SUCCESS |

This confirmed that the employee's remaining department group membership was revoked.

## 4. Investigation Analysis

The observed sequence was consistent with the intended identity lifecycle workflow.

The department transfer involved removal from the previous department group and assignment to the new department group.

During the simulated offboarding process, the account was disabled before its remaining HR group membership was removed.

The Windows Security events provided the following investigation information:

- Identity of the affected account.
- Administrative account responsible for each operation.
- Target security group.
- Event timestamps and record identifiers.
- Successful audit status.
- Originating domain controller.

Wazuh successfully collected and detected the events through the Windows Event Channel integration.

The built-in rules provided sufficient visibility for the tested scenarios. No additional custom rules were necessary to validate these operations.

## 5. MITRE ATT&CK Assessment

The account and access changes are relevant to identity manipulation and access removal.

- **T1098 — Account Manipulation:** Relevant to changes in account and access configuration.
- **T1531 — Account Access Removal:** Relevant to the removal of access from an account.

Wazuh rule 60142 also includes T1484 in its built-in metadata. However, the observed group membership removal does not independently establish domain policy modification. T1484 was therefore excluded from the confirmed investigation findings.

All operations were authorized lab activities. No malicious activity was established.

## 6. Conclusion

The investigation successfully validated the monitoring of three identity lifecycle activities:

1. Employee department transfer.
2. Account disablement.
3. Department group access revocation.

Windows Security events 4728, 4729, and 4725 were collected from the domain controller and surfaced in the Wazuh dashboard.

The exercise demonstrated how centralized monitoring can support identity governance, access accountability, and security investigations.

## 7. Recommended Security Improvements

In a production environment, organizations should:

- Conduct periodic Active Directory group membership reviews.
- Enforce least-privilege access.
- Disable departing employee accounts promptly.
- Revoke access to applications, VPNs, cloud services, and other connected systems.
- Review privileged group membership separately.
- Preserve identity audit records according to retention requirements.
- Investigate unexpected or unauthorized identity changes.

**Investigation disposition:** Completed — all tested identity lifecycle operations successfully detected.

**Evidence location:** `screenshots/`

**Environment:** Isolated Windows Server 2025 Active Directory and Wazuh SIEM lab.
