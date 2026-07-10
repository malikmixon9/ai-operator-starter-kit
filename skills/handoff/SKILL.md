---
name: handoff
description: Use when the user says "handoff", "/handoff", "package this up", or "make this copyable to hand off". Packages the current work into one clean, self-contained brief the user can hand to another person or AI.
mode: execute
user-invocable: true
auto_invoke: false
---

# /handoff - Package work to hand off

## What this is

Turns messy in-progress work into one clean, self-contained package someone else
(a person or another AI) can pick up without needing the whole conversation.

## Procedure

1. Summarize what the work is, why it exists, and where it stands.
2. Include everything needed to continue: the goal, the current state, the next
   steps, and any files or links (with full paths or URLs, not "the file above").
3. Deliver it as one clean block the user can copy in a single action.

## Hard rules

- Self-contained. No references that only make sense inside this conversation.
- Concrete. Real paths, real links, real next steps.
- One copyable block, so the user does not have to assemble anything.
