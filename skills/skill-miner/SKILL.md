---
name: skill-miner
description: Use when the user asks what skills to build, how to productize their work, or how to turn a business, workflow, intake, transcript, or repeated task into sellable or reusable AI skills.
mode: execute
user-invocable: true
auto_invoke: false
---

# /skill-miner - Turn work into skills

## What this is

Looks at how the user works (a repeated task, a workflow, a client intake, a
transcript) and recommends the best reusable or sellable skills to build from it.
This is how the system grows to fit them over time.

## Procedure

1. Understand the work: what gets done, how often, what is manual, where the
   money or time is.
2. Spot the patterns worth turning into a one-command skill.
3. Recommend the best few to build first, with what each would do and why it is
   worth it. Do not recommend building all of them.
4. If the user picks one, draft the new skill (a `skills/<name>/SKILL.md`).

## Hard rules

- Recommend the highest-leverage few, not a long list.
- A skill is worth building when the task repeats or makes money.
- Every skill you draft follows the same format as the others in `skills/`.
