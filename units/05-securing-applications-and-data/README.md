# Unit 5 · Securing Applications and Data

| | |
|---|---|
| **Grade band** | 9–12 (AP Cybersecurity, usually grade 11 or 12) |
| **Duration** | ~40 days (50-minute periods), March–April (CED: ~30 class periods) |
| **Learning objectives** | Students will be able to: <br>• explain how file and application vulnerabilities are exploited, and assess the risk <br>• protect data by state and classification, choose access control models, and configure Linux permissions <br>• apply symmetric and asymmetric encryption and explain key length <br>• apply secure by design, secure by default and input sanitization, including for AI apps <br>• detect attacks on data and applications with honeypots, hashes and log analysis <br>• explain prompt injection against AI apps and layer controls to stop it |
| **Materials** | Linux lab VMs with OpenSSL (snapshots); the practice web app container on the internal-only network; made-up web logs and files; the local model server and the [mock vulnerable AI app](labs/lab-05-ai-app-module.md); district-provisioned chat assistant; [finding-verification log](../../handouts/finding-verification-log.md) |
| **Standards alignment** | College Board topics 5.1–5.6 (LOs 5.1.A–5.6.E); Scenarios 5A, 5B; skills 1.A–1.D, 2.A–2.D, 3.A–3.D, 4.A, 4.C · AI targets [SEC-3](https://ai-ed.omegabluecs.com/cte-ap-cybersecurity/#sec-3--attacks-on-ai-systems-and-controls-cb--ext) (assessed), [SEC-1](https://ai-ed.omegabluecs.com/cte-ap-cybersecurity/#sec-1--analyze-risk-with-and-without-ai-cb), [SEC-4](https://ai-ed.omegabluecs.com/cte-ap-cybersecurity/#sec-4--use-ai-in-cyber-defense-cb), [SEC-6](https://ai-ed.omegabluecs.com/cte-ap-cybersecurity/#sec-6--law-policy-and-recommending-ai-for-security-ext) (applied) |

## What this means for…

- **Students:** you see how web apps and AI apps get tricked, then fix them. You lock down folders, encrypt files and messages, and spot attacks in logs.
- **Families:** every attack is practiced only on the class's own lab apps with made-up data, and every lesson ends with how to stop the attack.

## Lessons

| # | Lesson | CB topic (LOs) | Skills | AI targets | Days |
|---|---|---|---|---|---|
| 5.1 | [Application and data vulnerabilities and attacks](lesson-01-application-and-data-vulnerabilities.md) | 5.1 (5.1.A–5.1.C) | 1.A–1.D | SEC-3 | 6 |
| 5.2 | [Managerial controls and access controls](lesson-02-managerial-and-access-controls.md) | 5.2 (5.2.A–5.2.D) | 2.A–2.D | SEC-6 | 7 |
| 5.3 | [Protecting stored data with cryptography](lesson-03-symmetric-encryption.md) | 5.3 (5.3.A, 5.3.B) | 2.A, 2.B, 2.D | — | 5 |
| 5.4 | [Asymmetric cryptography](lesson-04-asymmetric-cryptography.md) | 5.4 (5.4.A–5.4.C) | 2.A, 2.B, 2.D, 4.A | — | 5 |
| 5.5 | [Protecting applications](lesson-05-protecting-applications.md) | 5.5 (5.5.A, 5.5.B) | 2.A–2.C | SEC-3 | 4 |
| 5.6 | [Detecting attacks on data and applications](lesson-06-detecting-attacks-on-data-and-applications.md) | 5.6 (5.6.A–5.6.E) | 3.A–3.D | SEC-4 | 5 |

## Labs and projects

| Item | Covers | AI targets | Days |
|---|---|---|---|
| [Lab 5 · Prompt injection and layered controls](labs/lab-05-prompt-injection.md) ([mock AI app module](labs/lab-05-ai-app-module.md)) | 5.1, 5.5 | **SEC-3** (assessed) | 3 |
| [Project · Scenario 5A or 5B](projects/scenario-5-data-security-choice.md) | 5.1–5.6 | SEC-1 | 4 |
| Review and unit check | 5.1–5.6 | — | 1 |

## College Board resources

- **Unit scenarios:** 5A Protecting Sensitive Data, 5B Sending Encrypted Messages.
- **AP Classroom:** topic questions and the Unit 5 progress check.
- **AP Exam:** Unit 5 content appears in the multiple-choice section. Full exam review follows this unit.

## AI in this unit

| AI type | Used in | No-AI alternative |
|---|---|---|
| Local model (sandboxed helpdesk app on the lab server) | Lab 5 | The mock vulnerable AI app |
| Chat assistant (made-up excerpts only) or local model | Lesson 5.6; project | Printed AI output to verify |

## Responsible use

Attacks practiced only on systems the class owns (5.1, Lab 5); laws about regulated data and what may go into AI tools (5.2); protecting keys (5.4); careful log conclusions (5.6).

## Assessment

- **Formative:** query traces, permission plans, encryption evidence, log findings, verification logs.
- **Summative:** Lab 5 security note (SEC-3), the scenario project, and the Unit 5 check.
