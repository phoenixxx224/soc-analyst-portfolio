# Project 08 — IOC Detection Investigation Report

## 1. Executive Summary

This investigation demonstrates threat-intelligence IOC matching using Wazuh.
A controlled SSH authentication failure from the Kali lab machine was detected
and matched against a custom IOC list.

Wazuh generated a high-severity alert using custom rule 100301.

## 2. Lab Environment

| Component | Value |
|---|---|
| SIEM | Wazuh 4.14.11 |
| Manager | Ubuntu-24-04-5-LTS |
| Ubuntu agent ID | 000 |
| Kali endpoint | PH03N1X-Kali |
| Kali IP | 192.168.56.1 |
| Ubuntu IP | 192.168.56.10 |

## 3. Detection Details

| Field | Observed value |
|---|---|
| Event date | 2026-12-15 |
| Event time | 02:38:05 |
| Event type | Failed SSH authentication |
| Source IP | 192.168.56.1 |
| Source username | project08test |
| Decoder | sshd |
| Log source | journald |
| Wazuh rule | 100301 |
| Severity | 12 |
| Agent reporting event | Ubuntu-24-04-5-LTS (000) |
| Rule firedtimes at observation | 8 |

## 4. Detection Logic

The custom Wazuh rule checks SSH events and compares the extracted
source IP against a local CDB IOC list.

The rule triggers when the source IP matches an entry in:

`etc/lists/project08-ip-iocs`

## 5. IOC Database

| Indicator | Label | Classification |
|---|---|---|
| 198.51.100.23 | PROJECT08-TEST-IOC | Reserved documentation/test address |
| 192.168.56.1 | PROJECT08-KALI-LAB-IOC | Controlled lab endpoint |

Neither entry is presented as a confirmed malicious indicator.
The Kali address is used to validate matching against real lab SSH traffic.

## 6. Investigation Findings

- A successful SSH connection from Kali to Ubuntu established real network connectivity.
- Controlled failed authentication using a test username generated an SSH event.
- Ubuntu's Wazuh agent collected the event through journald.
- The SSH decoder extracted the source IP and username.
- Custom rule 100301 matched the source IP against the IOC list.
- Wazuh generated a level-12 alert visible in the dashboard.

## 7. Evidence

- `../evidence/live-ssh-ioc-alert.png`
- `../rules/project08_ioc_rules.xml`
- `../lists/ip-iocs`

## 8. Limitations

- The IOC entries are controlled test indicators, not verified threat-intelligence feed data.
- A source-IP match alone does not establish malicious intent or compromise.
- No credential collection or external attack was performed.
- Further enrichment with reputable threat-intelligence feeds is required
  before treating indicators as production threat intelligence.

## 9. Conclusion

The lab successfully demonstrated IOC list integration, custom Wazuh rule
configuration, SSH event collection, source-IP matching, and high-severity
alert generation.
