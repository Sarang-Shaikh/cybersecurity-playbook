# 1. Security Requirements Catalogue

> 48 security requirements a product team can lift into a specification. Each has a measure, so it can be tested. Values are sensible starting points, to be set against your own risk and standards.

## How to use

1. Mark each requirement In, Out or Later for your product.
2. Replace the example value with your own.
3. Give every In row an owner and an acceptance test.

## Identity and authentication

| ID | Requirement | Measure |
|---|---|---|
| AU-1 | Multi-factor authentication for all staff and admin access | 100% of accounts |
| AU-2 | Multi-factor available to every customer, required for high-risk actions | Enforced on payment, payout and profile change |
| AU-3 | Phishing-resistant sign-in supported | Passkeys or hardware keys available |
| AU-4 | Passwords checked against known-breached lists, minimum 12 characters | On set and on change |
| AU-5 | Lockout or throttling after failed attempts | 5 attempts, then increasing delay |
| AU-6 | Session timeout | 15 minutes idle for admin, 30 days for low-risk customer sessions |
| AU-7 | Sessions revoked on password change and on sign-out | Within 1 minute |
| AU-8 | No shared accounts | 0 |

## Authorisation

| ID | Requirement | Measure |
|---|---|---|
| AZ-1 | Deny by default | New endpoints are inaccessible until a role is granted |
| AZ-2 | Every request checked server-side for the user's right to that record | 100% of endpoints, tested |
| AZ-3 | Roles defined by job, least privilege | Role matrix approved |
| AZ-4 | Admin actions need a separate elevated role | No standing admin on daily accounts |
| AZ-5 | Access reviewed | Quarterly, removals within 5 days |
| AZ-6 | Leavers removed | Within 24 hours |
| AZ-7 | High-impact actions need a second approver | Refunds over a limit, bulk exports, role changes |

## Data protection

| ID | Requirement | Measure |
|---|---|---|
| DP-1 | Data classified | Public, internal, confidential, restricted |
| DP-2 | Encrypted in transit | TLS 1.2 or higher on every connection |
| DP-3 | Encrypted at rest | All stores holding confidential or restricted data |
| DP-4 | Keys managed in a key service, rotated | Annually, and on suspicion |
| DP-5 | Secrets never in code or chat | Scanning on every commit |
| DP-6 | Sensitive fields masked in screens and logs | Card, account and identity numbers |
| DP-7 | Retention defined per data type | Deleted automatically at end of period |
| DP-8 | Production data not used in test without masking | 0 exceptions |
| DP-9 | Backups encrypted and restore-tested | Quarterly restore test |

## Application security

| ID | Requirement | Measure |
|---|---|---|
| AP-1 | All input validated server-side | Allow-lists where possible |
| AP-2 | Parameterised queries only | 0 string-built queries |
| AP-3 | Output encoded for its context | Automated scanning passes |
| AP-4 | Dependencies inventoried and scanned | Critical fixes within 48 hours |
| AP-5 | Code review before merge | 100% of changes |
| AP-6 | Security tests in the pipeline | Static, dependency and secret scans block release on critical findings |
| AP-7 | Penetration test | Before launch, then annually and after major change |
| AP-8 | Errors reveal nothing internal | Generic message to the user, detail to logs |
| AP-9 | Rate limits on all public endpoints | Defined per endpoint |

## Logging and monitoring

| ID | Requirement | Measure |
|---|---|---|
| LG-1 | Security events logged: sign-in, failure, privilege change, data export | 100% |
| LG-2 | Logs are tamper-evident and centralised | Write-once store |
| LG-3 | Log retention | 12 months, 3 months immediately searchable |
| LG-4 | Alerts on defined patterns | Reviewed within 15 minutes in business hours |
| LG-5 | Clocks synchronised | All systems |
| LG-6 | No secrets or full personal identifiers in logs | Scanned |

## Infrastructure and operations

| ID | Requirement | Measure |
|---|---|---|
| IN-1 | Patching | Critical within 48 hours, others within 14 days |
| IN-2 | Hardened baseline images | Built from code, rebuilt monthly |
| IN-3 | Network segmented, admin interfaces not public | Verified by scan |
| IN-4 | Infrastructure changes through reviewed code | 0 manual production changes |
| IN-5 | Recovery objectives defined and tested | Recovery time 4 hours, data loss under 1 hour, tested twice a year |

## Third parties and people

| ID | Requirement | Measure |
|---|---|---|
| TP-1 | Suppliers assessed before use | Security questionnaire or certification on file |
| TP-2 | Data processing agreements in place | 100% of suppliers handling personal data |
| TP-3 | Security awareness training | On joining, then annually |
| TP-4 | Incident response plan exercised | Twice a year |

## Traceability

| Requirement group | ISO 27001 theme | SOC 2 criteria | Essential Eight |
|---|---|---|---|
| Identity and authentication | Technological | Security | Multi-factor authentication |
| Authorisation | Organisational, technological | Security, confidentiality | Restrict administrative privileges |
| Data protection | Technological | Confidentiality, privacy | Regular backups |
| Application security | Technological | Security, processing integrity | Patch applications |
| Logging and monitoring | Technological | Security, availability | Not directly covered |
| Infrastructure | Technological, physical | Availability | Patch operating systems, application control |
| Third parties and people | Organisational, people | Security | Not directly covered |
