# :shield: Cybersecurity Playbook

[![Docs check](https://github.com/Sarang-Shaikh/cybersecurity-playbook/actions/workflows/docs-check.yml/badge.svg)](https://github.com/Sarang-Shaikh/cybersecurity-playbook/actions/workflows/docs-check.yml)
![Chapters](https://img.shields.io/badge/chapters-6-0F766E?style=flat-square)
![Requirements](https://img.shields.io/badge/security%20requirements-60-2563EB?style=flat-square)
![Scope](https://img.shields.io/badge/scope-defensive-475569?style=flat-square)

Cybersecurity for product teams. It turns security frameworks into requirements a product manager or business analyst can write, test and sign off. Everything here is defensive: what to ask for, how to check it, and what to do when something goes wrong.

## Chapters

| # | Chapter | Answers | Contains |
|---|---|---|---|
| 1 | :clipboard: [Security requirements catalogue](01-security-requirements-catalogue.md) | What should the specification say? | 48 requirements in 7 groups, each with a measure, mapped to 3 frameworks |
| 2 | :dart: [Threat modelling](02-threat-modelling.md) | What could go wrong with this design? | 4 questions, data flow diagram, STRIDE, 11 worked threats, a 90-minute session plan |
| 3 | :warning: [OWASP Top 10 for product teams](03-owasp-top-10-for-product-teams.md) | What are the common application risks? | The 2025 list in plain language, a requirement and a test for each, a scorecard |
| 4 | :classical_building: [ISO 27001, SOC 2 and the Essential Eight](04-iso-27001-soc-2-essential-eight.md) | What do buyers and regulators ask for? | 93 controls in 4 themes, 5 trust criteria, 8 strategies, a 12-week path |
| 5 | :rotating_light: [Incident response](05-incident-response.md) | What do we do when it happens? | 4 severity levels, 6 roles, first-hour plan, templates, review format |
| 6 | :robot: [AI and LLM security](06-ai-and-llm-security.md) | What changes when a model is in the loop? | 10 LLM risks, 12 requirements, agent permission matrix, human gates |

## Read in this order

| If you are | Start with | Then |
|---|---|---|
| Writing a specification | Chapter 1 | Chapter 3 |
| Designing a new feature | Chapter 2 | Chapter 1 |
| Preparing for a customer security review | Chapter 4 | Chapter 1 |
| Shipping an AI feature | Chapter 6 | Chapter 2 |
| On call tonight | Chapter 5 | Chapter 5 again |

## 8 principles

1. **Security is a requirement, not a phase.** It goes in the backlog with an owner and an acceptance test.
2. **Deny by default.** Access is granted, never assumed.
3. **Check on the server, for the specific record.** Most breaches are someone reading what was not theirs.
4. **Least privilege, for people and for agents.** Read-only unless there is a reason.
5. **Numbers over adjectives.** Patched within 48 hours, not promptly.
6. **Build the control once, map it many times.** One access review satisfies three frameworks.
7. **Contain first, investigate second.** And never wipe before taking evidence.
8. **Content is data, not instructions.** Especially when a model is reading it.

## Frameworks referenced

| Framework | Edition used | Chapter |
|---|---|---|
| OWASP Top 10 | 2025 | 3 |
| OWASP Top 10 for LLM Applications | 2025 | 6 |
| ISO/IEC 27001 | 2022 | 4 |
| SOC 2 trust services criteria | Current | 4 |
| Essential Eight | Current maturity model | 4 |
| STRIDE | Standard | 2 |

Frameworks are revised. Work from the official current text when it matters.

## Glossary

:book: [Glossary](glossary.md): 60 terms in plain language, each linked to the chapter where it is used.

## Scope and limits

This playbook is for building and running secure products. It contains no attack tooling and no exploitation guidance. It is not legal advice: breach notification and privacy duties differ by country and sector.

## Articles

| Article | What it covers |
|---|---|
| :memo: [Indirect prompt injection, explained for product managers](articles/indirect-prompt-injection-for-product-managers.md) | The 3-ingredient risk test, what does not work, and the requirements that limit the damage when a model is fooled |

## Related

- [ba-systems-toolkit](https://github.com/Sarang-Shaikh/ba-systems-toolkit): red team checklist, AI risk controls and requirements templates
- [ai-product-playbook](https://github.com/Sarang-Shaikh/ai-product-playbook): AI risk register with control mapping
- [Loyalty platform: AWS and compliance](https://github.com/Sarang-Shaikh/case-studies/blob/main/client-work/loyalty-aws-compliance.md): a 12-week enablement proposal targeting SOC 2 and ISO 27001
- [web3-product-playbook](https://github.com/Sarang-Shaikh/web3-product-playbook): key management and smart contract assurance

## Author

[Sarang Shaikh](https://github.com/Sarang-Shaikh), AI/ML Product Lead and Technical Business and Systems Analyst, Sydney. [LinkedIn](https://www.linkedin.com/in/sarangshaikh/)
