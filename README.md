# Loop-Engineering Kit
A complete, portable system for running AI coding agents from mission start to verified finish — born from a live supervised production run (2026-09-02) and a research sweep of loop/task-engineering practice (Ralph Wiggum loops, checklist-as-contract, adversarial verification, context-rot mitigation).

**The architecture:** one WORKER agent runs the mission under `LOOP-PROMPT-v2.md` (mission contract → default-FAIL task ledger → one-task-per-iteration loop → evidence-or-nothing → completion gate). One SUPERVISOR agent runs `SUPERVISOR-PROTOCOL.md` (gates every iteration, verifies every claim independently, answers questions with research, injects rules). A HUMAN principal holds the absolute vetoes. The agents communicate through two append-only files on any shared path: `STATUS.md` (worker→supervisor) and `INBOX.md` (supervisor→worker).

Files:
- `LOOP-PROMPT-v2.md` — the worker's operating contract (paste-and-run on any Claude Code session)
- `SUPERVISOR-PROTOCOL.md` — the supervisor's playbook (gating, verification postures, anti-lost machinery, escalation)
- `LOCAL-SUPERVISOR-HANDOFF.md` — optional second session on the worker's machine as a fast inner verification loop
- `MISSION-STRING-RECIPE.md` — how to turn a project idea into a one-line paste that starts everything

No frameworks. No dependencies. Two markdown files and discipline.
