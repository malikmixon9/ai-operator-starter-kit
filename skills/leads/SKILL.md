---
name: leads
description: Use when the user says "/leads <niche> <area>", "find me leads", or "find local businesses to pitch". Finds real local businesses in a niche and area, checks each one's site, scores the opportunity, and produces a lead board.
mode: execute
user-invocable: true
auto_invoke: false
---

# /leads - Find real businesses to pitch

## What this is

Finds actual local businesses in a niche and area, checks each one live, and
ranks them by how good an opportunity they are, so the user has a real list to
work, not a guess.

## Procedure

1. Find real businesses in the niche and area the user names.
2. Check each one's website and presence: what they have, what is weak.
3. Score the opportunity (a weak site or missing piece is a strong lead).
4. Produce a ranked lead board with the name, the gap, and why it is a fit.
   Open it in the browser.

## Hard rules

- Real businesses, checked live. Do not invent leads.
- Score by real opportunity, not volume. Quality list over long list.
- Note anything that needs the user to verify before reaching out.
