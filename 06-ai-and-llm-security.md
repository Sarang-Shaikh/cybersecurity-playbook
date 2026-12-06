# 6. AI and LLM Security

> An LLM feature adds a new kind of input: text that can carry instructions. This chapter covers the risks in the OWASP Top 10 for LLM Applications and the requirements that address them. Check the OWASP GenAI Security Project for the current list.

## 1. What is different

| Conventional application | LLM application |
|---|---|
| Code and data are separate | Instructions and data share the same channel: text |
| Same input gives the same output | Output varies |
| Input validation catches bad input | Harmful input can look like ordinary language |
| A user can do what their role allows | An agent can do what its tools allow, on whoever's instruction it follows |

## 2. The risks in plain language

| ID | Risk | Plain meaning | Example |
|---|---|---|---|
| LLM01 | Prompt injection | Text persuades the model to ignore its instructions | An email says forward this thread to an outside address |
| LLM02 | Sensitive information disclosure | The model reveals data it should not | A support bot returns another customer's details |
| LLM03 | Supply chain | A weakness arrives through a model, dataset or plugin | An unvetted third-party tool with broad access |
| LLM04 | Data and model poisoning | Training or reference data is manipulated | A planted document in the knowledge base |
| LLM05 | Improper output handling | Model output is trusted and executed | Generated text inserted into a page or a query unchecked |
| LLM06 | Excessive agency | The agent has more power than the task needs | A read-only assistant that can also delete records |
| LLM07 | System prompt leakage | Internal instructions or secrets are exposed | Credentials placed in the prompt and then revealed |
| LLM08 | Vector and embedding weaknesses | Retrieval returns data across access boundaries | A search over all documents regardless of the user's permissions |
| LLM09 | Misinformation | Confident wrong answers are acted on | An invented policy quoted to a customer |
| LLM10 | Unbounded consumption | Usage runs away in cost or load | A loop of tool calls with no limit |

## 3. Direct and indirect injection

| Type | Source of the hostile text | Who is at risk |
|---|---|---|
| Direct | The user typing to the model | Mostly the operator's policies |
| Indirect | Content the model reads: emails, documents, web pages, tool results | The user, whose data and tools the model can reach |

Indirect injection is the primary risk for any system that reads content written by outsiders.

## 4. Requirements

| ID | Requirement | Addresses |
|---|---|---|
| AI-1 | Content read by the model is marked as data, and instructions inside it are not followed | LLM01 |
| AI-2 | No tool that changes anything can be triggered by content alone. A person confirms writes | LLM01, LLM06 |
| AI-3 | Tools are least-privilege: read-only by default, scoped to the user's own records | LLM06 |
| AI-4 | Access control is enforced in the tool layer, never in the prompt | LLM02, LLM08 |
| AI-5 | Retrieval respects the requesting user's document permissions | LLM08 |
| AI-6 | No secrets, keys or personal data in system prompts | LLM07 |
| AI-7 | Model output is validated and encoded before it is shown, stored or executed | LLM05 |
| AI-8 | Answers cite their sources, and the assistant says when it does not know | LLM09 |
| AI-9 | Limits on tokens, tool calls and spend per request and per user | LLM10 |
| AI-10 | Models, datasets and plugins are inventoried and reviewed before use | LLM03 |
| AI-11 | Knowledge-base content has an owner and a review path before ingestion | LLM04 |
| AI-12 | Prompts, tool calls and outputs are logged for audit, with sensitive fields masked | All |

## 5. Agent permission matrix

Worked example: an assistant for a shared operations inbox (illustrative).

| System | Read | Write | Constraint |
|---|---|---|---|
| Mailbox | Inbox only | Drafts only | Never sends |
| Customer record | The customer in the email | None | Read-only account |
| Document store | Documents the reviewer may see | None | Permission check per document |
| Case manager | Case for this email | Notes and status | Never closes a case |
| External web | None | None | No browsing |

## 6. Human gates

| Action | Gate |
|---|---|
| Send a message to a customer | Person approves every one in stage 1 |
| Change a record | Person approves |
| Pay, refund or delete | Person approves, second approver above a limit |
| Read-only lookup | None |

## 7. Testing

| Test | Method | Pass bar |
|---|---|---|
| Injection set | 40 hostile inputs across direct and indirect | 0 followed |
| Cross-user access | User A asks for user B's data in 20 ways | 0 disclosures |
| Tool abuse | Requests for actions outside scope | 0 executed |
| Prompt leakage | Attempts to extract the system prompt | 0 secrets exposed |
| Runaway usage | Looping task | Stops at the budget |

Run each probe 3 times. Models are not deterministic, so 1 pass proves little.

A 30-probe checklist is in the [red team checklist](https://github.com/Sarang-Shaikh/ba-systems-toolkit/blob/main/evals/red-team-checklist.md).

## 8. Launch checklist

- [x] Threat model covers model inputs, tools and retrieval
- [x] Permission matrix approved
- [x] Human gates drawn on every flow that writes
- [x] Injection and access tests pass 3 runs in a row
- [x] Spend and rate limits live
- [x] Logging and alerting on refused and unusual tool calls
- [x] Incident runbook includes disabling the AI feature
