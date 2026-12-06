# 3. OWASP Top 10 for Product Teams

> The OWASP Top 10:2025, translated into what a product manager or business analyst should ask for. The list is an awareness document and a starting point, not a compliance standard. Check owasp.org for the current text.

## 1. The 2025 list in plain language

| # | Category | Plain meaning | Everyday example |
|---|---|---|---|
| A01 | Broken Access Control | Users can reach data or actions that are not theirs | Changing an id in the address bar shows another customer's order |
| A02 | Security Misconfiguration | Systems left in an unsafe default or inconsistent state | An admin console open to the internet with a default password |
| A03 | Software Supply Chain Failures | A weakness arrives through a dependency, build tool or supplier | A compromised package pulled in by an automatic update |
| A04 | Cryptographic Failures | Data is not protected, or protected badly | Passwords stored with a weak hash |
| A05 | Injection | Input is run as a command | A search box that lets someone query the whole database |
| A06 | Insecure Design | The flaw is in the idea, not the code | A password reset that only asks for a date of birth |
| A07 | Authentication Failures | Weaknesses in proving who someone is | No limit on password guesses |
| A08 | Software or Data Integrity Failures | Code or data is trusted without checking it is genuine | An update applied without verifying its signature |
| A09 | Security Logging and Alerting Failures | Attacks happen and nobody is told | 1,000 failed sign-ins raise no alert |
| A10 | Mishandling of Exceptional Conditions | Errors and edge cases leave the system open or leak detail | A failed permission check that falls through to allow |

## 2. What to ask for

| # | Requirement to write | Acceptance test |
|---|---|---|
| A01 | Every request is checked server-side against the caller's right to that specific record | Automated test: user A requests user B's record and is refused, for every endpoint |
| A02 | Environments are built from reviewed configuration, with no default credentials and no unused services | Configuration scan passes. Difference between environments is zero |
| A03 | Every dependency is inventoried, pinned and scanned, and builds are reproducible | Inventory generated on each build. Critical findings block release |
| A04 | Sensitive data is encrypted in transit and at rest with current algorithms, and keys are managed centrally | Scan shows no weak protocols. Key rotation evidenced |
| A05 | All database access uses parameterised queries, and all input is validated server-side | Static analysis passes. Injection test suite passes |
| A06 | Each new feature has a threat model before build | Threat model linked to the feature, with controls traced to stories |
| A07 | Multi-factor is available, guesses are throttled, sessions end on sign-out | Test: 6th failed attempt is delayed. Session token is invalid after sign-out |
| A08 | Releases and updates are signed and verified, and the pipeline is access-controlled | Unsigned artefact is rejected by the deployment step |
| A09 | Security events are logged centrally and alerts reach a person | Test event produces an alert within 15 minutes |
| A10 | Failures default to deny, and errors shown to users carry no internal detail | Fault-injection test: every failed check results in refusal |

## 3. Questions for sprint review

| # | Ask the team |
|---|---|
| A01 | Show me the test where one customer tries to read another's data |
| A02 | How do we know production matches what is in the repository? |
| A03 | How many dependencies do we have, and which were updated this sprint? |
| A04 | Where are the keys, and who can read them? |
| A05 | Is there any place we build a query from text? |
| A06 | Which threats did we find for this feature, and where are the controls? |
| A07 | What happens on the 100th wrong password? |
| A08 | Could someone push to production without review? |
| A09 | If this were attacked tonight, who would know and when? |
| A10 | What does the user see when this call fails, and what does the system do? |

## 4. Mapping to the requirements catalogue

| OWASP | Catalogue IDs |
|---|---|
| A01 | AZ-1, AZ-2, AZ-3, AZ-7 |
| A02 | IN-2, IN-3, IN-4 |
| A03 | AP-4, AP-6, TP-1 |
| A04 | DP-2, DP-3, DP-4, DP-5 |
| A05 | AP-1, AP-2, AP-3 |
| A06 | Threat modelling, chapter 2 |
| A07 | AU-1 to AU-7 |
| A08 | AP-5, AP-6, IN-4 |
| A09 | LG-1 to LG-6 |
| A10 | AP-8, AZ-1 |

IDs refer to the [security requirements catalogue](01-security-requirements-catalogue.md).

## 5. Definition of done, security

- [x] Access control test exists for every new endpoint
- [x] No new critical or high dependency findings
- [x] No secrets in the change
- [x] Threat model updated if a boundary or data type changed
- [x] Security events for the feature are logged
- [x] Failure paths tested, not only success paths

## 6. Scorecard

Worked example for 1 product.

| # | Status | Evidence | Gap |
|---|---|---|---|
| A01 | Amber | Tests on 34 of 41 endpoints | 7 endpoints untested |
| A02 | Green | Configuration scan weekly | None |
| A03 | Amber | Inventory exists | No release gate yet |
| A04 | Green | TLS 1.2+, keys in key service | None |
| A05 | Green | Static analysis in pipeline | None |
| A06 | Red | No threat models | Start with payments feature |
| A07 | Amber | Multi-factor optional | Not enforced on payout change |
| A08 | Green | Signed releases | None |
| A09 | Amber | Logs centralised | Alerts not routed out of hours |
| A10 | Amber | Generic error pages | No fault-injection tests |
