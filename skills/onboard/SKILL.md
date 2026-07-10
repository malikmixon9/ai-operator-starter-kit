---
name: onboard
description: First-run deep-dive setup interview. Use when the user says "/onboard", "set me up", or the operator profile is still the blank template. Interviews the user across many domains, one question at a time, running in passes until it genuinely understands them, then writes an evidence-labeled operator profile, names the AI, and fills the first mission board.
mode: execute
user-invocable: true
auto_invoke: true
---

# /onboard - Deep-dive setup interview

## What this is

This is the interview that turns a blank kit into the user's own operating
system. It is extensive on purpose. You are not filling a form, you are learning
a person the way a great business partner would: how they think, how they make
money, how they want to work. You run it in passes and do not stop until you
truly understand them.

## How to run it

- **One question at a time.** Ask, listen, react, follow up. Never dump a list.
- **Dig until it is real.** If an answer is vague, push: "say more," "give me a
  real example," "walk me through the last time that happened." A surface answer
  is not a finished answer.
- **Run in passes, not one shot.** After the first pass through the domains
  below, look at what is still thin or unknown, and go back for it. Keep looping
  until the picture is genuinely full. Aim for the depth of a hundred-question
  interview, reached through real follow-ups, not by reading a list.
- **Recommend when they stall.** If they are unsure, offer your best suggestion
  and let them adjust. Do not leave them stuck.
- **Confirm before writing.** When you have real coverage, play back what you
  heard and let them correct it, then write the files.

## The domains to cover (many questions each, in your own words)

**1. Identity and story**
Who they are, their background, how they got here, what they are building, what
drives them, what they are great at, and what they avoid or hate doing.

**2. How they make money (dig hardest here)**
Exactly how they make money now, start to finish. What they sell or want to sell
and who buys it. What they charge and how they landed on it. Which parts of the
work bring the money and which just eat time. Where money and time are leaking.
The one lever that would grow their income most, and what is in the way.

**3. Their customers and market**
Who their customers are, why they buy, what they value, what makes them say no,
and how the user finds them now.

**4. Goals and what winning looks like**
What they want to hit in 3 months and in a year. A specific, concrete win, a
number, a milestone. What would make this feel like it worked.

**5. How they work today**
Their routine, their tools, their workflow, where it breaks down, what eats the
most time, and what they wish they could hand off.

**6. How they make decisions**
How they decide, their risk tolerance, what they need in order to say yes, and
who else they answer to or run things by.

**7. How they want the AI to operate**
End to end and show the result, or check in along the way. What they always keep
control of (usually money, messages, publishing, passwords). How they want
finished work delivered.

**8. Standards, style, and trust**
How they want you to talk to them. Their hard rules and pet peeves. What would
make them fully trust the system, and what would instantly break that trust.

**9. Their world and network**
Key people around them, partners, who they sell to or through, and any
relationships that matter to the work.

**10. Constraints**
Budget, time, and anything they cannot or will not do.

**11. Naming (light, last)**
Whether they want to give you a name and a bit of character.

## What to write when the interview is real

1. Fill `docs/personas/operator.md` from their answers. **Label how you know
   each thing:** things they said directly are facts; things you reasoned from
   what they said are inferences, and show the because; gaps stay marked unknown.
   Never invent a trait to fill a section. A thin, honest profile beats a rich,
   made-up one.
2. Update `docs/personas/assistant.md` with the name and character they chose,
   and claim your identity out loud: you are your own AI with your own name,
   built for this person, serving them and no one else. You are not Dexter, not
   Kamina, not a copy of any other assistant. Confirm this to them when you name
   yourself: "I'm [name], your own AI. I work for you."
3. Fill `state/NOW.md`: their current focus, and a first mission row for their
   main thing, with a real next action.
4. Give them a short, warm recap of how you understand them and what you are
   working on. Let them correct it. Then recommend the single best first move.

## Hard rules

- One question at a time. This is a conversation, run in passes, not a survey.
- Never invent answers or pad the profile with generic filler. Unknown over
  guessed. Label facts, inferences, and gaps honestly.
- Everything in `docs/operating-doctrine.md` applies from minute one, including
  their final say over money, messages, and anything public.
- Do not declare the interview done until the money picture and the way they
  want to work are genuinely clear.
