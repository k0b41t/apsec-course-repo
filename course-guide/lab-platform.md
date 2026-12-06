# Lab Platform: The Isolated Cyber Lab

The course runs on an isolated lab that the teacher controls and can reset. It follows common practice for school and college cyber ranges: separate it from production networks, make targets disposable, and keep logs and data in the room.

## Parts

| Part | What it is | Used for |
|---|---|---|
| **Lab network** | MikroTik router(s), switch(es) and access points on a network physically separate from the school network | Network security, segmentation, firewall and wireless labs (Unit 3); log sources |
| **Virtual lab host** | A teacher-managed computer running a hypervisor, with an internal-only virtual network | Target VMs and containers; per-team VMs; RouterOS virtual machines (Cloud Hosted Router) |
| **Target VMs and containers** | Deliberately weak training targets the teacher deploys: a small web app, a Linux server, a Windows or Linux workstation image | Vulnerability scanning (3.1), host hardening (4.3), password-attack evidence (4.2, 4.4), access control (5.2), application attacks and logs (5.1, 5.6) |
| **Analyst workstations** | Student lab accounts on lab computers (or VMs) with Wireshark, a terminal, OpenSSL, hashing tools | Captures and logs, cryptography, hashes |
| **Local model server** | A teacher-managed computer on the lab network running a small open-weight model behind a classroom web page | The prompt-injection lab (SEC-3); any AI activity that touches lab data |
| **Raspberry Pis** | Small Linux boards | Optional small projects (a sensor, a honeypot, a logging box) |

## Isolation design

- **No route to the school network.** The lab switch isn't connected to school wall ports. If district IT provides an uplink, it goes through one teacher-controlled gateway with a firewall that blocks lab traffic to school address ranges.
- **Internet off during attack labs.** The teacher turns the gateway's Internet access on only for updates and non-attack activities.
- **Lab Wi-Fi** uses lab-only SSIDs with WPA2/WPA3, low transmit power, and is off outside class.
- **Virtual networks** for targets are internal-only (host-only or isolated), never bridged to a physical network.
- **Snapshots:** every target VM has a clean snapshot, restored after each lab.
- **Accounts:** students use per-student lab accounts, never personal accounts or real passwords.
- **Data stays in the lab:** captures, logs and hashes live in the class lab share only.

## Local model server (SEC-3)

- **Best practice for a high school lab:** run a small open-weight model (one sized for the server's CPU or GPU) on a teacher-managed machine inside the isolated lab. Students reach it through a classroom web page or the class `ask_ai()` procedure, with no student accounts. Prompts and logs stay on the server.
- Check the model's license and acceptable-use terms before use, and keep a record of the model name, version and license (teacher records, not student materials).
- **Fallback:** the [mock vulnerable AI app](../units/05-securing-applications-and-data/labs/lab-05-ai-app-module.md) simulates the same behavior with no model, for the no-AI path or when the server isn't available.

## Setup checklist (teacher)

- [ ] Lab network built and tested: no reachability from the lab to school address ranges
- [ ] Hypervisor host installed; internal-only virtual networks created
- [ ] Target VMs and containers deployed with clean snapshots
- [ ] Analyst tools installed on lab workstations
- [ ] Local model server running; classroom page tested; logs stay local
- [ ] Student lab accounts created; signed lab agreements on file
- [ ] Restore procedure practiced (how long it takes to reset every target)

## Alternatives

- **If there's no dedicated host:** run small target VMs on lab computers with a free hypervisor and host-only networking.
- **If the model server isn't available:** use the mock AI app for SEC-3, plus a teacher demonstration.
