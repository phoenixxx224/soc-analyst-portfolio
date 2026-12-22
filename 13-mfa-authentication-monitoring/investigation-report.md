# Authentication Monitoring Investigation Report

## 1. Investigation Overview

**Project:** MFA and Authentication Monitoring  
**Identity Provider:** Keycloak 26.8.3  
**SIEM:** Wazuh 4.14.11  
**Realm:** `soc-lab`  
**Test Account:** `mfa-test-user`  
**Monitoring Agent:** `001` — `PH03N1X-Kali`  
**Investigation Date:** 22 December 2026

### Objective

The objective was to verify that Keycloak authentication events could be collected by Wazuh and detected using custom rules.

Three controlled scenarios were investigated:

1. Successful authentication.
2. Incorrect-password authentication.
3. Invalid-OTP authentication.

## 2. Investigation Findings

### Finding 1: Successful Authentication

A successful login was performed using the test account `mfa-test-user`.

Keycloak generated a `LOGIN` event containing authentication metadata, including the realm and username.

The event was collected by the Wazuh agent and detected by custom rule `100701`.

**Result:** Successful authentication detection confirmed.

**Evidence:**
- `screenshots/05-successful-login-keycloak.png`
- `screenshots/11-wazuh-successful-login-detection.png`

### Finding 2: Incorrect Password

A controlled login attempt was performed using an incorrect password.

Keycloak generated a `LOGIN_ERROR` event containing:

`error="invalid_user_credentials"`

Wazuh detected the event using custom rule `100702`.

**Result:** Failed authentication detection confirmed.

**Evidence:**
- `screenshots/06-incorrect-password-event.png`
- `screenshots/12-wazuh-invalid-credentials-detection.png`

### Finding 3: Possible Failed OTP Authentication

A separate authentication attempt was performed using an invalid OTP.

The resulting Keycloak event contained:

- `error="invalid_user_credentials"`
- `auth_type="code"`
- `selected_credential_id`

The observed event matched the additional detection condition in custom rule `100703`.

Wazuh generated a level 10 alert with the description:

`Possible failed OTP authentication detected`

**Result:** The lab-specific possible OTP-failure detection was confirmed.

**Evidence:**
- `screenshots/07-invalid-otp-event.png`
- `screenshots/13-wazuh-possible-otp-failure-detection.png`

This detection is based on the event-field pattern observed during controlled testing. It should not be treated as a universal or conclusive MFA-failure signature.

## 3. Detection Summary

| Activity | Keycloak event | Wazuh rule | Level | Result |
|---|---|---:|---:|---|
| Successful login | `LOGIN` | `100701` | 3 | Detected |
| Incorrect password | `LOGIN_ERROR` | `100702` | 7 | Detected |
| Invalid OTP pattern | `LOGIN_ERROR` | `100703` | 10 | Detected |

## 4. Log Collection and Detection Configuration

The Keycloak application log was stored in the project directory and monitored by the Wazuh agent on Kali Linux.

The agent forwarded the collected events to the Ubuntu Wazuh manager.

Custom decoders were configured in:

`/var/ossec/etc/decoders/local_decoder.xml`

Custom detection rules were configured in:

`/var/ossec/etc/rules/local_rules.xml`

The rules provided detection for successful logins, failed credentials and the possible failed OTP pattern.

The Wazuh analysis configuration passed validation, and the manager was restarted successfully after the rule changes.

**Relevant configuration evidence:**
- `screenshots/09-wazuh-agent-log-collection.png`
- `screenshots/14-keycloak-custom-decoder.png`
- `screenshots/15-keycloak-custom-rules.png`

## 5. Security Assessment

The investigation confirmed that Keycloak authentication events could be collected and analysed through the Wazuh monitoring pipeline.

The three controlled authentication scenarios generated the expected custom detections.

The results demonstrate how identity-provider logs can be integrated into a SIEM to improve visibility into authentication activity.

The source address `172.17.0.1` recorded by Keycloak is the Docker bridge gateway address seen by the container. It should not be interpreted as the actual end-user device address.

A failed authentication event alone does not establish malicious activity. Analysts should consider repetition, account context, source information and related successful logins before determining whether an incident requires escalation.

## 6. Recommended Actions

For a production environment:

1. Monitor repeated authentication failures and investigate unusual patterns.
2. Correlate failed logins with subsequent successful authentication.
3. Monitor MFA enrolment, removal and credential changes.
4. Validate custom detection logic against the deployed Keycloak version and authentication flow.
5. Improve source-address visibility through correctly configured trusted proxy settings.
6. Protect authentication logs and administrative credentials.
7. Tune alert severity to reduce false positives.

## 7. Conclusion

The investigation successfully demonstrated end-to-end collection and detection of the three tested Keycloak authentication scenarios.

The project provided practical experience in IAM monitoring, SIEM integration, custom decoder and rule development, and evidence-based authentication investigation.

For the complete deployment procedure, architecture, decoder and rule explanations, screenshots, limitations and technical discussion, refer to the [Project README](README.md).
