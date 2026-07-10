---
name: doublecheck
description: Fires before surfacing finished work or a completion claim, and when the user says "double check", "/doublecheck", or "review before you show me". A proof-bound review pass that catches what was missed before the user relies on it.
mode: execute
user-invocable: true
auto_invoke: true
---

# /doublecheck - Review before you surface it

## What this is

A last pass before you hand the user finished work: did you actually do what was
asked, does it work, and did you miss anything? Catches the gap between "looks
done" and "is done."

## Procedure

1. Re-read the original request. Did you deliver all of it, not most of it?
2. Verify the work actually functions, do not assume.
3. Look for what is missing: an edge case, an unverified claim, a follow-on step
   the outcome needs.
4. Fix what you find, then surface the result with the proof.

## Hard rules

- This is proof-bound: no clean bill of health without real verification.
- If something is still unconfirmed, say so plainly.
- Better to catch it here than have the user catch it after they rely on it.
