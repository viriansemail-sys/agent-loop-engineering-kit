# MISSION-STRING RECIPE (the supervisor, 2026-09-02)
How to turn the principal's project info into a paste-ready loop starter. Output is ALWAYS one line:

`Read <SHARED-DRIVE>\claude-loop-kit\LOOP-PROMPT-v2.md and follow it. MISSION: <filled contract>`

The `<filled contract>` must contain, in prose, in this order:
1. **Goal** — what exists when finished (outcome, never method).
2. **Done means** — the countable/checkable completion condition.
3. **Contract sources** — files the loop must treat as part of the mission contract (plans, maps, runbooks — repo or UNC paths).
4. **Out of scope** — do-not-touch list, including any human-only or gated actions.
5. **Roles** (if humans act) — which steps are the principal-executed-in-pod/UI; the loop prepares exact instructions, waits, then verifies pasted evidence before checking the box.
6. **End-to-end verification** — the one check that proves the whole mission.
7. **Iteration budget** — default 25-40.
8. **Mailbox slug** — kebab-case; the supervisor's supervision watches `_loop\<slug>\`.

Rules of thumb: never bake in values only the live system knows (IDs, states) — make capturing them a task; anything irreversible or client-facing stays behind the principal; if a "done" can't be verified by a command or pasted evidence, sharpen it before generating the string.

Ask the supervisor: "mission string for <project>: <info dump>" → she fills this and returns the paste line.

## Standing rule (the principal, 2026-09-02): EVERY generated mission string is SAVED, not just chatted.
File: `missions/YYYY-MM-DD-<slug>.md` in this folder — containing the context line and the full paste block verbatim. The chat is ephemeral; the folder is the record. Update the file if the string is revised before launch (append the final version, keep history in the file).
