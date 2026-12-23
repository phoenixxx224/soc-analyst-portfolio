# Investigation Report — SOC Alert Triage, Incident Investigation & Case Management

## 1. Executive Summary

This project demonstrates a Tier 1 Security Operations Center (SOC) investigation workflow using real security telemetry collected from a multi-endpoint lab monitored by Wazuh.

Four investigations were conducted across Linux, Windows, Active Directory, and Keycloak authentication environments. Each case involved reviewing alert metadata, examining underlying event evidence, correlating related activity, assessing potential security implications, and documenting an analyst disposition.

The investigations demonstrate how an alert should be evaluated in context rather than automatically treated as a confirmed security incident.

## 2. Investigation Objectives

- Review and interpret security alerts from multiple monitored endpoints.
- Identify relevant event fields, timestamps, source addresses, users, and processes.
- Correlate related events to reconstruct activity timelines.
- Distinguish authorized administrative activity from potentially suspicious behavior.
- Apply MITRE ATT&CK context where supported by evidence.
- Document findings, limitations, classifications, and recommended actions.
- Maintain a structured incident register and individual case reports.

## 3. Monitoring Environment

| Component | Role |
|---|---|
| Wazuh 4.14.11 | Centralized security monitoring and alert management |
| Ubuntu 24.04 | Wazuh manager, indexer, and dashboard |
| Kali Linux — PH03N1X | Security testing endpoint and Keycloak log collection |
| Windows-SOC-Endpoint | Windows endpoint telemetry and Sysmon events |
| IAM-DC01 | Windows Server 2025 Active Directory domain controller |
| Keycloak 26.8.3 | Identity and authentication event source |

## 4. Investigation Methodology

Each case followed a consistent investigation process:

1. **Alert identification:** Locate the relevant Wazuh alert and record its rule ID, severity, endpoint, and timestamp.
2. **Event inspection:** Review the underlying event fields and full log to understand what happened.
3. **Context gathering:** Identify the affected account, process, source address, application, or directory object.
4. **Correlation:** Compare related events to establish sequence and determine whether activity is isolated or part of a broader operation.
5. **Classification:** Assess whether the evidence supports authorized activity, suspicious activity, or a confirmed security incident.
6. **Documentation:** Record evidence, analysis, MITRE context, limitations, and recommended follow-up actions.
7. **Disposition:** Assign an evidence-based outcome and preserve the investigation in the incident register.

## 5. Case Summaries

### Case 01 — SSH Authentication Investigation

**Endpoint:** Ubuntu-24-04-5-LTS  
**Agent:** 000  
**Detection rules:** 5715 and 5760

A successful SSH authentication event and a subsequent failed authentication event were correlated. Both involved the same account, endpoint, and source IP address (`192.168.56.1`), with different source ports.

The source was identified as the Kali lab host. The available evidence was consistent with lab activity and did not establish an external attack or account compromise.

**Disposition:** Lab activity; no confirmed compromise.

Detailed report: `cases/case-01-ssh-authentication-investigation.md`

### Case 02 — Windows PowerShell Execution Investigation

**Endpoint:** Windows-SOC-Endpoint  
**Agent:** 003  
**Detection rule:** 92021  
**Event source:** Sysmon Process Creation, Event ID 1

The investigation examined a PowerShell command that exported local security policy to a temporary file, searched for a lockout-policy setting, and removed the temporary file.

The process ran as `NT AUTHORITY\SYSTEM`, with the Wazuh agent executable recorded as its parent process. This context was consistent with agent-related inspection and cleanup.

The event did not establish malicious execution or confirmed defense evasion.

**Disposition:** Consistent with Wazuh agent activity; no confirmed incident.

Detailed report: `cases/case-02-powershell-execution-investigation.md`

### Case 03 — Active Directory Access Investigation

**Endpoint:** IAM-DC01  
**Agent:** 004  
**Detection rules:** 60141, 60142, and 60111

The investigation correlated four successful directory operations involving a department transfer and subsequent offboarding:

- David Wilson was removed from `GG_Finance`.
- David Wilson was added to `GG_HR`.
- The account was disabled.
- David Wilson was removed from `GG_HR`.

The event sequence demonstrated how Windows Security events can provide visibility into identity changes and access revocation.

**Disposition:** Authorized identity lifecycle operations.

Detailed report: `cases/case-03-active-directory-access-investigation.md`

### Case 04 — MFA Authentication Failure Investigation

**Endpoint:** PH03N1X-Kali  
**Agent:** 001  
**Detection rule:** 100703  
**Event source:** Keycloak authentication logs

A Keycloak `LOGIN_ERROR` event was collected and decoded by the custom `keycloak-auth` decoder. Wazuh generated a level 10 alert with the description `Possible failed OTP authentication detected`.

The underlying event contained `invalid_user_credentials`. This confirms an unsuccessful authentication attempt, but does not independently establish that an incorrect OTP caused the failure.

The investigation identified a detection-specificity limitation: the alert description was more specific than the underlying event evidence.

**Disposition:** Failed authentication detected; OTP-specific cause unconfirmed.

Detailed report: `cases/case-04-mfa-authentication-investigation.md`

## 6. Cross-Case Analysis

The four investigations demonstrate different forms of security monitoring:

| Investigation area | Evidence source | Analyst capability demonstrated |
|---|---|---|
| SSH authentication | Linux authentication logs | Login correlation and authentication triage |
| Windows process execution | Sysmon and Wazuh | Process investigation and parent-child context |
| Active Directory | Windows Security events | Identity change monitoring and access governance |
| MFA authentication | Keycloak application logs | Authentication monitoring and custom detection review |

A recurring lesson across the cases is that alert severity and rule descriptions must be evaluated alongside the underlying telemetry. An alert is an investigative starting point, not proof of malicious activity.

## 7. MITRE ATT&CK Considerations

MITRE ATT&CK techniques were considered where relevant to the observed activity.

- **T1110.001 — Password Guessing:** Relevant context for failed SSH authentication, but the observed event sequence does not prove a brute-force attack.
- **T1021.004 — SSH:** Relevant to the SSH authentication investigation.
- **T1070.004 — File Deletion:** Associated with the Windows PowerShell detection metadata; the observed cleanup was not confirmed as malicious.
- **T1078 — Valid Accounts:** Considered in authentication investigations, without asserting unauthorized account use.
- **T1110 — Brute Force:** Considered as a possible investigative direction for repeated authentication failures, not a confirmed finding.

No ATT&CK technique is asserted as confirmed solely because it appears in detection metadata.

## 8. Investigation Outcomes

- Four investigation cases documented.
- Linux, Windows, Active Directory, and Keycloak telemetry examined.
- Successful and failed authentication events correlated.
- Windows process execution investigated using Sysmon evidence.
- Active Directory membership changes and account disablement reconstructed.
- Keycloak authentication failure detected through a custom Wazuh rule.
- Evidence screenshots preserved and referenced in individual reports.
- An incident register established to track case classifications and dispositions.

## 9. Limitations and Improvement Opportunities

- The investigations use controlled lab telemetry and do not represent production incident response.
- The available SSH events do not establish external malicious activity.
- The PowerShell event's parent process supports an agent-related explanation, but does not independently prove the full purpose of the operation.
- The Keycloak event does not explicitly identify an OTP-specific failure.
- Future detection tuning should distinguish general invalid credentials from explicit OTP validation failures.
- Additional event correlation and account-context enrichment would improve confidence in future investigations.

## 10. Conclusion

This project demonstrates an evidence-driven SOC alert triage and investigation workflow. It shows the importance of reviewing event details, reconstructing timelines, correlating activity across security sources, identifying detection limitations, and documenting defensible conclusions.

The investigations emphasize accurate classification over assumptions: suspicious-looking activity is not automatically malicious, and a high-severity alert is not automatically a confirmed compromise.
