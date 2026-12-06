# 2. Threat Modelling

> A structured way to ask what could go wrong before it does. 90 minutes with the right 5 people finds more than a week of scanning. Worked example: a loyalty platform with a WhatsApp channel (illustrative).

## 1. The 4 questions

| # | Question | Output |
|---|---|---|
| 1 | What are we building? | Data flow diagram |
| 2 | What can go wrong? | Threat list |
| 3 | What are we going to do about it? | Controls, each with an owner |
| 4 | Did we do a good job? | Review and test |

## 2. Draw the system

```mermaid
flowchart LR
  M([Member]) -- messages --> WA[WhatsApp platform]
  WA -- webhook --> API[Loyalty API]
  POS[Point of sale] -- transactions --> API
  API --> RULES[Rules engine]
  RULES --> LEDGER[(Points ledger)]
  API --> PROFILE[(Member profiles)]
  ADMIN([Back-office user]) --> BO[Admin console]
  BO --> LEDGER
  API -- events --> COMMS[Messaging service]
  COMMS --> WA
```

Mark every point where data crosses from one level of trust to another. Those boundaries are where threats concentrate.

| Boundary | From | To |
|---|---|---|
| B1 | Internet, WhatsApp | Loyalty API |
| B2 | Store network, point of sale | Loyalty API |
| B3 | Staff device | Admin console |
| B4 | Application | Data stores |

## 3. STRIDE

| Letter | Threat | Violates | Ask |
|---|---|---|---|
| S | Spoofing | Authentication | Can someone pretend to be another user or system? |
| T | Tampering | Integrity | Can data be changed in transit or at rest? |
| R | Repudiation | Accountability | Can someone deny an action because there is no record? |
| I | Information disclosure | Confidentiality | Can someone see data they should not? |
| D | Denial of service | Availability | Can someone make it unavailable? |
| E | Elevation of privilege | Authorisation | Can someone gain rights they were not given? |

## 4. Threat list, worked

Risk = likelihood x impact, each 1 to 5.

| ID | Boundary | STRIDE | Threat | L | I | Risk | Control | Owner |
|---|---|---|---|---|---|---|---|---|
| T-01 | B1 | S | Forged webhook posts fake inbound messages | 3 | 4 | 12 | Verify the platform signature on every call | Engineering lead |
| T-02 | B1 | T | Replayed webhook duplicates an earn | 3 | 3 | 9 | Idempotency key, reject repeats | Engineering lead |
| T-03 | B2 | S | Fake point-of-sale client posts transactions | 2 | 5 | 10 | Mutual TLS, per-store credentials | Platform lead |
| T-04 | B2 | T | Staff scan their own card on customer sales | 4 | 3 | 12 | Daily earn cap, staff account flag, anomaly report | Product owner |
| T-05 | B3 | E | Support agent grants themselves points | 3 | 4 | 12 | Second approver on adjustments, monthly review | Operations lead |
| T-06 | B3 | R | Manual adjustment with no record of who or why | 2 | 4 | 8 | Mandatory reason, immutable audit log | Engineering lead |
| T-07 | B4 | I | Member A reads member B's balance by changing an id | 3 | 4 | 12 | Server-side ownership check on every request | Engineering lead |
| T-08 | B1 | I | Account takeover through a swapped phone number | 2 | 4 | 8 | One-time code on redemption, alert on device change | Product owner |
| T-09 | B1 | D | Message flood exhausts the API | 3 | 3 | 9 | Rate limits per sender, queue with back-pressure | Platform lead |
| T-10 | B4 | T | Balance edited directly in the database | 1 | 5 | 5 | Append-only ledger, no update rights, daily integrity check | Platform lead |
| T-11 | B1 | E | Message text instructs an AI assistant to issue points | 3 | 4 | 12 | Treat message content as data, no write tools from chat | Product owner |

## 5. Decide

| Risk score | Action |
|---|---|
| 15 to 25 | Must be mitigated before launch |
| 8 to 12 | Mitigate, or accept in writing with an owner and a review date |
| 1 to 6 | Accept and monitor |

| Response | Meaning | Example |
|---|---|---|
| Mitigate | Add a control | Signature check on webhooks |
| Eliminate | Remove the feature or data | Do not store the date of birth |
| Transfer | Shift to a party better placed | Use a payment provider for card data |
| Accept | Live with it, knowingly | Low-value enumeration of public content |

## 6. Running the session

| Minutes | Activity |
|---|---|
| 0 to 15 | Walk the diagram, agree boundaries |
| 15 to 60 | STRIDE at each boundary, write threats without debating fixes |
| 60 to 80 | Score and choose responses |
| 80 to 90 | Owners and dates |

Attendees: product owner, business analyst, engineering lead, someone from security, someone who runs the system in production.

## 7. When to repeat

- [x] New feature that adds a boundary or a data type
- [x] New third party in the data flow
- [x] After an incident
- [x] At least once a year

## 8. From threat to requirement

| Threat | Becomes |
|---|---|
| T-01 | AP: every inbound webhook is rejected unless its signature verifies |
| T-05 | AZ-7: adjustments above a limit need a second approver |
| T-07 | AZ-2: every request is checked for the caller's right to that record |
| T-10 | Ledger is append-only and the application account has no update permission |

Requirement IDs refer to the [security requirements catalogue](01-security-requirements-catalogue.md).
