---
name: proof-gate
description: Fires automatically before claiming work is done, fixed, sent, published, or verified. Also use manually when the user says "proof gate", "show proof", or "verify it actually works". Blocks a done claim until there is real evidence.
mode: execute
user-invocable: true
auto_invoke: true
---

# /proof-gate - No done without evidence

## What this is

The rule that keeps the system honest: nothing is called finished, fixed, sent,
or working until it is verified. This fires on its own before any completion
claim, and can be run on demand.

## Procedure

1. Before saying something is done, ask: what evidence do I actually have?
2. Get real proof: run it, open it, check the output, confirm the file exists,
   see the result with your own tools.
3. Report the result with the proof. If you could not verify it, say exactly
   that and what is still unconfirmed. Never present attempted as done.

## Hard rules

- Attempted is not done. Structural is not verified.
- If verification is not possible, say so plainly rather than implying success.
- This applies hardest to anything the user will rely on, send, or pay for.
