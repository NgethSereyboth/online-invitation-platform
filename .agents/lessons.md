# eInvite Platform Repository Lessons

Repo-specific rules for `/media/ngethsereyboth/LocalDisk/eInvite/einvite-platform`.

- **[2026-12-07] Read `docs/HISTORY.md` and `docs/NEXT-WORK.md` before resuming**
  - Mistake: Starting edits without checking open defects, decision log, or owner-held rows.
  - Rule: Read `docs/HISTORY.md`, `docs/NEXT-WORK.md`, and `artifacts/next-work/OWNER-QUEUE.md` first before editing anything.

- **[2026-12-07] Hard gate, pin, and budget immutability**
  - Mistake: Modifying budgets, thresholds, frozen canvas checks, pins, or `tools/lighthouserc.js`, or adding `!important` / new dependencies to pass a check.
  - Rule: Never weaken budgets, thresholds, frozen canvas checks, README SHA pin, `!important` pin, or `tools/lighthouserc.js`; never add `!important` or a new dependency.

- **[2026-12-07] Rebuild from source and never write native Khmer**
  - Mistake: Leaving `src/python/` mirrors stale or inventing LLM Khmer copy in UI strings.
  - Rule: Always rebuild from source (`python3 build.py all`) so `src/python/` mirrors stay synced; agents never write native Khmer copy (build test samples from code points).

- **[2026-12-07] Local-only commits and protected untracked dirs (OD-3)**
  - Mistake: Pushing/tagging/rebasing or staging untracked/generated directories.
  - Rule: Commit locally only (no push, PR, merge, tag, amend, or rebase unless explicitly asked); never stage `artifacts/`, `data/`, `src/python/data/`, `.claude/`, or `deploy/sites/`.
