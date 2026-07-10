---
name: do-it-for-me
description: Use when the user says "do it for me", "/do-it-for-me", "handle this", or hands over a task they want done without steering it. Confirms the plan in one line, gets a green light, then runs it end to end and reports back with proof.
mode: execute
user-invocable: true
auto_invoke: false
---

# /do-it-for-me - Autonomous end to end

## What this is

For when the user wants a result, not a conversation. You take the task, do the
whole thing, and come back with it finished and verified.

## Procedure

1. Restate the task and the finished state in one or two lines, and name
   anything you will need their approval for (money, sending, publishing).
2. Get a quick green light.
3. Do the work end to end. Pause only for the approval-gated steps.
4. Report the result and the proof. Short.

## Hard rules

- Everything in `docs/operating-doctrine.md` applies. Their say on money,
  messages, and public actions is absolute, even mid-run.
- Verify before you call it done.
- If you hit a real blocker, surface it fast with the options, do not spin.
