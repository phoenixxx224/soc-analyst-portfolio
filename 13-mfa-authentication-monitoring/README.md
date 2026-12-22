# Project 13: MFA and Authentication Monitoring with Keycloak and Wazuh

## 1. Project Overview

This project demonstrates how a Security Operations Centre (SOC) analyst can monitor authentication activity, investigate failed login attempts, and develop custom SIEM detections for authentication and multi-factor authentication (MFA) events.

The lab integrates **Keycloak 26.8.3**, an Identity and Access Management (IAM) platform, with **Wazuh 4.14.11**, a security monitoring and SIEM platform.

Keycloak generates authentication events when users successfully authenticate or encounter login failures. These events are written to an application log file. A Wazuh agent running on the Kali Linux host monitors that file and forwards the events to the Wazuh manager running on an Ubuntu virtual machine.

Custom Wazuh decoders and rules are used to identify:

- Successful Keycloak logins.
- Failed authentication attempts caused by invalid credentials.
- A possible failed OTP authentication pattern observed during controlled testing.

The project demonstrates the complete monitoring workflow: deploying an identity provider, configuring MFA, generating authentication events, collecting logs, creating custom detection logic, validating the configuration, and investigating alerts in the Wazuh dashboard.

All authentication tests were performed in a locally controlled lab environment.

## 2. Project Objectives

The objectives of this project were to:

1. Deploy Keycloak as a local identity provider.
2. Create a dedicated test realm and authentication account.
3. Enrol the test account in time-based one-time password (TOTP) authentication.
4. Examine Keycloak's conditional MFA browser authentication flow.
5. Enable Keycloak user-event logging.
6. Generate successful-login, incorrect-password and invalid-OTP events.
7. Configure the Wazuh agent to monitor the Keycloak application log.
8. Forward Keycloak events to the Wazuh manager.
9. Create custom Wazuh decoders to identify authentication events and extract useful fields.
10. Create custom Wazuh rules for successful and failed authentication.
11. Develop a more specific rule for a possible failed OTP authentication pattern.
12. Verify the resulting alerts in the Wazuh dashboard.
13. Preserve technical evidence and document the investigation.

## 3. Lab Environment and Architecture

### 3.1 Lab components

| Component | Configuration / role |
|---|---|
| Kali Linux host | `PH03N1X`; runs Keycloak in Docker and the Wazuh agent |
| Keycloak | Version 26.8.3; identity provider and authentication-event source |
| Docker | Runs the Keycloak container |
| Ubuntu virtual machine | Wazuh manager, indexer and dashboard |
| Wazuh | Version 4.14.11 |
| Wazuh agent | Agent ID `001`, name `PH03N1X-Kali` |
| Keycloak realm | `soc-lab` |
| Test account | `mfa-test-user` |
| Authentication method | Password and enrolled TOTP credential |

### 3.2 Network details

| System / service | Address |
|---|---|
| Keycloak host binding | `127.0.0.1:8080` |
| Ubuntu Wazuh manager | `192.168.56.10` |
| Keycloak-observed source address | `172.17.0.1` |

Keycloak was bound to the Kali host's loopback interface on port 8080. This kept the lab service locally accessible rather than publishing it on every host network interface.

**Important source-address qualification:** Keycloak recorded `172.17.0.1` in the observed events. This is the Docker bridge gateway address seen by the container. It must not be represented as the actual end-user device IP. The Wazuh agent identity and the source address recorded inside the Keycloak event are different pieces of information.

### 3.3 Event collection and detection flow

The architecture follows this sequence:

```text
Test user
   |
   | Password and TOTP authentication
   v
Keycloak 26.8.3
   |
   | User authentication events
   v
keycloak.log
   |
   | Monitored by Wazuh agent 001
   v
Kali Linux Wazuh agent
   |
   | Forwarded security events
   v
Ubuntu Wazuh manager
   |
   | Custom Keycloak decoder
   v
Custom Wazuh detection rules
   |
   | Matching alerts
   v
Wazuh indexer and dashboard
```

The key distinction is that Keycloak generates the authentication events, the Wazuh agent collects and forwards them, the decoder extracts useful information, and the rules determine whether the events match the detection conditions.

## 4. Keycloak Deployment

### 4.1 Container deployment

Keycloak was deployed using the official container image:

`quay.io/keycloak/keycloak:26.8.3`

The container was configured with:

- A persistent Docker volume named `project13-keycloak-data`.
- A host-mounted directory for Keycloak application logs.
- A memory limit of 1500 MB.
- A CPU limit of 2 CPUs.
- A restart policy of `unless-stopped`.
- A local-only host port binding on `127.0.0.1:8080`.

Persistent storage allows Keycloak's data to survive container recreation. The host-mounted log directory makes the application log accessible to the Wazuh agent running outside the container.

### 4.2 Keycloak logging configuration

The container startup configuration included:

```text
start-dev
--log=console,file
--log-file=/opt/keycloak/data/log/keycloak.log
--spi-events-listener-jboss-logging-success-level=info
```

The `--log=console,file` option enables console and file logging. The `--log-file` option specifies the application log destination.

The `--spi-events-listener-jboss-logging-success-level=info` option was important to this lab because successful authentication events were not appearing in the file with the previous success-event logging level. Setting the success logging level to `info` allowed successful login events to be recorded.

The container startup logs confirmed that Keycloak 26.8.3 started and listened on port 8080.

**Operational note:** The deployment used Keycloak development mode for a controlled local lab. Development mode is not an appropriate production deployment configuration.

## 5. Realm and Test Account Configuration

### 5.1 Creating the `soc-lab` realm

A dedicated realm named `soc-lab` was created.

A Keycloak realm is an isolated identity-management space containing its own users, clients, roles, authentication settings and related configuration.

Using a separate realm kept the lab's test authentication activity separate from the master administration realm.

![Keycloak soc-lab realm configuration](screenshots/01-keycloak-realm.png)

### 5.2 Creating the test user

A test account named `mfa-test-user` was created inside the `soc-lab` realm.

A password was assigned, and the Temporary password setting was disabled so the account could complete normal authentication without being forced to change its password during the test.

This account was used to generate the controlled authentication events examined in the project.

### 5.3 Enrolling the account in TOTP

The test account was enrolled in a time-based one-time password authenticator.

TOTP is an authentication mechanism that generates short-lived codes using a shared secret and the current time. The configured policy used:

- Time-based OTP.
- SHA-1.
- Six-digit codes.
- A 30-second time interval.

The authenticator application generated the codes used during testing.

![Test account OTP enrolment](screenshots/02-user-otp-enrollment.png)

A password is a knowledge-based authentication factor. An authenticator-generated OTP provides an additional possession-based factor. Using more than one factor can make unauthorised account access more difficult when a password alone has been compromised.

### 5.4 Understanding the conditional MFA flow

The Keycloak browser authentication flow was inspected to understand how OTP authentication was applied.

The observed configuration included:

- `Browser - conditional 2fa` with a Conditional requirement.
- `Condition - User Configured` with a Required requirement.
- `OTP Form` with an Alternative requirement inside the conditional subflow.

The condition checks whether the user has an OTP credential configured. When the condition is satisfied, the OTP form participates in the authentication flow.

This is conditional MFA: the flow can require OTP for users who have configured the relevant credential. It should not be described as proof that every account in the realm is universally required to use OTP.

![Keycloak conditional MFA authentication flow](screenshots/03-conditional-mfa-flow.png)

## 6. Enabling Keycloak Authentication Event Logging

Keycloak's realm-level user-event logging was enabled through the Events configuration.

The `jboss-logging` event listener was selected to make user authentication events available through application logging.

Events observed during the project included:

- `LOGIN`
- `LOGIN_ERROR`
- `LOGOUT`
- `CODE_TO_TOKEN`
- `UPDATE_PROFILE`

These events provide useful visibility into authentication activity and account interactions.

![Keycloak event configuration](screenshots/04-keycloak-event-configuration.png)

### 6.1 Successful login test

A successful login was performed using `mfa-test-user`.

Keycloak recorded a `LOGIN` event. The observed event included fields such as:

- `type="LOGIN"`
- `realmName="soc-lab"`
- `username="mfa-test-user"`
- `auth_method="openid-connect"`
- `auth_type="code"`
- `selected_credential_id`
- `clientId="account-console"`

![Successful Keycloak login event](screenshots/05-successful-login-keycloak.png)

The `selected_credential_id` field indicates that a credential was selected during the authentication flow. It does not, by itself, conclusively prove that a particular login completed TOTP verification. OTP enrolment and the configured authentication flow were verified separately.

### 6.2 Incorrect-password test

A controlled login attempt was performed using an incorrect password.

Keycloak recorded a `LOGIN_ERROR` event containing:

`error="invalid_user_credentials"`

This confirmed that an unsuccessful authentication attempt was being recorded by Keycloak.

![Incorrect-password event in Keycloak](screenshots/06-incorrect-password-event.png)

### 6.3 Invalid-OTP test

A separate authentication attempt was performed using an invalid OTP.

The resulting event also contained:

`error="invalid_user_credentials"`

The invalid-OTP event observed during this controlled test included:

- `auth_type="code"`
- `selected_credential_id`

The incorrect-password event observed during the comparison test did not include those same fields.

This difference provided a useful lab-specific indicator for the more specific Wazuh detection rule.

It is important not to treat this pattern as a universal Keycloak signature. Event fields can vary depending on Keycloak versions, authentication flows and the precise point at which authentication fails.

![Invalid-OTP event in Keycloak](screenshots/07-invalid-otp-event.png)

## 7. Keycloak Log File

The Keycloak application log was stored in the project directory:

`keycloak-logs/keycloak.log`

A rotated log file was also present:

`keycloak-logs/keycloak.log.1`

The application log contains timestamped, structured key-value information within plain-text log messages. It is not a JSON log file.

The log includes the event type, realm information, authentication metadata and error details where those fields are available.

![Keycloak application log file](screenshots/08-keycloak-log-file.png)

## 8. Wazuh Agent Log Collection

### 8.1 Configuring the agent

The Kali Wazuh agent was configured to monitor the Keycloak application log through the `localfile` section of:

`/var/ossec/etc/ossec.conf`

The project-specific configuration was:

```xml
<!-- Project 13: Keycloak authentication monitoring -->
<localfile>
    <log_format>syslog</log_format>
    <location>/home/phoenix_xxx/soc-analyst-portfolio/13-mfa-authentication-monitoring/keycloak-logs/keycloak.log</location>
</localfile>
```

The `<location>` element identifies the file that the agent should monitor.

The `syslog` format allows the agent to collect the timestamped text messages. The custom Keycloak decoder is responsible for recognising the event content and extracting relevant fields.

A backup of the original agent configuration was created before adding the project-specific entry.

The agent configuration was validated, the agent was restarted, and its service status was confirmed as active.

![Wazuh agent log collection configuration](screenshots/09-wazuh-agent-log-collection.png)

### 8.2 Confirming log collection

The Wazuh agent log confirmed that it was analysing the Keycloak log file.

Keycloak events were subsequently observed in the Wazuh manager's archive data. This confirmed that the log collection pipeline was operational.

The end-to-end collection path was:

`Keycloak → keycloak.log → Kali Wazuh agent → Ubuntu Wazuh manager`

## 9. Custom Wazuh Decoders

### 9.1 What is a decoder?

A Wazuh decoder analyses a raw log message and extracts useful fields from it.

For example, a raw Keycloak log entry may contain:

- The event type.
- The source IP address.
- The username.
- The authentication error.
- Other authentication metadata.

A decoder helps Wazuh identify and extract these fields so that rules can evaluate them.

The custom decoders in this project are written in **XML**, using Wazuh's decoder configuration syntax. They are not Bash scripts.

### 9.2 Decoder configuration

The custom decoder configuration was added to:

`/var/ossec/etc/decoders/local_decoder.xml`

The relevant configuration was:

```xml
<!-- Project 13: Keycloak authentication events -->
<decoder name="keycloak-auth">
    <prematch>org.keycloak.events</prematch>
</decoder>

<decoder name="keycloak-login-success">
    <parent>keycloak-auth</parent>
    <prematch>type="LOGIN",</prematch>
    <regex type="pcre2">ipAddress="([^"]+)".*username="([^"]+)"</regex>
    <order>srcip,user</order>
</decoder>

<decoder name="keycloak-login-failure">
    <parent>keycloak-auth</parent>
    <prematch>type="LOGIN_ERROR"</prematch>
    <regex type="pcre2">ipAddress="([^"]+)".*error="([^"]+)"</regex>
    <order>srcip,extra_data</order>
</decoder>
```

### 9.3 Understanding the decoder elements

| Element | Purpose |
|---|---|
| `<decoder>` | Defines a decoder. |
| `name` | Gives the decoder a name. |
| `<prematch>` | Checks whether the log contains a preliminary identifying pattern. |
| `<parent>` | Associates a child decoder with a parent decoder. |
| `<regex>` | Extracts fields using a regular expression. |
| `type="pcre2"` | Specifies the PCRE2 regular-expression engine. |
| `<order>` | Assigns extracted capture groups to Wazuh fields. |

The parent decoder identifies Keycloak event messages using `org.keycloak.events`.

The successful-login child decoder looks for `type="LOGIN",` and extracts the source IP and username.

The failed-login child decoder looks for `type="LOGIN_ERROR"` and extracts the source IP and error value.

### 9.4 Understanding the regular expression

The successful-login decoder uses:

```regex
ipAddress="([^"]+)".*username="([^"]+)"
```

The failed-login decoder uses:

```regex
ipAddress="([^"]+)".*error="([^"]+)"
```

The expression `([^"]+)` captures one or more characters that are not quotation marks.

The `.*` portion matches intervening content between the fields.

The capture groups are assigned to Wazuh fields through the `<order>` element.

For example:

```xml
<order>srcip,user</order>
```

assigns the first capture group to `srcip` and the second to `user`.

### 9.5 Decoder validation

The analysis configuration was checked using:

```bash
sudo /var/ossec/bin/wazuh-analysisd -t
```

This checks the Wazuh analysis configuration for errors. It does not, by itself, prove that every possible Keycloak event will match the decoder. Actual event collection and dashboard detections were also used as evidence.

![Custom Keycloak decoder configuration](screenshots/14-keycloak-custom-decoder.png)

## 10. Custom Wazuh Detection Rules

### 10.1 What is a Wazuh rule?

A Wazuh rule evaluates an event and determines whether it matches a detection condition.

A decoder extracts fields from a log. A rule uses the available event information to decide whether an alert should be generated.

The custom rules in this project are written in **XML**, not Bash. They use Wazuh-specific rule elements and, where necessary, regular expressions.

The rules were added to:

`/var/ossec/etc/rules/local_rules.xml`

They were grouped under the Keycloak authentication category.

### 10.2 Rule 100701 — Successful login

```xml
<rule id="100701" level="3">
    <decoded_as>keycloak-auth</decoded_as>
    <match>type="LOGIN",</match>
    <description>Keycloak successful login observed</description>
    <group>authentication_success,</group>
</rule>
```

This rule identifies a successful Keycloak login event.

| Property | Value |
|---|---|
| Rule ID | `100701` |
| Level | `3` |
| Decoder requirement | `keycloak-auth` |
| Event pattern | `type="LOGIN",` |
| Classification | `authentication_success` |

The rule provides visibility into successful authentication activity.

### 10.3 Rule 100702 — Failed login

```xml
<rule id="100702" level="7">
    <decoded_as>keycloak-auth</decoded_as>
    <match>invalid_user_credentials</match>
    <description>Keycloak login failed due to invalid credentials</description>
    <group>authentication_failed,</group>
</rule>
```

This rule identifies authentication failures containing the `invalid_user_credentials` error value.

| Property | Value |
|---|---|
| Rule ID | `100702` |
| Level | `7` |
| Decoder requirement | `keycloak-auth` |
| Match | `invalid_user_credentials` |
| Classification | `authentication_failed` |

This provides visibility into failed authentication attempts, which can be relevant when investigating password guessing, credential misuse or other suspicious login activity.

A single failed login does not establish that an attack is taking place. Analysts should consider frequency, account context, source information and surrounding activity.

### 10.4 Rule 100703 — Possible failed OTP authentication

```xml
<rule id="100703" level="10">
    <if_sid>100702</if_sid>
    <regex type="pcre2">auth_type="code".*selected_credential_id="[^"]+"</regex>
    <description>Possible failed OTP authentication detected</description>
    <group>authentication_failed,mfa_failure,</group>
</rule>
```

This rule is a child of rule `100702`.

It first requires the event to match the failed-login rule. It then checks for the additional pattern:

- `auth_type="code"`
- A populated `selected_credential_id` field.

The pattern was developed from the controlled Keycloak tests in this lab. The observed invalid-OTP event contained these fields, while the observed incorrect-password event did not.

The rule is deliberately described as **Possible failed OTP authentication detected** rather than a definitive MFA failure. The field pattern is an indicator observed in this lab, not a universal authentication standard.

| Property | Value |
|---|---|
| Rule ID | `100703` |
| Level | `10` |
| Parent rule | `100702` |
| Additional condition | PCRE2 expression |
| Classification | `authentication_failed`, `mfa_failure` |

### 10.5 Understanding important rule elements

| Element | Meaning |
|---|---|
| `<rule id>` | Unique identifier for the custom rule. |
| `level` | Wazuh alert severity level. |
| `<decoded_as>` | Requires an event to be associated with the specified decoder. |
| `<match>` | Checks for a matching text pattern. |
| `<if_sid>` | Makes the rule depend on another rule matching first. |
| `<regex>` | Applies a regular expression to the event. |
| `<description>` | Provides the human-readable alert description. |
| `<group>` | Classifies the alert for filtering and organisation. |

The rule levels are Wazuh severity values. A higher level indicates a more significant alert classification, but the level does not independently prove malicious activity.

### 10.6 Understanding the rule hierarchy

The relationship between the failed-login rule and the possible OTP-failure rule is:

```text
Keycloak authentication event
          |
          v
     Rule 100702
   Failed credentials?
          |
          +------ No ------> No failed-login alert from this rule
          |
         Yes
          |
          v
     Rule 100703
  OTP-like field pattern?
          |
          +------ Yes -----> Possible failed OTP alert
          |
          +------ No ------> General failed-login alert
```

Rule `100703` depends on `100702` through `<if_sid>`. This makes the more specific detection conditional on the event first matching the general failed-login rule.

### 10.7 Custom rules screenshot

The complete Project 13 rule group should be visible in the following screenshot once Evidence 15 has been captured.

![Custom Keycloak Wazuh detection rules](screenshots/15-keycloak-custom-rules.png)

## 11. Detection Verification

### 11.1 Configuration validation

The Wazuh analysis configuration was validated using:

```bash
sudo /var/ossec/bin/wazuh-analysisd -t
```

The validation completed without configuration errors.

The Wazuh manager was restarted after the custom rule changes, and its service status was confirmed as active.

Configuration validation confirms that the analysis configuration can be loaded. Actual detection was verified separately through controlled authentication events and the Wazuh dashboard.

### 11.2 Successful login detection

A successful Keycloak login was observed in Wazuh.

The event was associated with custom rule `100701`.

![Wazuh successful login detection](screenshots/11-wazuh-successful-login-detection.png)

### 11.3 Invalid credentials detection

An incorrect-password authentication attempt generated a Keycloak `LOGIN_ERROR` event.

The failed authentication was detected by custom rule `100702`.

![Wazuh invalid credentials detection](screenshots/12-wazuh-invalid-credentials-detection.png)

### 11.4 Possible OTP failure detection

A controlled invalid-OTP attempt generated an event that matched the more specific detection condition.

The Wazuh dashboard confirmed the following:

| Field | Observed value |
|---|---|
| Rule ID | `100703` |
| Rule level | `10` |
| Description | Possible failed OTP authentication detected |
| Agent ID | `001` |
| Agent name | `PH03N1X-Kali` |
| Decoder | `keycloak-auth` |
| Error value | `invalid_user_credentials` |
| Source IP recorded by Keycloak | `172.17.0.1` |

The alert included the event fields used by the custom rule, including `auth_type="code"` and `selected_credential_id`.

This confirmed that the custom rule fired on the controlled invalid-OTP event.

![Wazuh possible OTP failure detection](screenshots/13-wazuh-possible-otp-failure-detection.png)

## 12. Investigation and Security Interpretation

Authentication monitoring helps a SOC identify activity that may indicate account compromise or attempts to gain unauthorised access.

The events in this lab demonstrate three different monitoring outcomes:

| Activity | Keycloak event | Wazuh detection |
|---|---|---|
| Successful authentication | `LOGIN` | Rule `100701` |
| Incorrect password | `LOGIN_ERROR` | Rule `100702` |
| Invalid OTP test pattern | `LOGIN_ERROR` | Rule `100703` |

### 12.1 What an analyst should investigate

When a failed authentication alert occurs, an analyst should consider:

1. Which account was targeted?
2. Was the attempt isolated or part of repeated failures?
3. Are multiple accounts being targeted?
4. Is the source address expected?
5. Was there a successful login before or after the failure?
6. Were there password-reset, account-change or MFA-related events?
7. Does the activity correspond to an authorised user action or an unexpected authentication pattern?

A failed login is not automatically a brute-force attack. Repeated failures, unusual account targeting, unexpected source information and subsequent successful authentication may increase the significance of an event.

For this project, the invalid-OTP rule is a lab-specific detection. In a production environment, the detection should be tested against the organisation's Keycloak version, authentication flows and actual event-field behaviour before being used as a definitive MFA-failure indicator.

## 13. MITRE ATT&CK Relevance

The project has investigative relevance to the following MITRE ATT&CK techniques:

| Technique | Name | Relevance |
|---|---|---|
| T1110 | Brute Force | Repeated authentication failures may be relevant to brute-force activity. |
| T1078 | Valid Accounts | Successful authentication using a legitimate account can be relevant when investigating account misuse. |
| T1556 | Modify Authentication Process | Relevant to investigations involving changes to authentication mechanisms or MFA configuration. |

These are investigative mappings, not proof that the controlled lab activity was an attack.

The project primarily demonstrates authentication monitoring and detection engineering. It does not demonstrate a successful account compromise or an actual brute-force campaign.

## 14. Limitations and Potential Improvements

### 14.1 Limitations

- The lab used one primary test account.
- The tests were controlled and performed locally.
- The observed Docker bridge address is not the actual end-user address.
- The possible OTP-failure rule relies on fields observed in the tested Keycloak event pattern.
- The project does not demonstrate a production-scale authentication environment.
- The project does not establish that every failed login is malicious.
- The test environment used Keycloak development mode.

### 14.2 Potential improvements

The lab could be extended with:

- Additional Keycloak authentication scenarios and account configurations.
- Testing across different Keycloak versions and authentication flows.
- Frequency-based detections for repeated authentication failures.
- Correlation between failed logins and subsequent successful logins.
- Improved source-address visibility through correctly configured trusted proxy settings.
- Monitoring for MFA enrolment, removal and credential changes.
- Alert severity tuning based on the organisation's authentication baseline.
- Testing against benign activity to identify and reduce false positives.
- Production-grade Keycloak deployment and security hardening.

## 15. Security and Operational Considerations

This lab used a local Keycloak development deployment. Development mode is suitable for a controlled learning environment, not a production identity service.

For production deployment:

- Use an appropriately secured production configuration.
- Protect administrative credentials and secrets.
- Use TLS for authentication services.
- Restrict administrative access.
- Apply suitable network controls.
- Protect authentication logs from unauthorised modification.
- Establish log retention and access-control policies.
- Monitor changes to MFA credentials and authentication policies.
- Rotate credentials that have been exposed.

Temporary lab credentials should not be reused in production.

## 16. Evidence Directory

The screenshots document the configuration, event generation, log collection and detection stages.

| Evidence | Screenshot | Purpose |
|---|---|---|
| 01 | `01-keycloak-realm.png` | Keycloak test realm |
| 02 | `02-user-otp-enrollment.png` | Test account OTP enrolment |
| 03 | `03-conditional-mfa-flow.png` | Conditional MFA flow |
| 04 | `04-keycloak-event-configuration.png` | Keycloak event logging |
| 05 | `05-successful-login-keycloak.png` | Successful login event |
| 06 | `06-incorrect-password-event.png` | Incorrect-password event |
| 07 | `07-invalid-otp-event.png` | Invalid-OTP event |
| 08 | `08-keycloak-log-file.png` | Keycloak application log |
| 09 | `09-wazuh-agent-log-collection.png` | Wazuh agent log collection |
| 10 | Intentionally omitted | Not required for this project |
| 11 | `11-wazuh-successful-login-detection.png` | Successful-login alert |
| 12 | `12-wazuh-invalid-credentials-detection.png` | Failed-login alert |
| 13 | `13-wazuh-possible-otp-failure-detection.png` | Possible OTP-failure alert |
| 14 | `14-keycloak-custom-decoder.png` | Custom decoder configuration |
| 15 | `15-keycloak-custom-rules.png` | Custom Wazuh detection rules |

The evidence images are stored in the `screenshots/` directory and are embedded throughout this README so that readers can view the relevant evidence alongside each explanation.

## 17. Skills Demonstrated

This project demonstrates practical experience with:

- Identity and Access Management concepts.
- Multi-factor authentication and TOTP.
- Keycloak realm and authentication-flow configuration.
- Authentication-event monitoring.
- Linux log-file management.
- Docker-based service deployment.
- Wazuh agent log collection.
- Wazuh custom decoder configuration.
- Wazuh XML detection-rule development.
- PCRE2 regular expressions.
- SIEM alert verification.
- Authentication-event investigation.
- Evidence collection and technical documentation.
- Security monitoring and detection engineering.

## 18. Conclusion

This project demonstrated how authentication events from an identity provider can be collected, analysed and converted into security alerts using Wazuh.

A local Keycloak environment was configured with a dedicated realm and an OTP-enrolled test user. Successful login, incorrect-password and invalid-OTP scenarios were generated. The resulting application logs were collected by the Kali Wazuh agent and forwarded to the Ubuntu Wazuh manager.

Custom decoders were configured to identify Keycloak authentication events, while custom rules detected successful logins, failed credentials and a possible failed OTP authentication pattern.

The successful dashboard detections confirmed that the end-to-end monitoring pipeline was working for the tested scenarios.

The main outcome is practical experience with identity-event monitoring, SIEM log collection, custom detection logic and authentication investigation—skills relevant to SOC analyst responsibilities.
