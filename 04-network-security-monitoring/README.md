# Investigation 004 — Network Security Monitoring & Suspicious Traffic Analysis

## Overview

This investigation demonstrates network traffic monitoring, packet analysis, intrusion detection, and centralised security alerting using Wireshark, Suricata, and Wazuh.

A controlled TCP SYN scan was performed from a Kali Linux host against an Ubuntu virtual machine in an isolated VirtualBox host-only network. Wireshark was used to capture network traffic, Suricata inspected the traffic and generated a custom detection alert, and Wazuh processed the Suricata EVE JSON event and generated a corresponding security alert.

The exercise demonstrates an end-to-end network detection workflow.

## Lab Environment

| Component | Configuration |
|---|---|
| Attacker / traffic generator | Kali Linux |
| Network sensor and Wazuh manager | Ubuntu 24.04.5 LTS |
| Packet analysis | Wireshark |
| Network IDS | Suricata 7.0.3 |
| SIEM | Wazuh 4.14.11 |
| Wazuh Indexer | Wazuh Indexer 4.14.11 |
| Network interface monitored by Suricata | enp0s8 |
| Kali host-only IP | 192.168.56.1 |
| Ubuntu host-only IP | 192.168.56.10 |

## Objective

- Capture and inspect network traffic using Wireshark.
- Monitor incoming traffic using Suricata.
- Detect a controlled TCP SYN port scan using a custom Suricata rule.
- Forward Suricata EVE JSON events to Wazuh.
- Verify that Wazuh generates and indexes a corresponding security alert.
- Document the observed network activity and detection results.

## Network Architecture

Kali generated the test traffic over the VirtualBox host-only network. Ubuntu monitored the traffic through its `enp0s8` interface.

The detection pipeline was:

1. Kali generated TCP SYN scan traffic.
2. Wireshark captured packets on Kali's `vboxnet0` interface.
3. Suricata inspected traffic on Ubuntu's `enp0s8` interface.
4. Suricata wrote detection events to `/var/log/suricata/eve.json`.
5. Wazuh Logcollector monitored the EVE JSON file.
6. Wazuh Analysis Engine generated security alerts.
7. Wazuh Indexer stored the alerts for investigation in the Dashboard.

## Investigation Procedure

### 1. Baseline Traffic Capture

A baseline packet capture was collected on Kali:

```bash
sudo tcpdump -i vboxnet0 -nn -s 0 -c 100 \
  -w ~/soc-analyst-portfolio/baseline-traffic.pcap \
  'host 192.168.56.10'
```

The capture contained 55 Ethernet frames:

| Protocol | Frames |
|---|---:|
| Ethernet | 55 |
| IPv4 | 51 |
| TCP | 31 |
| ICMP | 20 |
| ARP | 4 |

The baseline included normal Wazuh agent-to-manager communication over TCP port 1514 and ICMP request/reply traffic between the lab hosts.

### 2. Controlled TCP SYN Scan

A controlled scan was performed from Kali against the Ubuntu VM:

```bash
sudo nmap -sS -Pn -p 1-200 -T3 --reason 192.168.56.10
```

Observed results:

- Target host was reachable.
- TCP port 22 (SSH) was open.
- The remaining 199 scanned TCP ports were closed.
- Nmap completed the scan in approximately 1.67 seconds.

This activity was authorised and conducted against the researcher's own lab environment.

### 3. Suricata Configuration and Detection

Suricata 7.0.3 was configured to monitor Ubuntu's `enp0s8` interface using AF_PACKET.

The existing Emerging Threats rules were retained. A separate local rule file was created at:

`/var/lib/suricata/rules/local.rules`

Custom detection rule:

```text
alert tcp 192.168.56.1 any -> 192.168.56.10 any (msg:"LOCAL TCP SYN Port Scan Detected"; flags:S; detection_filter:track by_src, count 20, seconds 10; classtype:attempted-recon; sid:1000001; rev:1;)
```

The rule detects matching TCP SYN packets from the specified Kali source to the specified Ubuntu destination when the configured threshold is reached.

The Suricata configuration was updated to load both rule files:

```yaml
rule-files:
  - suricata.rules
  - local.rules
```

Configuration validation confirmed:

- Two rule files processed.
- 53,608 rules successfully loaded.
- Zero rules failed.

After the controlled scan was repeated, Suricata generated events with:

| Field | Observed value |
|---|---|
| Event type | alert |
| Signature ID | 1000001 |
| Signature | LOCAL TCP SYN Port Scan Detected |
| Source IP | 192.168.56.1 |
| Destination IP | 192.168.56.10 |
| Suricata severity | 2 |

The events were recorded in `/var/log/suricata/eve.json`.

### 4. Wazuh Integration and Alert Verification

Wazuh Manager was configured to monitor the Suricata EVE JSON log:

```xml
<localfile>
  <log_format>json</log_format>
  <location>/var/log/suricata/eve.json</location>
</localfile>
```

The JSON decoder capacity was adjusted through the local internal options override to accommodate the Suricata event fields.

Wazuh successfully processed the Suricata alert and generated:

| Field | Observed value |
|---|---|
| Wazuh rule ID | 86601 |
| Rule description | Suricata: Alert - LOCAL TCP SYN Port Scan Detected |
| Wazuh level | 3 |
| Agent ID | 000 |
| Agent name | Ubuntu-24-04-5-LTS |
| Source IP | 192.168.56.1 |
| Destination IP | 192.168.56.10 |
| Event location | /var/log/suricata/eve.json |
| Index | wazuh-alerts-4.x-2026.12.07 |

The event was confirmed in:

`/var/ossec/logs/alerts/alerts.json`

It was also visible in the Wazuh Dashboard under Threat Hunting → Events.

## Findings and Analysis

### Detection Result

The controlled TCP SYN scan was successfully observed by the network monitoring stack.

- Wireshark provided packet-level visibility.
- Suricata recorded network flow events and generated alerts using the custom detection rule.
- Wazuh processed the Suricata JSON events and generated rule 86601 alerts.
- The Wazuh Indexer stored the resulting events for dashboard investigation.

### Analyst Assessment

**Classification:** True positive detection of authorised test activity.

The detection was successful because the observed traffic matched the configured SYN packet threshold.

The scan identified SSH as an open TCP service on the Ubuntu target. The other scanned ports were reported closed.

Suricata's alert action was `allowed`, indicating that the traffic was detected but not blocked. This configuration provided monitoring and detection rather than inline prevention.

The repeated alert records represent multiple matching events generated during the scan. They should not be interpreted as separate confirmed attacks.

No evidence from this exercise establishes unauthorised access or system compromise.

## MITRE ATT&CK Mapping

| Technique | ID | Relevance |
|---|---|---|
| Network Service Discovery | T1046 | Scanning network services to identify accessible ports and services. |

The mapping describes the simulated behaviour. It does not imply malicious intent because the activity was authorised.

## Limitations

- The custom Suricata rule uses fixed lab source and destination IP addresses. It is designed for this exercise rather than general-purpose deployment.
- The rule uses a packet-count threshold and is a detection heuristic, not definitive proof of malicious scanning.
- Suricata was configured for detection, not traffic blocking.
- The sensor monitors traffic visible on its host-only interface; it does not automatically observe unrelated traffic between other network devices.
- The Wazuh alert level reflects the configured Wazuh rule, while Suricata's severity is a separate value.

## Skills Demonstrated

- Network packet capture and analysis with Wireshark.
- TCP SYN scan interpretation using Nmap.
- Suricata IDS installation and configuration.
- Custom Suricata signature development.
- EVE JSON event monitoring and analysis.
- Wazuh JSON log ingestion and alert verification.
- SIEM investigation and event correlation.
- MITRE ATT&CK technique mapping.
- Evidence-based incident assessment and documentation.

## Evidence

### Wireshark — Packet Analysis

**TCP SYN scan packets**

![Wireshark TCP SYN scan](screenshots/wireshark-syn-scan.png)

**TCP SYN-ACK responses**

![Wireshark SYN-ACK responses](screenshots/wireshark-syn-ack-scan.png)

**Additional TCP response packets**

![Wireshark TCP response packets](screenshots/wireshark-ack-scan.png)

### Nmap — Scan Results

![Nmap scan results](screenshots/nmap-scan-results.png)

### Suricata — Intrusion Detection

![Suricata custom SYN scan alert](screenshots/suricata-alert.png)

### Wazuh — SIEM Alert Verification

![Wazuh Suricata alert](screenshots/wazuh-alert.png)

**Indexed event details**

![Wazuh event details](screenshots/wazuh-event-details.png)



## Conclusion

This investigation successfully demonstrated an end-to-end network security monitoring and detection workflow.

Network traffic generated from Kali was captured using Wireshark, inspected by Suricata, matched against a custom TCP SYN detection rule, and forwarded to Wazuh for security alert generation and centralised visibility.

The exercise demonstrates practical experience with packet analysis, network intrusion detection, SIEM integration, and security event investigation.
