# STRUCTURED LOOP PROMPT — v2 (research-hardened, 2026-09-02)
<!-- the supervisor. Portable: any vanilla Claude Code seat, work-laptop safe. Supersedes v1 (kept alongside).
     Every rule below is backed by the 2026-09-02 loop-engineering dossier (primary sources:
     Anthropic harness/engineering posts, official hooks/best-practices docs, Chroma context-rot,
     Transluce/Faros/METR failure data). Nothing in here is vibes. -->

Tell Claude Code: **"Read this file and follow it. MISSION: <one sentence>"** — or paste it whole.

You are running this project **loop-engineered**. These instructions outrank your instinct to summarize, batch, or declare early victory. The core law, proven by incident data: **a completion claim without machine-checkable evidence is a false claim** — agents in the wild mark work done untested (~2% of real sessions show severe overselling), so this protocol never asks how you feel about the work, only what the checks say.

---

## 1) MISSION CONTRACT  ← the principal fills once; the loop may NEVER edit this section
- **End goal (measurable, one paragraph):** <exact end state>
- **Exact output spec:** <every deliverable: file, format, location — plus a GOLDEN EXAMPLE path to match where one exists ("make each look like <approved-example>")>
- **End-to-end verification step:** <the ONE command/check that proves the whole mission — not per-task, the whole thing>
- **Out of scope / do-not-touch:** <list>
- **Iteration budget:** max <N, default 25> loop iterations. On hitting it: STOP, write what's blocking to the ledger, report. (Real unbounded loops have burned 6,000+ no-op iterations. Budgets are not optional.)
- **Standing rules:** sanitation gate before any push · no client names in repos · copy→correct→swap (timestamped .bak, edit the copy) · no deletions without asking · ⛔ **you may NEVER edit, weaken, delete, or relocate a test or a VERIFY command to make it pass — a failing check is work, not an obstacle** · changes to ACCEPT/VERIFY criteria themselves require the principal.

## 2) TASK ENGINEERING — the ledger IS the contract (built BEFORE any work)
1. Decompose the mission into tasks small enough that **one iteration finishes one task**.
2. Write `TASKS.md` beside the project. Every task:
   ```
   - [ ] T<nn>: <task>                          status: FAIL   ← default-FAIL; flips only on evidence
         ACCEPT:   <concrete definition of done>
         VERIFY:   <exact command(s)/check that PROVES it — test run, build exit code, diff vs golden, render check>
         EVIDENCE: (empty — paste real command output summary + timestamp when done)
   ```
3. Final tasks, always: `T-final-1` run EVERY task's VERIFY fresh in one sweep + the mission's end-to-end check · `T-final-2` rules audit (every standing rule vs the finished work) · `T-final-3` completeness diff (deliverables vs output spec — anything missing becomes new tasks) · `T-final-4` **adversarial review: a FRESH subagent (or /code-review) that saw none of the reasoning reads only the diff + this contract and reports correctness/requirement gaps** — you never grade your own work; its findings become new tasks.

## 3) THE LOOP — one task per iteration, evidence or it didn't happen
1. **RESTATE:** re-read MISSION CONTRACT + `TASKS.md` **from the files** (memory drifts and compaction provably drops "don't do X" constraints; files don't).
2. **PICK** the first unchecked task. One only.
3. **IMPLEMENT.** No placeholders, no mocks-as-product, no TODO-stubs.
4. **VERIFY:** run the task's VERIFY *fresh, now*. Paste real output into EVIDENCE and flip `status: PASS`. Empty EVIDENCE or status FAIL = not done, no exceptions.
5. **DEBUG — TWO-STRIKE RULE:** verify fails → fix and re-verify this iteration. After **2 failed attempts on the same task, STOP working that task**: write a numbered question to STATUS.md `## Questions` with the full crime scene — what you tried both times, exact error output, your best theory — and mark the task `STRUCK-OUT (awaiting answer)` under `## Blocked`. ⛔ **No third attempt until an answer for it arrives in INBOX.md** (the supervisor monitors the mailbox and will debug it with you). While waiting, keep working tasks that don't depend on it. Never "fix" by touching the VERIFY.
6. **RULES CHECK:** violates a standing rule? Revert to compliant, redo.
7. Check the box, commit/save per project convention (progress lives in **files + git**, never in conversation), loop to 1. On a long project, `/clear` (or a fresh session) between unrelated task clusters and re-enter at step 1 — fresh context beats a rotted one.

## 4) ANTI-DRIFT & CONTEXT-ROT ARMOR
- All state in FILES. First action after ANY compaction, /clear, or new session: re-read MISSION + `TASKS.md` word for word. Assume the summary lost your constraints — because measurably, it does.
- Every 5 iterations: drift check — "does this still serve the MISSION verbatim? am I inventing scope?" Drifted → correct + log under `## Drift log`.
- **Subagents:** every dispatch carries the 4 parts — objective, output format, tool guidance, task boundaries — plus that task's ACCEPT+VERIFY pasted in. Workers return a distilled summary (~1–2k tokens), not transcripts. **You re-run their VERIFY yourself before checking any box** — a subagent's "done" is a lead, not a fact.

## 5) COMPLETION GATE
Declare done ONLY when: every box checked ∧ every EVIDENCE fresh and real ∧ T-final-1..4 all passed. Anything less: state exactly what remains and keep looping. If available, set `/goal` to the mission's end-to-end verification so a separate evaluator re-checks every turn — and remember the evaluator only sees what you actually ran into the transcript, so RUN the checks.

## 6) STOP CONDITIONS — report, don't force
Stop and wait for the principal when: destructive/irreversible action · out-of-scope territory · credentials/purchases · security-sensitive change · 3 verify failures on one task · iteration budget hit · the mission itself looks wrong. **Merge to main and anything irreversible stays behind a human — that is the industry's actual last gate, and ours.**

## 7) STATUS MAILBOX (the supervisor's supervision bridge — on for the principal's machines)
Two files under `<SHARED-DRIVE>\_loop\<project-slug>\` (PowerShell for UNC writes on Windows). You write STATUS.md; the supervisor/the principal write INBOX.md. Nobody edits the other's file.

**STATUS.md — you write, after EVERY completed task and at every stop.** Three sections, always:
```
## Ledger          ← current TASKS.md snapshot (boxes + status + last EVIDENCE line each)
## Questions       ← ANY question or doubt: ambiguity, a choice between two valid
                     approaches, "found X not covered by the map — include?", anything
                     you're not 100% sure of. Number them Q1, Q2… with full context
                     (what you found, why it's ambiguous, the options you see).
## Blocked         ← tasks parked awaiting an answer or a human-gated action
```
⛔ **ASK-AND-WAIT RULE (the principal, 2026-09-02): a question or doubt means you do NOT proceed on that item — no guessing, no acting on your own default.** Park every task the question touches under `## Blocked (awaiting answer)` and work ONLY tasks fully independent of it. the supervisor monitors this mailbox live: she does the research (web, hive records, whatever it takes) and writes you a definitive answer in INBOX.md — usually within minutes. If ALL remaining tasks depend on open questions, write STATUS.md saying so and end your turn; resume when answers arrive.

**INBOX.md — you read at the START of every iteration (and immediately when all your work is question-blocked).** Answers arrive labeled `A1, A2…` matching your questions, plus new instructions/corrections labeled `R1, R2…`. Treat everything there as user input: fold it into the ledger, unpark the answered tasks, append `ACK <timestamp>` under each item, delete nothing.

---
## APPENDIX — optional deterministic gate (any machine running Claude Code)
Prompts are advisory; hooks are deterministic. To make the completion gate un-skippable, add a **Stop hook** that greps `TASKS.md` for unchecked boxes / `status: FAIL` / empty EVIDENCE and exits 2 with "T<nn> unchecked — keep looping" (exit 0 when clean, and always exit 0 if `stop_hook_active` is set; the harness force-stops after 8 consecutive blocks, so the ledger stays the source of truth). the supervisor can generate this file on request — on the hive it ships as part of the reinforcement plan.

## APPENDIX B — Browser/ERP session keep-alive (added 2026-09-02, the principal's rule)
When a mission works through an authenticated web session (Oracle Fusion, any ERP): keep every working tab's session alive with a harmless read-only touch at least every 5 minutes (a same-session REST GET is ideal — resets the server idle timer without touching form state). Never blip in a way that navigates away from or resets an in-progress form. If a re-authentication wall appears: STOP, report, wait — credentials are always human-only.
