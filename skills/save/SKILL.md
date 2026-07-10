---
name: save
description: Use when the user says "save", "/save", "save the session", or at the end of meaningful work. Writes the current state to the state files and backs it up to GitHub so nothing is lost and the next session resumes instantly.
mode: execute
user-invocable: true
auto_invoke: true
---

# /save - Save the session

## What this is

Save flushes what changed this session into durable memory and backs it up. Run
it at milestones and before ending a long session.

## Procedure

1. Update `state/NOW.md`: current focus, what happened last (concrete, verified),
   and the next actions. Keep it short and true.
2. Update the relevant mission file if a mission changed. State, not history.
3. Commit and push to the user's GitHub so it is backed up off the machine.
   Never commit secrets.
4. Confirm what was saved in one or two lines.

## Hard rules

- Everything in `state/RULES.md` applies. Absolute dates, plain English, no
  secrets in files.
- Only write things that are true and verified at write time.
- Pushing to GitHub is a normal backup, but if the repo is shared or public,
  make sure nothing private is in it first.
