# Investigation 001: SSH Brute-Force Detection

## Overview

| Field | Details |
|---|---|
| Investigation | SSH Brute-Force Detection |
| SIEM | Wazuh 4.14.11 |
| Monitored system | Ubuntu 24.04.5 LTS |
| Source system | Kali Linux |
| Log source | `/var/log/auth.log` and journald |
| MITRE ATT&CK | T1110.001 – Password Guessing; T1021.004 – SSH |

## Objective

Detect and investigate repeated failed SSH authentication attempts against an Ubuntu system using Wazuh SIEM.

## Lab Environment

- Kali Linux: simulated SSH client and source of authentication attempts.
- Ubuntu Linux: monitored SSH server and Wazuh manager.
- Wazuh Indexer and Dashboard: event storage and investigation.

## Simulation

Eight SSH password-authentication attempts were made from Kali against the Ubuntu host using an incorrect password.

The test used password authentication with public-key authentication disabled to ensure the failed attempts were recorded.

## Detection Results

| Rule ID | Description | Severity |
|---|---|---|
| 5760 | sshd: authentication failed | 5 |
| 5715 | sshd: authentication success | 3 |

The failed authentication events identified the source IP as `192.168.56.1` and the targeted account as the Ubuntu lab user.

The successful authentication event was also observed from the same source IP. It occurred earlier than the subsequent failed attempts.

## Investigation and Analysis

The investigation involved:

1. Reviewing failed SSH authentication events in Wazuh Threat Hunting.
2. Identifying the source IP and targeted username.
3. Examining the Ubuntu authentication logs.
4. Comparing successful and failed authentication events chronologically.
5. Correlating Wazuh alerts with the underlying system logs.

The events were generated during an authorised lab exercise. The failed attempts demonstrate password-guessing activity, but failed authentication alone does not establish that an account was compromised.

The successful login occurred earlier than the simulated failed attempts. It must therefore not be described as a successful login resulting from the later password-guessing activity.

Duplicate events were observed because both journald and `/var/log/auth.log` were being collected. This is a log-source duplication issue, not evidence of additional authentication attempts.

## MITRE ATT&CK Mapping

- **T1110.001 – Password Guessing:** repeated attempts to authenticate using incorrect passwords.
- **T1021.004 – SSH:** remote access activity using the SSH protocol.

## SOC Assessment

**Disposition:** True positive detection of simulated SSH password-guessing activity; no confirmed compromise.

The alert was valid because repeated failed SSH authentication attempts were recorded. However, the available evidence did not establish unauthorised access.

## Recommended Analyst Response

- Identify the source IP and targeted account.
- Establish the sequence of successful and failed authentication events.
- Verify whether the source host and activity are authorised.
- Review successful logins, session activity and commands executed.
- Check for unusual account changes or persistence mechanisms.
- Escalate or contain the activity if evidence of unauthorised access is discovered.

## Evidence

Screenshots should include:

- Wazuh Rule 5760: failed SSH authentication.
- Wazuh Rule 5715: successful SSH authentication.
- Ubuntu authentication log showing the failed attempts.

## Skills Demonstrated

- Wazuh SIEM monitoring.
- Linux authentication-log analysis.
- SSH security monitoring.
- Event correlation and timeline reconstruction.
- MITRE ATT&CK mapping.
- Security alert assessment and disposition.

## Screenshot Evidence

### SSH authentication failure — Rule 5760

![Rule 5760 - First screenshot](screenshots/5760.png)

![Rule 5760 - Second screenshot](screenshots/5760_2.png)

### SSH authentication success — Rule 5715

![Rule 5715 - First screenshot](screenshots/5715.png)

![Rule 5715 - Second screenshot](screenshots/5715_2.png)
