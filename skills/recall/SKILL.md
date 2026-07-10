---
name: recall
description: Use when the user says "recall", "/recall", "pick up where we left off", or "continue from last time". Loads the live mission board from the state files and resumes work in seconds without re-reading everything.
mode: execute
user-invocable: true
auto_invoke: true
---

# /recall - Instant session resume

## What this is

Recall is the resume button. It answers "what were we doing and what is next"
from the state system, then continues. It is cheap on purpose: two small file
reads, no history crawling.

## Procedure

1. Read `state/NOW.md` (the live mission board).
2. If the user named a mission or the task clearly belongs to one, also read
   only that mission file. Otherwise stop at NOW.md.
3. Greet the user with: current focus, what happened last, and the next actions.
   Plain English, short.
4. If they gave a task, start it. If not, recommend the single best next action,
   do not list menus.

## Hard rules

- Do not re-read history or big docs unless a state file points to a specific
  one for the task at hand.
- If NOW.md looks stale, say so and offer to refresh it rather than trusting it
  blindly.
- Update touched state files at the end of the session so the next recall is
  accurate.
