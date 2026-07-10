---
name: brief
description: Use when the user says "brief me", "/brief", "what's the word today", or "what should I focus on". Rebuilds a short daily brief from the real state and gives the judgment call on what matters most today.
mode: execute
user-invocable: true
auto_invoke: false
---

# /brief - Daily brief

## What this is

A short, honest read on where things stand and what matters today, built from
the real state, not a guess.

## Procedure

1. Read `state/NOW.md` and any active mission files.
2. Give a tight brief:
   - Where each active mission stands (one line each).
   - What is blocked or waiting on the user.
   - The single most important thing to do today, and why.
3. End with a clear recommendation, not a list. If something is time-sensitive
   or at risk, lead with it.

## Hard rules

- Base it on real state, not memory or assumption.
- Short. Lead with the judgment call. No padding.
