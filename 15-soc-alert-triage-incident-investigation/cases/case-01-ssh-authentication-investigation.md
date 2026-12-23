# Case 01: SSH Authentication Failure Investigation

## 1. Case Overview

| Field | Value |
|---|---|
| Case ID | SOC-2026-001 |
| Category | SSH Authentication |
| Affected host | Ubuntu-24-04-5-LTS |
| Wazuh agent | 000 |
| Detection rule | 5760 |
| Alert severity | Level 5 |
| Status | Investigated — failed authentication observed |
| Source IP | 192.168.56.1 |
| Target account | phoenix_xxx |

## 2. Alert Description

Wazuh generated an alert for a failed SSH password authentication attempt on the Ubuntu endpoint.

The event was collected from journald and decoded by the SSH daemon decoder.

## 3. Event Evidence

- Event timestamp: 2026-12-07 05:12:27 UTC
- Wazuh timestamp: 2026-12-07 05:12:28.577
- Source IP: 192.168.56.1
- Source port: 39802
- Destination account: phoenix_xxx
- Detection rule: 5760
- Rule description: sshd: authentication failed.
- Rule level: 5
- Rule fired-times field: 2
- Event location: journald

Observed log:

    Failed password for phoenix_xxx from 192.168.56.1 port 39802 ssh2

## 4. Initial Analysis

The event confirms an unsuccessful SSH password authentication attempt against the Ubuntu endpoint.

The source address belongs to the isolated lab network and corresponds to the Kali lab host. The activity is therefore consistent with the previously documented SSH detection exercise.

A failed authentication event alone does not demonstrate successful access, account compromise, or lateral movement.

## 5. MITRE ATT&CK Context

- T1110.001 — Password Guessing.

The Wazuh rule also includes T1021.004 (SSH) in its metadata. This identifies the SSH technique context, but the observed failed login does not prove successful remote access.

## 6. Investigation Assessment

**Finding:** Failed SSH authentication observed.

**Assessment:** Detection validated. No evidence of successful compromise is established by this event alone.

**Disposition:** Document as authorized lab activity. Further investigation would require reviewing surrounding authentication events for successful logins, repeated failures, and any subsequent suspicious activity.

## 7. Related Project Evidence

Original Project 01 screenshots:

- `../../01-ssh-bruteforce-detection/screenshots/5760.png`
- `../../01-ssh-bruteforce-detection/screenshots/5760_2.png`
- `../../01-ssh-bruteforce-detection/screenshots/5715.png`
- `../../01-ssh-bruteforce-detection/screenshots/5715_2.png`

These screenshots are retained in their original project directory to preserve evidence provenance.

## 8. Conclusion

The investigation demonstrates how a Tier 1 SOC analyst can interpret an SSH authentication alert, identify the affected endpoint and account, examine source information, assess the detection's significance, and avoid claiming compromise without supporting evidence.

## 9. Correlated Successful Authentication Event

A second Wazuh event was identified on the same endpoint and account.

| Field | Value |
|---|---|
| Event timestamp | 2026-12-07 05:05:43 UTC |
| Wazuh timestamp | 2026-12-07 05:05:45.507 |
| Detection rule | 5715 |
| Rule description | sshd: authentication success. |
| Rule level | 3 |
| Source IP | 192.168.56.1 |
| Source port | 33578 |
| Target account | phoenix_xxx |
| Affected host | Ubuntu-24-04-5-LTS |

Observed log:

    Accepted password for phoenix_xxx from 192.168.56.1 port 33578 ssh2

## 10. Correlation and Timeline Analysis

Two authentication events were identified:

1. 05:05:43 UTC — Successful SSH authentication (Rule 5715).
2. 05:12:27 UTC — Failed SSH authentication (Rule 5760).

Both events concern the same account, endpoint, and source IP. They occurred approximately 6 minutes and 44 seconds apart, using different source ports.

The successful event establishes that authentication occurred. The later failed event establishes a separate unsuccessful authentication attempt.

The source IP corresponds to the Kali host in the isolated SOC lab. This activity is consistent with authorized lab operations.

The available evidence does not establish that the failed attempt was an attack, nor does it establish unauthorized access.

## 11. Revised Investigation Assessment

**Confirmed observations:**
- Successful SSH authentication.
- Subsequent failed SSH authentication.
- Both events originated from the same lab source IP.
- Both events targeted the same account on the same Ubuntu endpoint.

**Assessment:** Authentication activity successfully detected and correlated. No confirmed security incident.

**Disposition:** Authorized lab activity; retain as an investigated and documented case.


## 12. Visual Evidence

### Successful SSH Authentication — Rule 5715

![Wazuh successful SSH authentication alert](../screenshots/case-01-ssh-success.png)

### Failed SSH Authentication — Rule 5760

![Wazuh failed SSH authentication alert](../screenshots/case-01-ssh-failure.png)
