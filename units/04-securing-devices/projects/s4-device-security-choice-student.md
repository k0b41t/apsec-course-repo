---
title: S4 - Securing Devices
subtitle: Scenario 4 · Choose one of three cases
doc_type: Scenario
meta: [Scenario, 4 days, Pairs or teams of 3, AP Cybersecurity]
course: AP Cybersecurity
band: 9-12
updated: 2026-12-08
stats: ["3 | cases to choose from", "1 | practice exam question", "4 | days"]
---

# S4 - Securing Devices

> **Your mission**
>
> Choose one of three device security jobs and do it the way a professional would. Hand over the **deliverable your case asks for**, show your own analysis next to an AI's, and answer one practice exam question using your case.

> **The situation**
>
> Three requests landed in the security team's queue this morning. Each one is about devices: machines that connect to a network, the computers people log in to, and the logs those devices leave behind. Your manager forwarded all three with one line:
>
> "Each team takes one. Write it up so the person who asked can act on it, and tell me what you would check twice."
>
> Which request will you take, and what will you hand back?

## At a glance

| | |
|---|---|
| Organization | Depends on the case you choose (below) |
| Your role | Security engineer, junior system administrator or forensic analyst |
| Time | 4 days |
| Deliverable | Your case's deliverable, a with-and-without-AI section, and one practice exam answer |

## What you have

Three cases. Your team chooses one. Your teacher gives you the details and files for your case.

| Case | Your role and client | What they need |
|---|---|---|
| **A · Connected farm equipment** | Security engineer at Harvest Line Machinery, which makes Internet-connected tractors and sprayers | Research how attackers could exploit connected farm machines, assess the risks, propose ways to reduce them, and write a report for your manager. |
| **B · Login settings** | Junior system administrator at Snapgram, the course's lab company | Set the password and account-lockout rules on a drop-in office computer (a lab virtual machine) to match Snapgram's policy, and document and verify each setting. |
| **C · Signs of an attack in logs** | Forensic analyst for Ridgeway Parts, a factory | Review device login logs from the factory network for signs of an attack, name the indicators of compromise, and report your findings and recommendations. |

All three organizations, their people and their files are made up.

## Constraints

- **Your deliverable must do what your case asks for:** a risk report (case A), configuration evidence with every setting verified (case B), or a forensic report (case C).
- **With and without AI.** Do your own analysis first. Then ask AI, and record what each caught or missed. If your team works without AI, your teacher gives you a printed AI analysis to compare against.
- **What goes to AI.** An outside chat assistant gets only made-up case details. Lab settings and log files go only to the class's local model.
- **Practice exam question.** Answer one practice question in the style of the AP Exam's Device Security Analysis question, using your case.
- **Every finding needs evidence.** A setting you didn't verify, or a log entry you can't point to, isn't a finding yet.

> **Heads up**
>
> Case A is research and analysis only: never test real farm equipment, vehicles or any real company's systems. Case B is done only on your assigned lab virtual machine. Case C's logs are made up and stay in the class folder. If anything you do seems to reach outside the lab, stop and tell your teacher right away.

## Checkpoints

| Day | By the end of the day | Show your teacher |
|---|---|---|
| 1 · Choose and investigate | Your team has chosen a case and finished its own analysis or first settings. | Notes or settings list |
| 2 · Compare | The AI analysis is done, and you have recorded what each caught or missed. | Comparison |
| 3 · Deliver | Your report or configuration evidence is drafted and checked against your evidence. | Draft deliverable |
| 4 · Practice and submit | The practice exam question is answered, and everything is final. | Final deliverable and answer |

## Questions to investigate

1. What can this device do, what can reach it, and what would an attacker gain?
2. Which risks are most likely, and which would do the most damage?
3. How would you prove that a setting or a fix actually works?
4. Which log entries are normal, and which don't fit the pattern?
5. What did the AI get wrong or leave out about your case?

## Toolbox

Use what you need. You won't need all of these, and you may find others.

| Tool | What it's for |
|---|---|
| The [risk report template](https://github.com/k0b41t/apsec-course-repo/blob/main/handouts/risk-report-template.md) | Case A's report |
| Local password and lockout policy on the lab virtual machine (as in Lesson 4.2) | Case B's settings |
| A spreadsheet, or `grep` and `sort` on the lab virtual machine | Sorting and filtering case C's logs |
| The [finding-verification log](https://github.com/k0b41t/apsec-course-repo/blob/main/handouts/finding-verification-log.md) | Recording each finding as confirmed, rejected or needing evidence |
| The class's local model | AI help with lab settings and log files |

> **Tip**
>
> Before you look for the attack in the logs, find out what a normal day looks like. The unusual entries stand out once you know the usual ones.

## Turn in

- [ ] Your case's deliverable.
- [ ] Your with-and-without-AI section.
- [ ] Your practice exam answer.
- [ ] Your AI-use log, and your reflection, typed in the boxes below.

## Reflection

1. What was the strongest piece of evidence in your work, and why?
2. Describe one thing the AI got wrong or missed. How did you catch it?
3. Which device security habit from this case would you use on your own devices?

## How you'll be scored

| | Beginning | Developing | Proficient | Advanced |
|---|---|---|---|---|
| Deliverable | Missing parts of the case | Covers the case, with gaps | Delivers everything the case asks for, clear for the person who asked | Clear, with recommendations ranked by risk |
| Evidence and verification | Claims without evidence | Some findings or settings checked | Every finding or setting backed by evidence | Also shows what was ruled out, and why |
| With and without AI | Copied the AI's analysis | Both analyses, but a thin comparison | Both analyses; shows what each caught or missed | Explains a pattern in what the AI missed and changes the team's process |
| Practice exam answer | Missing | Answers part of the question | Answers every part, using the case | Precise answers with the right terms throughout |

Your teacher may also score the practice exam answer with the College Board's published scoring approach.

Credits: Harvest Line Machinery, Ridgeway Parts, Snapgram, their people and their files are made up for this course. The three cases follow the College Board's Unit 4 scenarios: Designing Secure Connected Farm Equipment, Configuring Authentication Settings and Analyzing Log Files for Indicators of Compromise. Part of the AI Education guide · [ai-ed.omegabluecs.com](https://ai-ed.omegabluecs.com/)
