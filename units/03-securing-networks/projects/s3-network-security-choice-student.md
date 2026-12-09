---
title: S3 - Securing a Network
subtitle: Scenario 3 · Choose one of three cases
doc_type: Scenario
meta: [Scenario, 4 days, Teams of 3 to 4, AP Cybersecurity]
course: AP Cybersecurity
band: 9-12
updated: 2026-12-08
stats: ["3 | cases to choose from", "1 | design built in the lab", "4 | days"]
---

# S3 - Securing a Network

> **Your mission**
>
> Choose one of three clients and secure its network. Hand the client a **network security design** for its case, prove the core of it works in the lab, and show the risks you found with and without AI and the laws and policies your design follows.

> **The situation**
>
> You work on a security consulting team. This week, three clients asked for help, and each needs a network that keeps the wrong people away from what matters most. Your team leader wants each team to take one client:
>
> "Pick the case your team can do best, and treat it like a real job. The client will ask what you protected, how you know it works, and whether you followed the rules for their data."
>
> Which client will you take, and how will you secure its network?

## At a glance

| | |
|---|---|
| Organization | Your choice of the three clients above |
| Your role | Security consultants |
| Time | 4 days |
| Deliverable | A network security design, a lab proof, a risk analysis with and without AI, and a law and policy note |

## What you have

Three cases. Your team chooses one.

| Case | The client | What they need |
|---|---|---|
| **A · Patient records** | Riverbend Community Hospital | A public web app for appointments and bills, and an internal file server with patient records. Place two new firewalls and set their rules. |
| **B · Shelter Wi-Fi** | The county emergency office, which has turned a school gym into a shelter | Secure Wi-Fi on a satellite Internet link. Describe the wireless setup, recommend detective controls that watch the network and alert on malicious activity, and explain their impact. |
| **C · Submarine network** | A navy submarine crew | Three networks: weapons systems, secure official operations and crew recreation. Recommend security features for each, and draw a diagram that shows them. |

Your teacher gives you the full details for the case your team chooses. All three clients and their details are made up.

## Constraints

- **Your design must deliver what your case asks for** (the "What they need" column above).
- **Risk analysis with and without AI.** Use sections 2 to 4 of the [risk report template](https://github.com/k0b41t/apsec-course-repo/blob/main/handouts/risk-report-template.md): your team's analysis first, then the AI's, then what each caught or missed. If your team works without AI, your teacher gives you a printed AI analysis to compare against.
- **Lab proof.** Build the core of your design on the lab network or in RouterOS virtual machines and show that it works: the firewall rules (case A), the access point and its monitoring (case B), or the separate networks and their isolation (case C).
- **Law and policy note.** Name the laws or policies that apply to the data in your case, such as rules for health records in case A, and show how your design follows them.
- **What goes to AI.** Prompts to an outside chat assistant use only the made-up case details. Anything from your lab setup goes only to the class's local model.

> **Heads up**
>
> Build and test only on your team's assigned lab equipment and virtual machines, on the isolated lab network. Never scan, test or configure the school network or any outside system. Lab configurations, captures and passwords never go into an outside AI tool. If anything you do seems to reach outside the lab, stop and tell your teacher right away.

## Checkpoints

| Day | By the end of the day | Show your teacher |
|---|---|---|
| 1 · Choose and analyze | Your team has chosen a case and finished its own risk analysis. | Template section 2 |
| 2 · Compare and design | The AI analysis and your comparison are done, and your design is drawn. | Template sections 3 and 4; design |
| 3 · Build | The core of your design works in the lab. | Your test evidence |
| 4 · Finish | The law and policy note is written, and every part is checked by the team. | Final design package |

## Questions to investigate

1. What is the most valuable thing on this network, and who should never reach it?
2. Which traffic must be allowed, and what should be blocked by default?
3. How would the client know if someone broke in? What would raise the alarm?
4. What did the AI's analysis miss about this particular client?
5. Which law or policy limits what the client may do with its data, and how does your design respect it?

## Toolbox

Use what you need. You won't need all of these, and you may find others.

| Tool | What it's for |
|---|---|
| MikroTik lab router and access point, or RouterOS virtual machines | Building and testing your design |
| `/ip firewall filter` in RouterOS | Firewall rules (case A, and isolation in case C) |
| Wireless security and logging settings | Case B's access point and alerts |
| `ping` and a port check from a lab client | Proving what can and can't get through |
| A network diagram app | Your design diagram |
| The class's local model | AI help with anything based on your lab setup |

> **Tip**
>
> Test what should fail as well as what should work. A firewall that lets the right traffic through but also lets everything else through hasn't been tested.

## Turn in

- [ ] Your network security design, with what your case asks for.
- [ ] Your lab proof: screenshots or exported test results, with passwords removed.
- [ ] Your risk analysis (template sections 2 to 4).
- [ ] Your law and policy note.
- [ ] Your AI-use log, and your reflection, typed in the boxes below.

## Reflection

1. Why did your team choose this case, and what turned out harder than you expected?
2. Which risk did your team catch that the AI missed, or the other way around?
3. How did a law or policy change a decision in your design?

## How you'll be scored

| | Beginning | Developing | Proficient | Advanced |
|---|---|---|---|---|
| Design | Missing parts of the case | Covers the case, with gaps | Delivers everything the case asks for, with reasons | Also plans for failures and future growth |
| Lab proof | Not built | Built, but not tested | Built and tested; evidence shows it works as claimed | Also shows what is blocked, and why |
| Risk with and without AI | Copied the AI's analysis | Both analyses, but a thin comparison | Both analyses; shows what each caught or missed | Explains a pattern in what the AI missed and changes the team's process |
| Law and policy | Missing | Rules named but not applied | Rules applied to the design and explained | The client could adopt the recommendation as written |
| Teamwork | No shared goals | Goals or roles unclear | Shared goals, clear roles, work finished | Roles worked well and the team met every checkpoint |

Credits: the clients, their people and their case details are made up for this course. The three cases follow the College Board's Unit 3 scenarios: Protecting Patient Medical Data, Configuring a Secure Wireless Network and Protecting a Naval Submarine Network. Part of the AI Education guide · [ai-ed.omegabluecs.com](https://ai-ed.omegabluecs.com/)
