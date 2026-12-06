# AI in This Course

How students use AI in AP Cybersecurity, and the rules that keep that use safe. The pathway-wide best practices are on the guide's [AI tool access](https://ai-ed.omegabluecs.com/cte-ai-tool-access/#best-practices) page. Each lesson adds its own safeguards.

## What the College Board expects

- **Topic 1.4 (AI-Based Cybersecurity Attacks)** and **Topic 1.5 (Leveraging AI in Cyber Defense)**, with Scenarios 1D and 1E.
- **LO 3.5.B:** how organizations use AI to enhance threat detection and response. AI models report probabilities of maliciousness, and organizations set alert thresholds.
- The course skills include analyzing risk "with and without the support of AI" and **Collaborate 4.C** (AI as a collaboration tool). The free-response question can name AI alongside firewalls, IDS and IPS as automated systems.

## Access

- **District-approved, district-provisioned only.** School-managed accounts; no personal accounts.
- **Age terms.** Students are 13 or older. Confirm the provider terms for students 13–17, and turn on education or teen settings.
- **Local model.** The lab's open-weight model runs on a teacher-managed server inside the isolated lab, with no student accounts (see [lab platform](lab-platform.md)).

## AI types used

| AI type | Where it's used | No-AI alternative |
|---|---|---|
| Chat assistant | Risk analysis (SEC-1), defense reviews (SEC-4) | Printed saved AI responses |
| Notebook assistant | Research for law, policy and careers (SEC-6, SEC-7); team documentation | Teacher-curated reading packet |
| Coding assistant | Code review in Unit 5 (SEC-4) | Printed AI review to verify |
| AI-enabled detection tool | Threshold lab (SEC-5) | Printed scored events |
| Open-weight or local model | The prompt-injection lab (SEC-3), on the lab server only | The mock vulnerable AI app |
| Agentic tool | Only in the SEC-3 sandbox, with least-privilege limits | The mock app's simulated agent |

## Rules

1. **Lab data stays in the lab.** Captures, logs, hashes, configurations and anything from the lab never go into an outside AI tool. Redact and summarize first, or use the local model.
2. **Verify every AI finding.** Students record each AI security finding as **confirmed**, **rejected** or **needs evidence**, using the [finding-verification log](../handouts/finding-verification-log.md) (SEC-4).
3. **No AI-generated impersonation.** Students don't use AI to clone voices or faces, or to write phishing aimed at real people. AI-enabled attacks are studied through synthetic, consented or public labeled examples (SEC-2).
4. **Attacks on AI happen only in the sandbox.** Prompt injection and similar techniques are practiced only against the class's sandboxed AI app (SEC-3), never against school, district or outside AI services.
5. **Log and credit.** The course [AI-use log](../handouts/ai-use-log.md), plus credit in reports.

## Teacher setup checklist

- [ ] District approval and provisioning confirmed for each AI type
- [ ] Provider age terms checked; education or teen settings on
- [ ] Local model server and mock app tested
- [ ] Printed no-AI materials ready
- [ ] Family letter sent (links to the [AP Cybersecurity targets](https://ai-ed.omegabluecs.com/cte-ap-cybersecurity/))
