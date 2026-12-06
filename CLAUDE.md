# CLAUDE.md — AP Cybersecurity course repo (k0b41t/apsec-course-repo)

This repo follows the rules in the AI Education guide's [`CLAUDE.md`](https://github.com/k0b41t/ai-edu/blob/main/CLAUDE.md): the owner decides, Claude drafts; commits go straight to `main` with no branches or pull requests; outline before drafting; ask on judgment calls; nothing is deleted without approval (superseded material goes to `archive/`).

## Course-specific rules

- **What vs. how.** This repo holds how the course is taught. AI targets, rationale and rubrics live in `k0b41t/ai-edu`; lessons link to them by target ID (SEC-1 to SEC-7) and never copy them.
- **Templates.** Every unit, lesson, lab and project starts from `course-guide/templates/`. Each unit README opens with grade band, duration, learning objectives, materials and standards alignment.
- **College Board.** Cite topic, learning objective and skill codes from the AP Cybersecurity CED (effective fall 2026). Name College Board resources by topic; don't copy them.
- **Attack-lab safety.** Every hands-on lab states its authorization, isolation and consent rules (see `course-guide/attack-lab-safety.md`). Attack techniques are taught only against lab systems the class owns. Lessons explain how attacks work and how to detect and stop them. They don't give step-by-step instructions for attacking real systems.
- **Lab platform.** MikroTik equipment, an isolated virtual lab (Linux and RouterOS VMs, target containers), a local open-weight model on a lab server; Raspberry Pis for small projects. Hardware and software can be named; AI tools cannot.
- **AI.** Name AI by type, never by product. Students use only district-approved, district-provisioned tools. Every AI activity has a no-AI alternative and written safeguards. No real person's voice, face or identity is cloned or imitated.
- **Keep the maps current.** When a lesson is added or moved, update `course-guide/standards-map.md`.
