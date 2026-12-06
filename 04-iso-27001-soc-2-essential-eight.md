# 4. ISO 27001, SOC 2 and the Essential Eight

> Three frameworks customers and regulators ask about, what each one is, and how to treat them as product requirements. Always work from the current official text of each standard.

## 1. At a glance

| Aspect | ISO/IEC 27001 | SOC 2 | Essential Eight |
|---|---|---|---|
| What it is | International standard for an information security management system | Attestation report by an independent auditor | 8 mitigation strategies from the Australian Signals Directorate |
| Result | Certificate | Report: Type 1 or Type 2 | Maturity level 0 to 3 |
| Who asks | Enterprise and international buyers | US and SaaS buyers | Australian government and regulated buyers |
| Scope | Organisation-wide management system | A defined system and chosen criteria | Mainly internet-connected IT environments |
| Focus | Risk management and continual improvement | Controls operating as described | Specific technical hardening |

## 2. ISO 27001

The 2022 edition lists 93 controls in Annex A, grouped into 4 themes.

| Theme | Controls | Examples |
|---|---|---|
| Organisational | 37 | Policies, supplier management, incident management, asset inventory |
| People | 8 | Screening, awareness training, responsibilities after leaving |
| Physical | 14 | Secure areas, equipment protection, clear desk |
| Technological | 34 | Access control, cryptography, logging, secure development |
| **Total** | **93** | 4 themes |

| Core activity | What it produces |
|---|---|
| Define scope | Scope statement |
| Assess risk | Risk register with owners |
| Choose controls | Statement of Applicability: each control in or out, with a reason |
| Operate | Evidence that controls run |
| Review | Internal audit, management review, corrective actions |

## 3. SOC 2

| Trust services criterion | Covers | Required |
|---|---|---|
| Security | Protection against unauthorised access | Always |
| Availability | The system is up as committed | Optional |
| Processing integrity | Processing is complete, valid and accurate | Optional |
| Confidentiality | Confidential information is protected | Optional |
| Privacy | Personal information is handled as committed | Optional |

| Report | Says | Typical first step |
|---|---|---|
| Type 1 | Controls are suitably designed at a point in time | Yes, for a first report |
| Type 2 | Controls operated effectively over a period, often 3 to 12 months | What buyers usually want |

## 4. Essential Eight

| # | Strategy | Product-team translation |
|---|---|---|
| 1 | Application control | Only approved software runs on servers and workstations |
| 2 | Patch applications | Internet-facing applications patched fast, with a tracked deadline |
| 3 | Configure Microsoft Office macro settings | Macros blocked unless specifically trusted |
| 4 | User application hardening | Browsers and readers stripped of risky features |
| 5 | Restrict administrative privileges | Admin rights are few, separate and reviewed |
| 6 | Patch operating systems | Operating systems patched fast, unsupported versions removed |
| 7 | Multi-factor authentication | Required for staff, admins and internet-facing services |
| 8 | Regular backups | Backups taken, protected and restore-tested |

| Maturity level | Meaning |
|---|---|
| 0 | Weaknesses in overall posture |
| 1 | Partly aligned. Stops opportunistic attackers using common tools |
| 2 | Mostly aligned. Stops attackers willing to invest more effort |
| 3 | Fully aligned. Focused on adaptive, skilled attackers |

A level is achieved only when all 8 strategies meet it.

## 5. One control, three frameworks

| Control you build | ISO 27001 theme | SOC 2 | Essential Eight |
|---|---|---|---|
| Multi-factor for all staff | Technological | Security | Strategy 7 |
| Quarterly access review | Organisational | Security | Strategy 5 |
| Patch within 48 hours for critical | Technological | Security | Strategies 2 and 6 |
| Encrypted, tested backups | Technological | Availability | Strategy 8 |
| Supplier security review | Organisational | Security | Not covered |
| Incident response exercises | Organisational | Security | Not covered |
| Awareness training | People | Security | Not covered |

Build the control once, map it to every framework that asks.

## 6. Treat compliance as product requirements

| Usual approach | Product approach |
|---|---|
| A project before the audit | Requirements in the backlog from day 1 |
| Policies written for the auditor | Controls with owners and acceptance tests |
| Evidence gathered by hand | Evidence produced by the system: logs, tickets, pipeline records |
| Security team owns it | Each control has a named owner in the team that runs it |

## 7. A 12-week path for a greenfield product

| Weeks | Milestone | Output |
|---|---|---|
| 1 to 2 | Scope and risk | Scope statement, risk register, target frameworks |
| 3 to 5 | Foundations | Identity, logging, encryption, environments from code |
| 6 to 8 | Controls in the pipeline | Scans, reviews, change records, backup tests |
| 9 to 10 | Policies and evidence | Policies matched to what is real, evidence collection automated |
| 11 to 12 | Readiness review | Gap list, internal audit, plan to certification or report |

Certification itself follows later. The 12 weeks build the base that makes it achievable.

## 8. Evidence register

| Control | Evidence | Source | Frequency | Owner |
|---|---|---|---|---|
| Access review | Signed review record | Identity system export | Quarterly | Engineering lead |
| Patching | Patch report against deadline | Vulnerability scanner | Weekly | Platform lead |
| Backups | Restore test result | Backup tool | Quarterly | Platform lead |
| Change control | Pull request with approval | Repository | Every change | Engineering lead |
| Training | Completion record | Learning system | Annual | People lead |
| Incidents | Post-incident review | Incident tracker | Per incident | Incident lead |
