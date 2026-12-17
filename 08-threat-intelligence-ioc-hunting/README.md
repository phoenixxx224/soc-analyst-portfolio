# Project 08 — Threat Intelligence IOC Hunting with Wazuh

## Overview

This project demonstrates how to integrate a custom Indicator of Compromise (IOC) list into Wazuh and detect matching source IP addresses in SSH authentication logs.

A controlled SSH authentication exercise between Kali Linux and Ubuntu generated real network-based authentication events. Wazuh collected the events, extracted the source IP, and matched it against a custom CDB list.

## Objectives

- Create and register a custom IOC list in Wazuh.
- Develop a custom detection rule.
- Detect IOC matches in SSH authentication events.
- Validate detection through Wazuh Logtest and live event ingestion.
- Investigate and document the resulting alerts.

## Lab Architecture

| Component | Details |
|---|---|
| SIEM | Wazuh 4.14.11 |
| Wazuh Manager | Ubuntu 24.04.5 |
| Ubuntu Agent | `000` |
| Kali Agent | `001` |
| Ubuntu IP | `192.168.56.10` |
| Kali IP | `192.168.56.1` |
| Detection Rule | `100301` |
| Alert Severity | 12 |

## Detection Workflow

1. Register the custom IOC list in Wazuh.
2. Add the custom SSH IOC detection rule.
3. Generate controlled SSH authentication events from Kali.
4. Collect the events through Ubuntu's journald integration.
5. Extract the source IP using the SSH decoder.
6. Match the source IP against the IOC list.
7. Generate and investigate the level-12 alert.

## Custom Detection Rule

Rule ID: `100301`

The rule matches SSH events whose extracted `srcip` exists in:

`etc/lists/project08-ip-iocs`

See [`rules/project08_ioc_rules.xml`](rules/project08_ioc_rules.xml).

## IOC List

See [`lists/ip-iocs`](lists/ip-iocs).

The list contains controlled lab indicators:

- `198.51.100.23` — reserved documentation/test address.
- `192.168.56.1` — Kali lab endpoint used for controlled detection validation.

These are test indicators, not confirmed malicious infrastructure.

## Results

The detection pipeline successfully:

- Decoded SSH authentication events.
- Extracted the source IP and username.
- Matched `192.168.56.1` against the custom IOC list.
- Triggered Wazuh rule `100301` at severity level 12.
- Produced an alert visible in the Wazuh dashboard.

## Evidence

- [`evidence/live-ssh-ioc-alert.png`](evidence/live-ssh-ioc-alert.png)
- [`reports/investigation-report.md`](reports/investigation-report.md)

## Limitations and Future Improvements

- Integrate a reputable threat-intelligence feed and document indicator provenance.
- Add domain and file-hash IOC matching.
- Enrich alerts with indicator context and confidence.
- Develop response recommendations for confirmed malicious matches.

A source-IP match alone does not prove malicious intent or system compromise.

## Conclusion

This project demonstrates practical IOC list integration, custom Wazuh rule development, SSH log analysis, source-IP correlation, and security alert investigation.
