# Unit 3 · Securing Networks

| | |
|---|---|
| **Grade band** | 9–12 (AP Cybersecurity, usually grade 11 or 12) |
| **Duration** | ~34 days (50-minute periods), November–January (CED: ~26 class periods) |
| **Learning objectives** | Students will be able to: <br>• identify network attacks, explain how they exploit vulnerabilities, and assess risk with scanner evidence <br>• write network policies and configure wireless security <br>• explain and apply segmentation <br>• choose, place and configure firewalls with ordered ACLs <br>• choose and evaluate detection methods, analyze logs and captures for attack indicators, and explain how AI scores threats and why thresholds matter <br>• use AI to review defenses, verifying every finding |
| **Materials** | Team MikroTik router, switch and access point; RouterOS and target VMs in the isolated virtual lab; Wireshark; teacher-recorded lab captures and logs; district-provisioned chat assistant and the local model; [finding-verification log](../../handouts/finding-verification-log.md) |
| **Standards alignment** | College Board topics 3.1–3.5 (LOs 3.1.A–3.5.E, including LO 3.5.B on AI detection); Scenarios 3A–3C; skills 1.A–1.D, 2.A–2.D, 3.A–3.D, 4.A–4.D · AI targets [SEC-4](https://ai-ed.omegabluecs.com/cte-ap-cybersecurity/#sec-4--use-ai-in-cyber-defense-cb) and [SEC-5](https://ai-ed.omegabluecs.com/cte-ap-cybersecurity/#sec-5--ai-threat-detection-and-alert-thresholds-cb) (assessed), [SEC-1](https://ai-ed.omegabluecs.com/cte-ap-cybersecurity/#sec-1--analyze-risk-with-and-without-ai-cb) and [SEC-6](https://ai-ed.omegabluecs.com/cte-ap-cybersecurity/#sec-6--law-policy-and-recommending-ai-for-security-ext) (applied) |

## What this means for…

- **Students:** you lock down a real network (wireless, segments, firewalls), read the evidence attacks leave behind, and learn how AI helps defenders, including how to set it so it doesn't miss attacks or cry wolf.
- **Families:** students analyze attacks from teacher-recorded lab evidence and only configure lab equipment. They don't attack networks.

## Lessons

| # | Lesson | CB topic (LOs) | Skills | AI targets | Days |
|---|---|---|---|---|---|
| 3.1 | [Network vulnerabilities and attacks](lesson-01-network-vulnerabilities.md) | 3.1 (3.1.A–3.1.C) | 1.A–1.D | SEC-1 | 5 |
| 3.2 | [Managerial controls and wireless security](lesson-02-managerial-controls-and-wireless.md) | 3.2 (3.2.A, 3.2.B) | 2.A, 2.B, 2.D | — | 4 |
| 3.3 | [Segmentation](lesson-03-segmentation.md) | 3.3 (3.3.A, 3.3.B) | 2.A, 2.B | — | 3 |
| 3.4 | [Firewalls](lesson-04-firewalls.md) | 3.4 (3.4.A–3.4.D) | 2.A–2.D | SEC-4 | 7 |
| 3.5 | [Detecting network attacks](lesson-05-detecting-network-attacks.md) | 3.5 (3.5.A–3.5.E) | 3.A–3.D | SEC-5, SEC-4 | 6 |

## Labs and projects

| Item | Covers | AI targets | Days |
|---|---|---|---|
| [Lab 3A · AI reviews our firewall](labs/lab-03a-ai-reviews-our-firewall.md) | 1.5, 3.4 | SEC-4 (assessed) | 2 |
| [Lab 3B · Set the threshold](labs/lab-03b-set-the-threshold.md) ([tool](labs/lab-03b-threshold-tool.md)) | 3.5 (LO 3.5.B) | SEC-5 (assessed) | 2 |
| [Project · Scenario 3A, 3B or 3C](projects/scenario-3-network-security-choice.md) | 3.1–3.5 | SEC-1, SEC-6 | 4 |
| Review and unit check | 3.1–3.5 | — | 1 |

## College Board resources

- **Unit scenarios:** 3A Protecting Patient Medical Data, 3B Configuring a Secure Wireless Network, 3C Protecting a Network on a Naval Submarine (the project; teams choose one).
- **AP Classroom:** topic questions and the Unit 3 progress check.

## AI in this unit

| AI type | Used in | No-AI alternative |
|---|---|---|
| Chat assistant (made-up configurations only) or the local model (lab configurations) | Lab 3A; project | Printed AI review |
| AI-enabled detection tool output | Lesson 3.5; Lab 3B | Printed scored events |

## Responsible use

Attacks are studied from teacher-recorded lab evidence, and floods and DoS are discussed as illegal outside a lab (3.1); health-data laws in Scenario 3A; alert fatigue as a human cost (3.5).

## Assessment

- **Formative:** exit checks, configuration verifications, evidence findings.
- **Scored on the AI target rubrics:** [SEC-4](https://ai-ed.omegabluecs.com/rubrics-ap-cybersecurity/#sec-4--use-ai-in-cyber-defense) in Lab 3A; [SEC-5](https://ai-ed.omegabluecs.com/rubrics-ap-cybersecurity/#sec-5--ai-threat-detection-and-alert-thresholds) in Lab 3B.
- **Summative:** the scenario project and the Unit 3 check.
