# SOC Analyst Portfolio

Hands-on cybersecurity investigations focused on security monitoring, SIEM operations, threat detection, log analysis and incident response.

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
| Operating system | Ubuntu 24.04.5 LTS |
| Security testing system | Kali Linux |
| Log collection and forwarding | Wazuh Agent and Filebeat |
| Search and storage | Wazuh Indexer |
| Visualisation | Wazuh Dashboard |
| Virtualisation | Oracle VirtualBox |

### Lab Architecture

- **Ubuntu:** Hosts Wazuh Manager, Indexer and Dashboard and serves as the monitored Linux system.
- **Kali Linux:** Used as the testing workstation and monitored endpoint.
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

## Future Investigations

This portfolio is actively being developed. Planned investigations include:

- Linux incident response.
- Phishing investigation.
- Threat intelligence analysis.
- End-to-end SOC incident investigation.

## Disclaimer

All testing documented in this repository is conducted in a controlled personal lab environment for educational and defensive cybersecurity purposes.

No unauthorised systems are targeted.

---

**Portfolio focus:** Security Monitoring | Threat Detection | SIEM | Incident Investigation | Incident Response
