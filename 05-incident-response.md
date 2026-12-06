# 5. Incident Response

> What to do in the first hour, the first day and the first week. Written so a product owner can run it, not only a security engineer. Notification duties differ by country and sector, so confirm yours with legal before you need them.

## 1. Severity

| Level | Definition | Example | Response time | Who is told |
|---|---|---|---|---|
| SEV 1 | Confirmed breach of sensitive data, or core service down | Customer records accessed by an outsider | Immediate, all hours | Executive, legal, communications |
| SEV 2 | Likely compromise, or major function degraded | Admin account used from an unknown location | Within 30 minutes | Engineering lead, security, product owner |
| SEV 3 | Contained event, no data exposure confirmed | Malware blocked on 1 laptop | Within 4 business hours | Security, system owner |
| SEV 4 | Policy breach or near miss | Password shared in chat | Next business day | Line manager, security |

When unsure, declare the higher level. Downgrading is cheap.

## 2. Roles

| Role | Does | Does not |
|---|---|---|
| Incident lead | Runs the response, decides, keeps the timeline | Fix things hands-on |
| Technical lead | Investigates and contains | Talk to customers |
| Communications lead | Internal updates, customer and regulator messages | Speculate on cause |
| Scribe | Records every action and time | Interpret |
| Legal and privacy | Advises on notification duties | Delay containment |
| Executive sponsor | Approves major trade-offs | Run the call |

1 person, 1 role. In a small team the incident lead may also be the scribe, but never the technical lead.

## 3. The 6 phases

| # | Phase | Goal | Done when |
|---|---|---|---|
| 1 | Detect | Know something is wrong | Alert or report confirmed as real |
| 2 | Triage | Size it and assign severity | Severity set, incident lead named |
| 3 | Contain | Stop it getting worse | Attacker access cut, spread stopped |
| 4 | Eradicate | Remove the cause | Root cause removed, credentials rotated |
| 5 | Recover | Return to normal safely | Service restored and monitored |
| 6 | Learn | Stop it recurring | Review published, actions owned |

## 4. First hour

| Minute | Action | Owner |
|---|---|---|
| 0 to 5 | Confirm the event. Open an incident channel and a timeline | First responder |
| 5 to 10 | Name the incident lead. Set severity | On-call manager |
| 10 to 20 | Contain: disable accounts, revoke tokens, isolate hosts, block addresses | Technical lead |
| 20 to 30 | Preserve evidence: snapshot systems, export logs before they rotate | Technical lead |
| 30 to 40 | First internal update: what we know, what we do not, next update time | Communications lead |
| 40 to 50 | Involve legal and privacy if personal data may be affected | Incident lead |
| 50 to 60 | Decide next steps and the next checkpoint | Incident lead |

## 5. Containment options

| Situation | Fast action | Cost |
|---|---|---|
| Compromised user account | Disable, revoke sessions, reset credentials | 1 user offline |
| Leaked secret or key | Rotate it, review its use since exposure | Possible short outage |
| Compromised server | Isolate from the network, keep it running for evidence | Reduced capacity |
| Malicious change deployed | Roll back to the last known good release | Feature loss |
| Data being exfiltrated | Block the destination, cut the access path | Possible service impact |
| Third-party breach | Revoke their access, rotate shared credentials | Integration down |

Contain first, investigate second. Do not wipe a system before evidence is taken.

## 6. Communication templates

### Internal update

    Incident: [short name]   Severity: [1 to 4]   Time: [hh:mm]
    What we know: [facts only]
    What we do not know yet: [open questions]
    Impact: [who and what is affected]
    Actions under way: [list]
    Next update: [time]

### Customer notice

    What happened: [plain description, no speculation]
    When: [dates]
    What information was involved: [types of data]
    What we have done: [containment and fixes]
    What you should do: [specific steps]
    How to reach us: [contact]

| Rule | Reason |
|---|---|
| Facts only | A corrected statement costs more trust than a short one |
| Say what you do not know | Silence reads as concealment |
| Give a next-update time and keep it | Predictability calms people |
| 1 voice | Conflicting messages multiply the incident |

## 7. Notification checklist

- [x] Was personal data accessed, lost or disclosed?
- [x] How many people, in which countries?
- [x] Is serious harm likely?
- [x] Which regulators and by what deadline?
- [x] Which customers must be told under contract?
- [x] Does insurance require notice?
- [x] Has legal approved the wording?

## 8. Post-incident review

Held within 5 working days. Blameless: the question is how the system allowed it, not who did it.

| Section | Content |
|---|---|
| Summary | What happened in 3 sentences |
| Timeline | Detection, containment, recovery, with times |
| Impact | Users, data, downtime, cost |
| Root cause | The underlying condition, found by asking why 5 times |
| What went well | Keep doing |
| What was slow or missing | Fix |
| Actions | Each with an owner and a date |

## 9. Metrics

| Metric | Formula | Example target |
|---|---|---|
| Time to detect | Detection time minus start of the event | Under 1 hour |
| Time to contain | Containment time minus detection time | Under 4 hours for SEV 1 |
| Time to recover | Recovery time minus detection time | Within the recovery objective |
| Review completion | Reviews held within 5 days / incidents | 100% |
| Action closure | Actions closed by due date / actions | 90% |

## 10. Readiness checklist

- [x] On-call rota and escalation numbers current
- [x] Severity table agreed
- [x] Roles named, with deputies
- [x] Logs retained long enough to investigate
- [x] Runbooks for the 6 containment situations
- [x] Templates approved in advance by legal
- [x] Exercise held twice a year
