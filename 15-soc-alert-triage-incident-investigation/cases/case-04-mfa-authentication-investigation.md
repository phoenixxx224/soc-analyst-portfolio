# Case 04 — MFA and Keycloak Authentication Failure Investigation

## 1. Case Overview

| Field | Details |
|---|---|
| Case ID | SOC-CASE-004 |
| Investigation | Keycloak authentication failure |
| Severity | High — Wazuh rule level 10 |
| Source | Keycloak authentication logs |
| Monitoring platform | Wazuh |
| Endpoint | PH03N1X-Kali |
| Wazuh agent ID | 001 |
| Detection rule | 100703 |
| Event classification | Failed authentication — invalid credentials |
| Event time | 2026-12-22 12:23:51 UTC (source log timestamp) |
| Disposition | Authentication failure detected; OTP-specific cause not confirmed |

## 2. Alert Evidence

The Wazuh dashboard recorded the following alert:

| Field | Observed value |
|---|---|
| Index | wazuh-alerts-4.x-2026.12.22 |
| Agent | PH03N1X-Kali |
| Agent ID | 001 |
| Agent IP | 192.168.56.1 |
| Source IP | 172.17.0.1 |
| Decoder | keycloak-auth |
| Rule ID | 100703 |
| Rule level | 10 |
| Rule description | Possible failed OTP authentication detected |
| Event type | LOGIN_ERROR |
| Realm | soc-lab |
| Client | account-console |
| Authentication error | invalid_user_credentials |
| Rule groups | keycloak, authentication, project13, authentication_failed, mfa_failure |

Sensitive user and credential-related identifiers were redacted from the displayed event evidence.

## 3. Event Analysis

The Keycloak log recorded a `LOGIN_ERROR` event for the `soc-lab` realm. The event contained the error value `invalid_user_credentials`.

The custom Keycloak decoder successfully parsed the event, and Wazuh generated alert 100703 at level 10.

The event confirms an unsuccessful authentication attempt. However, the `invalid_user_credentials` value does not independently establish whether the failure resulted from an incorrect password, an incorrect OTP, or another credential-validation issue.

The rule description identifies a possible OTP failure, but the underlying event does not explicitly identify an OTP-specific error. This distinction is important when assessing detection accuracy.

## 4. Source and Context

The event originated from the Keycloak container environment and was collected through the monitored Keycloak log file on the Kali endpoint.

The recorded source IP was `172.17.0.1`, a Docker-related address in this lab environment. It should not be treated as an external attacker IP without additional network evidence.

The affected application was Keycloak's `account-console` client in the `soc-lab` realm.

## 5. MITRE ATT&CK Context

- **T1078 — Valid Accounts:** Relevant as authentication monitoring context, but this event does not prove valid-account use.
- **T1110 — Brute Force:** A possible investigative consideration if repeated failures are correlated with additional evidence. This single event does not establish brute-force activity.

No confirmed ATT&CK technique is assigned solely from this event.

## 6. Analyst Assessment

**Classification:** Failed authentication; cause not fully determined.

**Finding:** Wazuh detected a Keycloak login failure and generated a level 10 alert through custom rule 100703.

**Limitations:** The underlying event reports `invalid_user_credentials`, not an explicit OTP-specific failure. The alert description therefore indicates a more specific cause than the available event evidence confirms.

The event alone does not establish account compromise, brute-force activity, or malicious intent.

## 7. Recommended Analyst Actions

1. Review adjacent Keycloak authentication events for the same account and source.
2. Correlate successful and failed login events to identify unusual authentication patterns.
3. Review repeated failures and their frequency before considering brute-force classification.
4. Refine the custom detection rule so OTP-specific failures are distinguished from general invalid-credential events.
5. Preserve sanitized event evidence for future correlation.

## 8. Final Disposition

The alert demonstrates successful collection, decoding, and detection of a Keycloak authentication failure in Wazuh.

The event is classified as an unsuccessful authentication attempt with an unresolved credential-failure cause. OTP-specific failure and malicious activity remain unconfirmed.

## 9. Evidence Screenshot

![Wazuh Keycloak authentication failure alert](../screenshots/case-04-keycloak-authentication-failure.png)
