# Project 07 — GoPhish Phishing Detection and Incident Investigation

## Overview

This project demonstrates a controlled phishing simulation using GoPhish and a Wazuh SIEM. The objective was to generate phishing-related activity, collect endpoint telemetry, create custom Wazuh detection rules, and investigate the resulting campaign events.

The lab used a controlled test recipient:
`soc-analyst@lab.local`

No real third-party targets or credentials were used.

## Lab Architecture

| Component | Role |
|---|---|
| Kali Linux (`PH03N1X`) | GoPhish host and Wazuh agent |
| Ubuntu 24.04 | Wazuh Manager, Indexer and Dashboard |
| GoPhish | Phishing campaign simulation |
| Wazuh | Log collection, detection and alert investigation |

## Detection Engineering

Two custom Wazuh rules were created.

| Rule ID | Description | Severity |
|---|---|---:|
| 100201 | GoPhish: campaign email send event observed | 5 |
| 100202 | GoPhish: tracking-link request detected | 10 |

### Rule 100201 — Email activity

Detects GoPhish log events containing `Email sent`.

### Rule 100202 — Tracking-link request

Matches GoPhish events containing `rid=` when the program name is `gophish`.

Both rules were tested using `wazuh-logtest`. Live alerts were subsequently confirmed in Wazuh's `alerts.json` and the Threat Hunting dashboard.

## Campaign Investigation

GoPhish database records for campaign ID 3 (`soc phishing`) showed:

| UTC timestamp | Event |
|---|---|
| 2026-12-13 23:28:47.737 | Campaign created |
| 2026-12-13 23:28:47.819 | Email sent event recorded |
| 2026-12-13 23:29:03.113 | Clicked Link event recorded |

Recipient: `soc-analyst@lab.local`

GoPhish recorded the recipient's campaign status as `Clicked Link`.

The click was recorded approximately 15.3 seconds after the email-sent event.

**Evidence interpretation:** The database confirms that GoPhish recorded an email-sent event and a subsequent link-click event. The email-sent event alone does not establish successful mailbox delivery.

## Wazuh Alert Investigation

Wazuh generated live alerts for both custom rules:

- Rule 100201 — campaign email send event.
- Rule 100202 — tracking-link request.

The alerts identified the reporting agent as `PH03N1X-Kali` with agent IP `192.168.56.1`.

A separate manual HTTP request was generated for telemetry validation:

`GET /?rid=PROJECT07-LIVE-CLICK-2`

The request returned HTTP `404` and was recorded in the GoPhish journal. Wazuh generated a severity-10 alert for this event.

This manual 404 request is separate from the campaign's recorded `Clicked Link` event. It demonstrates log collection and rule execution, not a successful campaign click.

## Investigation Findings

1. GoPhish recorded campaign creation.
2. GoPhish recorded an email-sent event for the test recipient.
3. GoPhish recorded a subsequent link-click event.
4. Wazuh collected GoPhish-related endpoint telemetry.
5. Custom rules 100201 and 100202 generated live alerts.
6. No `Submitted Data` event was established by the campaign records reviewed.

## MITRE ATT&CK Mapping

| Technique | Relevance |
|---|---|
| T1566.002 — Spearphishing Link | Simulated phishing link delivery |
| T1204.001 — Malicious Link | Simulated user interaction with a link |

These mappings describe the simulated activity and do not establish that a real attacker was involved.

## Incident Disposition

**Classification:** Controlled phishing simulation with a campaign link click recorded.

**Disposition:** Investigated. The available evidence does not establish credential submission or account compromise.

## Limitations and Further Improvements

- The email-sent event does not independently prove mailbox delivery.
- No credential submission was confirmed.
- The manual HTTP 404 request was generated locally and is not evidence of an external attacker.
- The Wazuh alert currently identifies the reporting agent IP. The client IP embedded in the raw HTTP log has not been extracted into a dedicated Wazuh field.
- The tracking-link rule detects requests containing `rid=`; it does not independently determine whether a destination URL is approved or unapproved.
- Future improvements include client-IP extraction, URL allowlist validation, and correlation with additional endpoint and network telemetry.

## Evidence

- `evidence/campaign-events.csv` — exported GoPhish campaign event records.
- `evidence/dashboard-wazuh.png` — Wazuh dashboard showing custom detection alerts.
- `docs/evidence/campaign-timeline.txt` — campaign investigation timeline.

## Skills Demonstrated

- GoPhish campaign simulation
- Linux journald log collection
- Wazuh agent and manager integration
- Custom Wazuh detection rule development
- SIEM alert validation
- Event correlation and incident triage
- MITRE ATT&CK mapping
- Evidence preservation and incident documentation
