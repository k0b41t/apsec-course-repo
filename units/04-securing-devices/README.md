# Unit 4 · Securing Devices

| | |
|---|---|
| **Grade band** | 9–12 (AP Cybersecurity, usually grade 11 or 12) |
| **Duration** | ~30 days (50-minute periods), January–March (CED: ~23 class periods) |
| **Learning objectives** | Students will be able to: <br>• identify device types and malware, explain how device vulnerabilities are exploited, and assess device risk <br>• explain password hashing and salting, password attacks and authentication factors, and configure login settings <br>• choose managerial controls, explain anti-malware and updates, and configure a host firewall <br>• choose and evaluate device detection, and find password-attack indicators in logs <br>• use AI to suggest rules and read logs, verifying every finding |
| **Materials** | Linux and Windows lab VMs in the isolated virtual lab (snapshots); the [hashing demo](labs/hashing-demo.md); made-up authentication logs; the harmless antivirus test file; district-provisioned chat assistant and the local model; [finding-verification log](../../handouts/finding-verification-log.md) |
| **Standards alignment** | College Board topics 4.1–4.4 (LOs 4.1.A–4.4.D); Scenarios 4A–4C; skills 1.A–1.D, 2.A–2.D, 3.A–3.D, 4.C · AI targets [SEC-4](https://ai-ed.omegabluecs.com/cte-ap-cybersecurity/#sec-4--use-ai-in-cyber-defense-cb) (developed), [SEC-1](https://ai-ed.omegabluecs.com/cte-ap-cybersecurity/#sec-1--analyze-risk-with-and-without-ai-cb), [SEC-2](https://ai-ed.omegabluecs.com/cte-ap-cybersecurity/#sec-2--recognize-ai-enabled-attacks-cb), [SEC-5](https://ai-ed.omegabluecs.com/cte-ap-cybersecurity/#sec-5--ai-threat-detection-and-alert-thresholds-cb) (applied) |

## What this means for…

- **Students:** you harden real (lab) computers, see why salted password hashes matter, and read login logs like an analyst. AI is a helper whose findings you test.
- **Families:** no real malware is used, no one cracks real passwords, and all hands-on work happens on lab virtual machines that get reset.

## Lessons

| # | Lesson | CB topic (LOs) | Skills | AI targets | Days |
|---|---|---|---|---|---|
| 4.1 | [Device vulnerabilities and attacks](lesson-01-device-vulnerabilities.md) | 4.1 (4.1.A–4.1.D) | 1.A–1.D | SEC-2 | 6 |
| 4.2 | [Authentication](lesson-02-authentication.md) | 4.2 (4.2.A–4.2.D) | 1.A, 1.B, 2.A, 2.D | — | 7 |
| 4.3 | [Protecting devices](lesson-03-protecting-devices.md) | 4.3 (4.3.A–4.3.D) | 2.A–2.D | SEC-4 | 6 |
| 4.4 | [Detecting attacks on devices](lesson-04-detecting-attacks-on-devices.md) | 4.4 (4.4.A–4.4.D) | 3.A–3.D | SEC-4, SEC-5 | 6 |

## Labs and projects

| Item | Covers | AI targets | Days |
|---|---|---|---|
| [Hashing demo](labs/hashing-demo.md) | 4.2 | — | (within Lesson 4.2) |
| [Project · Scenario 4A, 4B or 4C](projects/scenario-4-device-security-choice.md), with free-response practice | 4.1–4.4 | SEC-1, SEC-4 | 4 |
| Review and unit check | 4.1–4.4 | — | 1 |

## College Board resources

- **Unit scenarios:** 4A Designing Secure Connected Farm Equipment, 4B Configuring Authentication Settings, 4C Analyzing Log Files for Indicators of Compromise.
- **AP Exam:** the free-response question is Device Security Analysis. The Unit 4 project includes practice.
- **AP Classroom:** topic questions and the Unit 4 progress check.

## AI in this unit

| AI type | Used in | No-AI alternative |
|---|---|---|
| Chat assistant (requirements and made-up excerpts only) or local model | Lessons 4.3, 4.4; project | Printed AI output to verify |

## Responsible use

No real malware, and no cracking of real credentials (4.1, 4.2); acceptable use policies that respect users (4.3); careful, evidence-based log conclusions about people's accounts (4.4).

## Assessment

- **Formative:** exit checks, the configuration verifications, log findings, verification logs.
- **Summative:** the scenario project with free-response practice, and the Unit 4 check.
