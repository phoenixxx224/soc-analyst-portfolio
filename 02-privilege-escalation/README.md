# Investigation 002: Privileged Activity and Failed Sudo Authentication

## Overview

| Field | Details |
|---|---|
| Investigation | Privileged Activity and Failed Sudo Authentication |
| SIEM | Wazuh 4.14.11 |
| Monitored system | Ubuntu 24.04.5 LTS |
| Log source | `/var/log/auth.log` and journald |
| MITRE ATT&CK | T1548.003 – Sudo and Sudo Caching |

## Objective

Monitor privileged command execution and investigate repeated failed sudo authentication attempts on a Linux endpoint.

## Lab Environment

- Ubuntu 24.04.5 LTS.
- Wazuh Manager 4.14.11.
- Wazuh Indexer and Dashboard.
- Filebeat 7.10.2.

## Simulation

Two activities were examined.

### Test 1: Successful sudo execution

The following commands were executed:

```bash
sudo -k
sudo whoami
```

The command returned `root`, confirming successful privilege elevation.

Wazuh generated:

| Rule ID | Description | Severity |
|---|---|---|
| 5402 | Successful sudo to ROOT executed | 3 |

### Test 2: Failed sudo authentication

The following commands were executed:

```bash
sudo -k
sudo -v
```

Three incorrect password attempts were entered before the correct password was supplied.

Wazuh generated:

| Rule ID | Description | Severity |
|---|---|---|
| 5503 | PAM: User failed login | As displayed in Wazuh |
| 5404 | Repeated failed sudo authentication attempts | 10 |

The Ubuntu authentication log recorded:

```text
3 incorrect password attempts
TTY=pts/1
PWD=/home/phoenix_xxx
USER=root
COMMAND=validate
```

## Investigation and Analysis

The investigation involved:

1. Reviewing the successful sudo event.
2. Examining the failed authentication alerts.
3. Identifying the account and terminal session involved.
4. Correlating Wazuh events with `/var/log/auth.log`.
5. Reviewing the privileged commands recorded in the authentication logs.

The successful `sudo whoami` activity occurred before the later failed authentication exercise.

The repeated failed attempts were followed by the correct password being entered during the authorised lab test. This does not establish malicious activity.

The high-severity Rule 5404 alert warrants investigation because repeated failed privileged authentication attempts may indicate password guessing or misuse of an account.

A SOC analyst should not automatically classify the activity as benign or malicious based only on the alert severity or the eventual authentication result.

## MITRE ATT&CK Mapping

- **T1548.003 – Sudo and Sudo Caching:** abuse or misuse of sudo privileges and authentication caching.

## SOC Assessment

**Disposition:** True positive detection of repeated failed sudo authentication during an authorised lab simulation; no confirmed privilege compromise.

The detection was valid. The observed activity was authorised, and the available evidence did not establish unauthorised privilege escalation.

## Recommended Analyst Response

- Verify whether the account is authorised to use sudo.
- Identify the affected user and terminal session.
- Review the timestamps of failed and successful authentication.
- Examine commands executed with elevated privileges.
- Check account membership and sudoers configuration for unauthorised changes.
- Correlate with other endpoint events.
- Escalate if suspicious commands, unauthorised access or persistence are identified.

## Evidence

Screenshots should include:

- Wazuh Rule 5402: successful sudo execution.
- Wazuh Rule 5403: failed authentication.
- Wazuh Rule 5404: repeated failed sudo authentication.
- Ubuntu authentication log showing the three incorrect attempts.

## Skills Demonstrated

- Privileged activity monitoring.
- Linux authentication-log analysis.
- Wazuh alert investigation.
- Event correlation.
- MITRE ATT&CK mapping.
- Severity assessment and incident disposition.

## Screenshot Evidence

### Successful sudo execution — Rule 5402

![Rule 5402 - First screenshot](screenshots/5402.png)

![Rule 5402 - Second screenshot](screenshots/5402_2.png)

### PAM authentication failure — Rule 5503

![Rule 5503 - First screenshot](screenshots/5503.png)

![Rule 5503 - Second screenshot](screenshots/5503_2.png)

### Repeated failed sudo authentication — Rule 5404

![Rule 5404 - First screenshot](screenshots/rule_5404.png)

![Rule 5404 - Second screenshot](screenshots/rule_5404_2.png)
