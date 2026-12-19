# Project 09 – Windows Security Event Log Monitoring

## Overview
This project demonstrates Windows Security Event Log collection, account activity monitoring, and custom detection using Wazuh SIEM.

A Windows 11 endpoint forwards Security events to a Wazuh manager running on Ubuntu 24.04. Custom rules detect account creation, enablement, and password-reset attempts. Built-in Wazuh rules detect account modifications, disablement, and deletion.

## Lab Environment

| Component | Details |
|---|---|
| SIEM | Wazuh 4.14.11 |
| Manager | Ubuntu 24.04 |
| Endpoint | Windows 11 Home |
| Agent ID | 003 |
| Endpoint name | Windows-SOC-Endpoint |
| Endpoint IP | 192.168.56.102 |
| Log source | Windows Security Event Channel |

## Audit Configuration

Enabled Windows audit subcategories for successful and failed events:

- User Account Management
- Security Group Management
- Group Membership
- Other Account Management Events

## Detection Coverage

| Event ID | Activity | Wazuh Rule | Level |
|---|---|---|---|
| 4720 | User account created | 100401 | 10 |
| 4722 | User account enabled | 100402 | 8 |
| 4724 | Password reset attempted | 100403 | 10 |
| 4725 | User account disabled | 60111 | 8 |
| 4726 | User account deleted | 60111 | 8 |
| 4738 | User account changed | 60110 | 8 |

Rules 100401–100403 are custom Project 09 rules. Rules 60110 and 60111 are built-in Wazuh rules.

## Validation

A controlled test was performed using a temporary local account named `SOC-P09-Test`.

Actions tested:

1. Account creation.
2. Account enablement.
3. Password-reset audit event.
4. Account disablement.
5. Account deletion.

Wazuh successfully received and generated alerts for the corresponding Windows Security events.

The observed events identified `gbenu` as the initiating account and `SOC-P09-Test` as the target account.

## Custom Rules

See [`rules/project09_windows_account_rules.xml`](rules/project09_windows_account_rules.xml).

| Rule ID | Description |
|---|---|
| 100401 | Windows user account created |
| 100402 | Windows user account enabled |
| 100403 | Windows account password reset attempted |

## Evidence

The [`evidence/`](evidence/) directory contains the Wazuh Dashboard screenshot showing the account activity alerts.

## MITRE ATT&CK

- T1136.001 – Create Account: Local Account
- T1098 – Account Manipulation
- T1531 – Account Access Removal

## Skills Demonstrated

- Wazuh SIEM administration
- Windows Security Event Log analysis
- Windows audit policy configuration
- Custom Wazuh detection rules
- Account lifecycle monitoring
- Alert investigation and validation

**Status:** Detection validation completed successfully.
