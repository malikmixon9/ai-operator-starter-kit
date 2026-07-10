# State system rules

Purpose: any session resumes any mission in seconds by reading two small files,
instead of re-reading everything and burning usage.

## The files

- `NOW.md` is the front door. Current focus, what happened last, next actions.
- One file per mission (for example `state/my-business.md`). Add a file when a
  real new mission starts, not before.

## Hard rules

1. Resume procedure: read `NOW.md`, then only the mission file for the task at
   hand. Do not re-read history or big docs unless the mission file points to a
   specific one.
2. Each mission file stays short (under about 60 lines). State, not history.
   When something is done, it replaces the old line, it does not stack.
3. Update the mission file and `NOW.md` at the end of any session that changed
   real state (something shipped, decided, broke, or blocked).
4. Every claim in a state file must be true and verified at write time. Dates
   are absolute (2026-07-09, never "yesterday").
5. Plain English. The user reads these too. No jargon, no em dashes.
6. Secrets never go in state files. No keys, tokens, or passwords.
