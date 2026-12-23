# SOC Incident Register

This register summarizes the four investigations conducted for the SOC Alert Triage, Incident Investigation & Case Management project.

| Case ID | Investigation | Source / Endpoint | Detection | Severity | Classification | Disposition |
|---|---|---|---|---|---|---|
| SOC-CASE-001 | SSH Authentication Investigation | Ubuntu / agent 000 | Rules 5715, 5760 | Levels 3, 5 | Successful and failed SSH authentication | Lab activity; no confirmed compromise |
| SOC-CASE-002 | Windows PowerShell Execution Investigation | Windows-SOC-Endpoint / agent 003 | Rule 92021 | Level 3 | PowerShell process execution and temporary-file cleanup | Consistent with Wazuh agent activity; no confirmed incident |
| SOC-CASE-003 | Active Directory Access Investigation | IAM-DC01 / agent 004 | Rules 60141, 60142, 60111 | Levels 5, 8 | Group membership changes and account disablement | Authorized identity lifecycle operations |
| SOC-CASE-004 | MFA Authentication Failure Investigation | PH03N1X-Kali / agent 001 | Rule 100703 | Level 10 | Keycloak invalid-credential authentication failure | Failed authentication detected; OTP-specific cause unconfirmed |

## Register Notes

### SOC-CASE-001 — SSH Authentication
Correlated a successful SSH login and a subsequent failed authentication event involving the same account, endpoint, and source IP. The source was the Kali lab host. The events do not establish external attack activity or account compromise.

### SOC-CASE-002 — Windows PowerShell
Reviewed a Sysmon process-creation event involving PowerShell and a temporary security-policy export file. The Wazuh agent was the parent process and the execution context was NT AUTHORITY\SYSTEM. The observed activity was consistent with agent-related inspection and cleanup.

### SOC-CASE-003 — Active Directory
Correlated the department transfer and offboarding of David Wilson:
- Removed from GG_Finance.
- Added to GG_HR.
- Account disabled.
- Removed from GG_HR.

The events were generated on IAM-DC01 and recorded successful directory operations. The investigation treated these as identity lifecycle activity, not unauthorized access.

### SOC-CASE-004 — MFA Authentication
Reviewed a Keycloak LOGIN_ERROR event in the soc-lab realm. The underlying error was `invalid_user_credentials`, and custom Wazuh rule 100703 generated a level 10 alert. The event confirms failed authentication but does not independently prove an OTP-specific failure or malicious activity.

## Classification Guidance

Severity reflects the Wazuh detection rule level, not a confirmed business impact assessment. Each case disposition is based on the available telemetry. No case is classified as a confirmed compromise without supporting evidence.
