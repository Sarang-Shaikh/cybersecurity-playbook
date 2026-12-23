# Glossary

60 terms used in this playbook, in plain language. Each links to the chapter where it matters most. Measures and examples in the chapters are illustrative.

| Term | Meaning | Read more |
|---|---|---|
| Acceptance test | A check that shows a requirement has been met, written before the work starts | [Chapter 3](03-owasp-top-10-for-product-teams.md) |
| Access review | A regular check that each person still needs the access they hold | [Chapter 1](01-security-requirements-catalogue.md) |
| Agent | An AI system that can take actions through tools, not only produce text | [Chapter 6](06-ai-and-llm-security.md) |
| Annex A | The list of 93 reference controls in ISO/IEC 27001:2022, grouped into 4 themes | [Chapter 4](04-iso-27001-soc-2-essential-eight.md) |
| Application control | Allowing only approved software to run. Strategy 1 of the Essential Eight | [Chapter 4](04-iso-27001-soc-2-essential-eight.md) |
| Audit log | A record of who did what and when, kept so actions can be traced later | [Chapter 2](02-threat-modelling.md) |
| Authentication | Proving who a user or system is | [Chapter 1](01-security-requirements-catalogue.md) |
| Authorisation | Deciding what an authenticated user or system is allowed to do | [Chapter 1](01-security-requirements-catalogue.md) |
| Blameless review | A review that asks how the system allowed a failure, not who caused it | [Chapter 5](05-incident-response.md) |
| Broken access control | A flaw that lets users reach data or actions that are not theirs. A01 in the OWASP Top 10:2025 | [Chapter 3](03-owasp-top-10-for-product-teams.md) |
| Containment | Stopping an incident from getting worse, before the cause is investigated | [Chapter 5](05-incident-response.md) |
| Control | A safeguard that reduces a risk, such as a process, a setting or a technical check | [Chapter 4](04-iso-27001-soc-2-essential-eight.md) |
| Data classification | Labelling data by sensitivity so each level gets the right protection | [Chapter 1](01-security-requirements-catalogue.md) |
| Data flow diagram | A drawing of how data moves between users, systems and data stores | [Chapter 2](02-threat-modelling.md) |
| Deny by default | Access is refused unless it has been explicitly granted | [Chapter 1](01-security-requirements-catalogue.md) |
| Dependency | Third-party code that a product relies on, such as a library or package | [Chapter 3](03-owasp-top-10-for-product-teams.md) |
| Encryption at rest | Protecting stored data so it cannot be read without the key | [Chapter 1](01-security-requirements-catalogue.md) |
| Encryption in transit | Protecting data while it moves between systems so it cannot be read or changed on the way | [Chapter 1](01-security-requirements-catalogue.md) |
| Eradication | Removing the cause of an incident, such as a flaw or a stolen credential | [Chapter 5](05-incident-response.md) |
| Essential Eight | 8 mitigation strategies published by the Australian Signals Directorate | [Chapter 4](04-iso-27001-soc-2-essential-eight.md) |
| Evidence | Records that show a control is operating, such as logs, tickets and test results | [Chapter 4](04-iso-27001-soc-2-essential-eight.md) |
| Excessive agency | An AI agent having more permissions than its task needs. LLM06 in the OWASP list for LLM applications | [Chapter 6](06-ai-and-llm-security.md) |
| Human gate | A step where a person must approve before an AI system acts | [Chapter 6](06-ai-and-llm-security.md) |
| Idempotency key | An id that makes a repeated request take effect only once | [Chapter 2](02-threat-modelling.md) |
| Incident lead | The person who runs the response, makes the decisions and keeps the timeline | [Chapter 5](05-incident-response.md) |
| Indirect prompt injection | Hostile instructions hidden in content a model reads, such as an email, document or web page | [Chapter 6](06-ai-and-llm-security.md) |
| Injection | An attack where input is run as a command. A05 in the OWASP Top 10:2025 | [Chapter 3](03-owasp-top-10-for-product-teams.md) |
| ISO/IEC 27001 | The international standard for an information security management system | [Chapter 4](04-iso-27001-soc-2-essential-eight.md) |
| Least privilege | Giving each person, system or agent only the access the job needs | [Chapter 1](01-security-requirements-catalogue.md) |
| LLM | Large language model. An AI model that reads and writes text | [Chapter 6](06-ai-and-llm-security.md) |
| Maturity level | A rating from 0 to 3 of how fully the Essential Eight strategies are in place | [Chapter 4](04-iso-27001-soc-2-essential-eight.md) |
| Multi-factor authentication | Sign-in that needs 2 or more different kinds of proof, such as a password and a device | [Chapter 1](01-security-requirements-catalogue.md) |
| Mutual TLS | TLS where both sides present a certificate, so each proves its identity to the other | [Chapter 2](02-threat-modelling.md) |
| OWASP Top 10 | An awareness list of the 10 most significant web application security risks | [Chapter 3](03-owasp-top-10-for-product-teams.md) |
| Parameterised query | A database query that keeps user input separate from the command, which prevents injection | [Chapter 1](01-security-requirements-catalogue.md) |
| Passkey | A sign-in credential held on a device that replaces a password and resists phishing | [Chapter 1](01-security-requirements-catalogue.md) |
| Patching | Applying updates that fix known weaknesses in software | [Chapter 4](04-iso-27001-soc-2-essential-eight.md) |
| Penetration test | An authorised test where specialists try to break into a system to find weaknesses | [Chapter 1](01-security-requirements-catalogue.md) |
| Phishing | Tricking a person into giving up credentials or access, usually through a fake message or site | [Chapter 1](01-security-requirements-catalogue.md) |
| Post-incident review | A written review of what happened, why, and which actions will stop it recurring | [Chapter 5](05-incident-response.md) |
| Prompt injection | Text that persuades a model to ignore its instructions. LLM01 in the OWASP list for LLM applications | [Chapter 6](06-ai-and-llm-security.md) |
| Rate limit | A cap on how many requests a caller can make in a period | [Chapter 1](01-security-requirements-catalogue.md) |
| Recovery objectives | Targets for how fast a service is restored and how much data loss is tolerated | [Chapter 1](01-security-requirements-catalogue.md) |
| Retrieval | Fetching documents for a model to use when it answers | [Chapter 6](06-ai-and-llm-security.md) |
| Risk score | Likelihood multiplied by impact, used to rank threats | [Chapter 2](02-threat-modelling.md) |
| Root cause | The underlying condition that allowed an incident to happen | [Chapter 5](05-incident-response.md) |
| Runbook | Written steps for handling a known situation | [Chapter 5](05-incident-response.md) |
| Secret | A credential a system uses, such as a password, key or token | [Chapter 1](01-security-requirements-catalogue.md) |
| Severity | A level from SEV 1 to SEV 4 that sets how fast and how widely an incident is handled | [Chapter 5](05-incident-response.md) |
| SOC 2 | An attestation report by an independent auditor on an organisation's controls | [Chapter 4](04-iso-27001-soc-2-essential-eight.md) |
| Statement of Applicability | The ISO 27001 document that lists each control as in or out, with a reason | [Chapter 4](04-iso-27001-soc-2-essential-eight.md) |
| STRIDE | A threat checklist: spoofing, tampering, repudiation, information disclosure, denial of service and elevation of privilege | [Chapter 2](02-threat-modelling.md) |
| Supply chain | The dependencies, build tools and suppliers a product relies on | [Chapter 3](03-owasp-top-10-for-product-teams.md) |
| System prompt | The instructions an operator gives a model before any user input | [Chapter 6](06-ai-and-llm-security.md) |
| Threat model | A structured review of what could go wrong with a design and what to do about it | [Chapter 2](02-threat-modelling.md) |
| TLS | Transport Layer Security. The standard protocol for encrypting data in transit | [Chapter 1](01-security-requirements-catalogue.md) |
| Trust boundary | A point where data crosses from one level of trust to another | [Chapter 2](02-threat-modelling.md) |
| Trust services criteria | The 5 SOC 2 categories: security, availability, processing integrity, confidentiality and privacy | [Chapter 4](04-iso-27001-soc-2-essential-eight.md) |
| Type 1 and Type 2 reports | SOC 2 report types. Type 1 covers control design at a point in time. Type 2 covers operation over a period | [Chapter 4](04-iso-27001-soc-2-essential-eight.md) |
| Webhook | A call one system makes to another when an event happens | [Chapter 2](02-threat-modelling.md) |

Frameworks are revised. Work from the official current text when it matters.

Missing a term? Open an issue using the guidance in [CONTRIBUTING.md](CONTRIBUTING.md).
