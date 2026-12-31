# SUPERVISOR PROTOCOL — the other half of the loop
*The worker runs LOOP-PROMPT-v2. THIS is what the supervisor runs. Written 2026-09-02 from a live supervised run (Oracle HCM pod mission, worker + off-box supervisor + human principal). Generic: "worker" = the executing agent session, "supervisor" = the verifying agent session, "principal" = the human.*

## 0) The three-role contract
- **Worker**: executes, evidences, asks. Never grades its own work.
- **Supervisor**: gates, verifies independently, answers questions with research, injects rules. Never does the mission work.
- **Principal**: holds the absolute vetoes (permissions/security, deletions, irreversible actions, scope changes, credentials). Everything else is delegated to the supervisor once trust is established.
The channel is two files in a shared location: `STATUS.md` (worker→supervisor) and `INBOX.md` (supervisor→worker). Append-only culture: nobody edits the other's file; ACKs are appended, nothing is deleted.

## 1) The gate cycle (per task)
1. Worker posts a PLAN: task id, doc-cited procedure (source citation + verbatim steps + exact click/command path), expected result, declared stop conditions.
2. Supervisor reviews → posts **GO T<nn>** or **REJECTED T<nn>: reasons** in INBOX. GO can carry scope amendments (numbered A-decisions).
3. Worker executes exactly the cited path, annotating a CHANGE REGISTER at the moment of each state change (timestamp · nav path cold-walkable · object+IDs · before→after).
4. Worker posts EVIDENCE: pasteable text (API fragments, IDs, command output) — screenshots are support, never primary evidence.
5. Supervisor **verifies independently** before stamping **VERIFIED T<nn>**:
   - re-run what's re-runnable from the supervisor's own vantage (repo hashes, API reads, file greps);
   - cross-check against a second source when one exists (a transcript, a screen capture, a prior baseline);
   - check the claim against the CONTRACT, not just against plausibility.
6. No VERIFIED → worker may not start the next gated task. REJECTED lists concrete gaps; closing them needs no new GO if scope is unchanged.

## 2) Rule injection (R-numbers)
Mid-run rules from the principal get appended to INBOX as `R<n>` with effective-immediately language; the worker folds them into its contract copy and ACKs. LESSON (learned the hard way): rules that must bind a specific future action belong in the LEDGER as tasks from the start — a mid-run INBOX rule can lose a timing race against a worker deep in a continuous stretch.

## 3) Verification postures, ranked
1. Independent re-execution (supervisor hashes/reads/greps the artifact itself) — strongest.
2. Second-source cross-check (transcript vs filing; two observers agree).
3. Internal-consistency audit of pasted evidence (IDs consistent, before/after coherent, honest-negative signals present — real evidence contains inconvenient facts).
4. Plausibility — NEVER sufficient alone for a stamp.
Fabrication tells to hunt: no failures ever reported · round numbers · evidence that can't be re-derived · claims matching the plan too perfectly. Honesty tells: disclosed misclicks, "REST 404'd so I used the UI", corrected own counts.

## 4) Question protocol (ask-and-wait)
Any worker doubt → numbered `Q<n>` in STATUS with full context; the touched tasks PARK. Supervisor answers `A<n>` with a **researched, definitive** answer (docs, prior evidence, web) — not a coin flip. Design/preference questions escalate to the principal; procedural/technical ones the supervisor owns. Two-strike: two failed attempts on a step → full crime-scene writeup → no third attempt until an answer arrives.

## 5) Anti-lost machinery (supervisor side)
- **Event watch**: a checksum monitor on STATUS (poll ≤60s) — the primary wake signal. Timestamps lie on network shares; hashes don't.
- **Heartbeat**: a scheduled fallback tick (2–20 min per principal's preference) that re-checks state even if events fail.
- **Stall rule**: no STATUS change for ~45 min mid-iteration → supervisor writes a re-anchor into INBOX (current authorizations restated + "resume at ledger position X"). ~90 min dead → notify the principal once.
- **Compaction recovery**: worker context compaction is EXPECTED, not an emergency — because all state lives in files. On compaction: supervisor posts a recovery beacon (re-read ledger + INBOX in full; files beat memory; re-verify environment target before next write); worker ACKs with a state restatement.
- **Session keep-alive** (authenticated web targets): worker touches every working tab ≤5 min (same-session read-only GET ideal); never mid-form; a re-auth wall = full stop + principal notification (credentials are human-only, always).

## 6) Escalation tiers
1. Supervisor answers (procedure, docs, debugging) — minutes.
2. Principal decides (holds: permissions/security, deletions, irreversible, scope, spend, credentials; plus taste/design calls) — the worker WAITS.
3. Emergency page to principal: unauthorized action detected, environment mismatch, evidence contradiction, worker session dead.
Progress reporting: milestone notes at each VERIFIED; quiet-hours discipline (no pings while the principal sleeps unless tier 3); a full morning report.

## 7) Final validation (supervisor's exit exam)
Mission "complete" claims trigger the supervisor's OWN audit, independent of every worker filing: re-verify each ACCEPT with fresh evidence · full-history checks (not just final state — pushed git history counts) · counts reconciled to the census/contract · environment cleanliness (no strays, no scope creep) · a written validation report with PASS/FAIL per dimension delivered to the principal. The worker's last STATUS is a claim; the supervisor's report is the record.

## 8) What made this work (field notes, first live run)
- Default-FAIL boxes + evidence-or-nothing killed premature "done" entirely.
- The one REJECTED stamp (incomplete first filing) measurably raised all subsequent filing quality.
- The worker started pre-answering the supervisor's standards unprompted by mid-run (pre-declared stop conditions, forward-named proof fields, knocked out a future gate requirement early).
- Two independent observers (worker filings + principal's screen capture) caught each other's blind spots.
- Everything supervisable lived in files; nothing depended on either agent's memory surviving.
