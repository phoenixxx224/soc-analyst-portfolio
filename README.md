# SOC Analyst Portfolio

Hands-on cybersecurity portfolio covering Security Operations Center (SOC) investigations, SIEM monitoring, threat detection, incident response and Identity and Access Management (IAM).

This repository documents my practical transition into Security Operations Center (SOC) analysis through a home lab built with Wazuh, Ubuntu Linux and Kali Linux.

## About This Portfolio

The objective of this portfolio is to demonstrate practical SOC analyst skills through simulated security events, SIEM detections, log investigations and documented incident assessments.

Each investigation follows a structured workflow:

1. Security event simulation or observation.
2. SIEM alert generation and detection.
3. Log analysis and event correlation.
4. Investigation of affected accounts, systems and activity.
5. MITRE ATT&CK mapping.
6. Security assessment and recommended response.

## Lab Environment

| Component | Technology |
|---|---|
| SIEM | Wazuh 4.14.11 |
| Operating systems | Ubuntu 24.04.5 LTS, Windows 11 and Windows Server 2025 |
| Security testing system | Kali Linux |
| Log collection and forwarding | Wazuh Agent and Filebeat |
| Search and storage | Wazuh Indexer |
| Visualisation | Wazuh Dashboard |
| Virtualisation | Oracle VirtualBox |

### Lab Architecture

- **Ubuntu:** Hosts Wazuh Manager, Indexer and Dashboard and serves as the monitored Linux system.
- **Kali Linux:** Used as the testing workstation and monitored endpoint.
- **Windows 11:** Monitored endpoint used for Sysmon, Windows Security and PowerShell event investigations.
- **Windows Server 2025:** Active Directory Domain Services lab environment used for identity administration and security monitoring.
- **Wazuh:** Collects and analyses security events from the lab environment.
- **Filebeat:** Forwards Wazuh alerts to the Indexer for searching and investigation.

## Investigations

### 001 — SSH Brute-Force Detection

**Focus:** Linux SSH authentication monitoring and password-guessing detection.

- Simulated repeated failed SSH authentication attempts.
- Investigated Wazuh Rule 5760.
- Reviewed successful SSH authentication under Rule 5715.
- Correlated Wazuh alerts with Ubuntu authentication logs.
- Reconstructed the event timeline and assessed whether compromise was established.

**MITRE ATT&CK:** T1110.001 – Password Guessing; T1021.004 – SSH.

[View SSH Brute-Force Detection](01-ssh-bruteforce-detection/README.md)

### 002 — Privileged Activity and Failed Sudo Authentication

**Focus:** Linux privilege monitoring and failed sudo authentication.

- Investigated successful sudo execution under Rule 5402.
- Analysed PAM authentication failures under Rule 5503.
- Investigated repeated failed sudo authentication under Rule 5404.
- Correlated SIEM alerts with Ubuntu authentication logs.
- Assessed privileged activity and documented recommended SOC response.

**MITRE ATT&CK:** T1548.003 – Sudo and Sudo Caching.

[View Privileged Activity Investigation](02-privilege-escalation/README.md)

### 003 — File Integrity Monitoring (FIM)

**Focus:** Detecting unauthorised changes to monitored Linux files and directories.

- Configured Wazuh File Integrity Monitoring for a dedicated test directory.
- Simulated file creation, modification and deletion.
- Investigated Wazuh Rules 550, 554 and 553.
- Analysed file integrity alerts and documented the detection results.

[View File Integrity Monitoring Investigation](03-file-integrity-monitoring/README.md)

### 004 — Network Security Monitoring

**Focus:** Network reconnaissance detection and traffic analysis using Suricata and Wazuh.

- Generated network traffic to simulate a TCP SYN scan.
- Configured Suricata detection using a custom local signature (SID 1000001).
- Investigated Suricata alerts and corresponding Wazuh detection (Rule 86601).
- Analysed network activity and documented the findings.

[View Network Security Monitoring Investigation](04-network-security-monitoring/README.md)

### 005 — Suricata HTTP Path Traversal Detection

**Focus:** Detecting suspicious HTTP requests associated with path traversal attempts.

- Simulated an HTTP path traversal request against a controlled test server.
- Created a custom Suricata detection signature (SID 1000002).
- Analysed the generated network alert and documented the detection logic.
- Evaluated how network intrusion detection supports SOC investigations.

[View Suricata IDS Investigation](05-suricata-ids/README.md)

### 006 — Windows Sysmon Detection Engineering

**Focus:** Windows process creation monitoring and custom Wazuh detection engineering.

- Analysed Windows Sysmon Event ID 1 (Process Create).
- Developed custom Wazuh Rule 100100 to detect Notepad process creation.
- Validated the rule through Wazuh log testing.
- Replayed an archived Sysmon event to validate manager-side ingestion, alert generation and indexing.
- Documented the event attribution limitation associated with replaying archived telemetry.

[View Windows Sysmon Detection Investigation](06-windows-sysmon-detection/README.md)

### 007 — GoPhish Phishing Detection

**Focus:** Monitoring phishing simulation activity and identifying suspicious email-related events.

- Conducted a controlled phishing simulation using GoPhish.
- Monitored campaign activity and email events.
- Created custom Wazuh Rules 100201 and 100202 to identify relevant activity.
- Reviewed campaign events and documented the detection results.
- Used Mailpit for controlled email delivery and testing.

**MITRE ATT&CK:** T1566 – Phishing.

[View GoPhish Phishing Detection Investigation](07-gophish-phishing-detection/README.md)

### 008 — Threat Intelligence and IOC Hunting

**Focus:** Identifying activity associated with known indicators of compromise.

- Created and registered a custom Wazuh IP indicator list.
- Developed Wazuh Rule 100301 to detect events matching a test IOC.
- Generated controlled authentication activity using a reserved test IP address.
- Investigated the resulting alert and validated the IOC match.
- Documented the detection logic and investigation findings.

[View Threat Intelligence and IOC Hunting Investigation](08-threat-intelligence-ioc-hunting/README.md)

### 009 — Windows Security Event Monitoring

**Focus:** Monitoring Windows account activity and investigating security events through Wazuh.

- Monitored Windows Security event logs from a Windows endpoint.
- Investigated account creation, disablement and deletion events.
- Analysed Security Event IDs 4720, 4725 and 4726.
- Correlated endpoint events with telemetry received by the Wazuh manager.
- Documented the investigation and supporting evidence.

[View Windows Security Event Monitoring Investigation](09-windows-security-event-monitoring/README.md)

### 010 — Windows Incident Response and Forensic Investigation

**Focus:** Investigating Windows process execution and validating endpoint telemetry collection.

- Investigated Sysmon Event ID 1 process creation telemetry.
- Analysed Wazuh Rule 92027 and its MITRE ATT&CK mapping to T1059.001 (PowerShell).
- Investigated PowerShell Script Block Logging through Event ID 4104.
- Identified and corrected a missing PowerShell Operational event-channel collection configuration.
- Verified that controlled Event ID 4104 telemetry reached the Wazuh manager archives.
- Reconstructed an investigation timeline and documented findings, evidence and limitations.

**MITRE ATT&CK:** T1059.001 – PowerShell.

[View Windows Incident Response and Forensic Investigation](10-windows-incident-response-forensics/README.md)

### 011 — Active Directory Security Monitoring

**Focus:** Active Directory administration, identity lifecycle events and privileged group monitoring.

- Deployed and configured Active Directory Domain Services in a Windows Server 2025 lab.
- Created and organised domain users, organisational units (OUs) and security groups.
- Configured group memberships for Finance, HR, IT and backup operations.
- Configured NTFS permissions for a Finance directory and documented the access control settings.
- Enabled auditing for user account management and security group management.
- Integrated the domain controller with Wazuh Agent 4.14.11.
- Investigated account creation (4720), account enablement (4722), account modification (4738) and account deletion (4726).
- Analysed global security group membership changes (4728 and 4729).
- Developed and validated custom Wazuh Rule 100501 to detect Domain Admins membership changes.

**MITRE ATT&CK:** T1098 – Account Manipulation.

[View Active Directory Security Monitoring Investigation](11-active-directory-security-monitoring/README.md)

## Technical Skills Demonstrated

- SIEM deployment and administration.
- Wazuh security monitoring and alert investigation.
- Linux authentication and system log analysis.
- SSH security monitoring.
- Privileged account activity investigation.
- Event correlation and timeline reconstruction.
- MITRE ATT&CK framework mapping.
- Incident assessment and response documentation.
- Linux command-line administration.
- Windows endpoint monitoring and event log analysis.
- Sysmon process creation investigation.
- PowerShell Script Block Logging analysis.
- IOC-based threat detection.
- Phishing simulation monitoring.
- Incident timeline reconstruction and forensic documentation.
- Active Directory Domain Services administration.
- Identity provisioning, enablement and deprovisioning.
- Organisational Unit and security group management.
- Privileged group membership monitoring.
- Windows account and group management auditing.
- NTFS access control and permission configuration.
- Custom Wazuh detection engineering for IAM events.

## Future Investigations

This portfolio is actively being developed, with future work focused on privileged account monitoring, authentication and MFA investigations, identity lifecycle management and advanced IAM misconfiguration detection.

## Disclaimer

All testing documented in this repository is conducted in a controlled personal lab environment for educational and defensive cybersecurity purposes.

No unauthorised systems are targeted.

---

**Portfolio focus:** SOC Operations | SIEM | Threat Detection | Incident Response | Active Directory | IAM
