---
title: S5 - Securing Data
subtitle: Scenario 5 · Choose one of two cases
doc_type: Scenario
meta: [Scenario, 4 days, Pairs, AP Cybersecurity]
course: AP Cybersecurity
band: 9-12
updated: 2026-12-08
stats: ["2 | cases to choose from", "2 | people per pair", "4 | days"]
---

# S5 - Securing Data

> **Your mission**
>
> Choose one of two data security jobs and protect the data in the lab. Hand over a **verified permission plan** or **proof of an encrypted message exchange**, with a short risk summary and your own analysis next to an AI's.

> **The situation**
>
> Two organizations need help keeping data in the right hands. One has research files that only certain staff may open. The other needs engineers to send messages that no one else can read. Your security lead assigned the work:
>
> "Each pair takes one job. Don't just tell me it's secure. Show me, and tell me what risk is still left."
>
> Which job will your pair take, and how will you prove the data is protected?

## At a glance

| | |
|---|---|
| Organization | Depends on the case you choose (below) |
| Your role | Security team member or security engineer |
| Time | 4 days |
| Deliverable | A verified permission plan or key-exchange evidence, a risk summary, and a with-and-without-AI section |

## What you have

Two cases. Your pair chooses one. Your teacher gives you the details and your lab virtual machines.

| Case | Your role and client | What they need |
|---|---|---|
| **A · Research files** | Security team member at Calder Pharmaceuticals | On a computer that is cut off from every network, set access controls on the research folders so only the right staff get the right access. You do this on a Linux lab virtual machine with made-up staff and folders. |
| **B · Encrypted messages** | Security engineer at Tri-Valley Power and Water, a utility | With your partner, make key pairs, share public keys, and send each other encrypted messages. You do this on the lab virtual machines. |

Both organizations, their people, folders and messages are made up.

## Constraints

- **Your deliverable must prove it works:** a permission plan with evidence that each person has exactly the access they should (case A), or evidence of the key exchange and the encrypted messages, with a short explanation of how it works (case B).
- **Risk summary.** Say what your controls protect and what risk remains, rated high, moderate or low.
- **With and without AI.** Do your own risk analysis first. Then ask AI, and record what each caught or missed. If you work without AI, your teacher gives you a printed AI analysis to compare against.
- **What goes to AI.** An outside chat assistant gets only the made-up case details. Never paste keys, passwords or lab files into an outside AI tool.

> **Heads up**
>
> Work only on your assigned lab virtual machines. Private keys stay in your lab accounts, are never shared or copied, and are deleted at the end of the unit. The staff, folders and messages are made up; never use real names or real data.

## Checkpoints

| Day | By the end of the day | Show your teacher |
|---|---|---|
| 1 · Plan | Your pair has chosen a case and planned who gets what access, or how keys will be shared. | Plan |
| 2 · Build | Permissions are set, or keys are made and public keys shared. | Settings or keys (public only) |
| 3 · Prove it | Every permission is tested, or messages are sent and read. | Test evidence |
| 4 · Compare and submit | The risk summary and the AI comparison are done. | Final deliverable |

## Questions to investigate

1. Who needs to read, change or run each file or message, and who must never see it?
2. What is the least access each person needs to do their job?
3. How would you prove that someone without access really can't get in?
4. What could still go wrong after your controls are in place?
5. What did the AI's analysis miss about your case?

## Toolbox

Use what you need. You won't need all of these, and you may find others.

| Tool | What it's for |
|---|---|
| `ls -l`, `chmod`, `chown`, `groups` | Case A: seeing and setting permissions |
| `su` or `sudo -u` to act as a test user | Case A: testing access as each person |
| `openssl` (as in Lesson 5.4) | Case B: key pairs, encryption and decryption |
| The [risk report template](https://github.com/k0b41t/apsec-course-repo/blob/main/handouts/risk-report-template.md) | Your risk summary and comparison |

> **Tip**
>
> Test as the person who should be blocked, not just as the person who should get in. A permission that lets everyone in passes the second test and fails the first.

## Turn in

- [ ] Your permission plan with test evidence, or your key-exchange evidence and explanation.
- [ ] Your risk summary.
- [ ] Your with-and-without-AI section and AI-use log.
- [ ] Your reflection, typed in the boxes below.

## Reflection

1. What surprised you when you tested your controls?
2. What risk is still left, and what would you do about it next?
3. Describe one thing the AI got wrong or missed about your case.

## How you'll be scored

| | Beginning | Developing | Proficient | Advanced |
|---|---|---|---|---|
| Controls | Not set up | Set up, with gaps | Set up so each person has exactly the access they need, or messages are encrypted correctly | Least access throughout, with reasons for each choice |
| Proof | No evidence | Some tests | Every permission or message tested; evidence shown | Also shows that blocked users are really blocked |
| Risk summary | Missing | Risks named, not rated | What is protected and what remains, rated | Remaining risks ranked, with next steps |
| With and without AI | Copied the AI's analysis | Both analyses, but a thin comparison | Both analyses; shows what each caught or missed | Explains a pattern in what the AI missed and changes the pair's process |

Credits: Calder Pharmaceuticals, Tri-Valley Power and Water, their people, folders and messages are made up for this course. The two cases follow the College Board's Unit 5 scenarios: Protecting Sensitive Data and Sending Encrypted Messages. Part of the AI Education guide · [ai-ed.omegabluecs.com](https://ai-ed.omegabluecs.com/)
