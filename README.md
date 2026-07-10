# AI Operator Starter Kit

A clean, Claude-only starting point for building your own AI operating system,
the same kind of setup that powers a real one-person business, minus anyone
else's private data.

This is not a chatbot. It is a system that gives your AI a stable identity, a
memory that survives across days, a set of reusable skills (slash commands), and
a way to pick up exactly where you left off. Out of the box it knows nothing
about you. The first thing it does is interview you to learn how you work and
how you make money, then it writes your own operator profile and gets to work.

## What is inside

- `CLAUDE.md` - the boot file. When Claude Code starts here, it reads this and
  becomes your operator.
- `SETUP.md` - step-by-step first-time setup (accounts, install, first run).
- `docs/personas/` - who you are (the operator) and who your AI is. Filled in by
  the onboarding interview.
- `docs/` - the behaviors and rules your AI follows (plain English, proof before
  done, your final say on anything that spends money or goes public).
- `state/` - your live memory. `NOW.md` is the front door: current focus, what
  happened last, what is next.
- `skills/` - the reusable commands. The big one is `/onboard`, the interview
  that sets up your whole system by picking your brain.

## First run

1. Read `SETUP.md`.
2. Start Claude Code in this folder.
3. Say `/onboard` and answer the questions. That builds your system around you.

Built from a working system and stripped to a clean slate for you to make your
own. Claude-only by design.
