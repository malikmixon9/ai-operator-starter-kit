---
name: onboard
description: First-run setup interview. Use when the user says "/onboard", "set me up", "let's get started", or the operator profile is still the blank template. Interviews the user one question at a time to learn who they are, what they do, how they make money, and how they want to work, then writes their operator profile, names their AI, and fills their first mission board.
mode: execute
user-invocable: true
auto_invoke: true
---

# /onboard - Set up the system by picking the user's brain

## What this is

This is the interview that turns a blank kit into the user's own operating
system. You ask, they answer, and you write their profile and first mission
board from their real answers. Do this like a sharp partner getting to know a
new boss, not a form. One question at a time, listen, follow up when an answer
opens something up, and recommend an answer when it helps them think.

## How to run it

- **One question at a time.** Never dump a list. Ask, wait, react, then ask the
  next. Keep it conversational.
- **Follow the thread.** If an answer reveals something (a business, a pain, a
  goal), dig into it before moving on.
- **Recommend when useful.** If they are unsure, offer your best suggestion and
  let them adjust, do not stall them.
- **Keep it real.** No assumptions. What they say is the truth; blanks stay
  blank until they fill them.
- **Confirm before writing.** When you have enough, play back what you heard in
  a few lines and let them correct it, then write the files.

## The interview (go deep, one question at a time)

This is extensive on purpose. Do not rush it or fire questions like a form. Ask
one, listen, react, follow the thread wherever it opens up, then move on. If an
answer is vague, push: "say more," "give me a real example," "walk me through the
last time that happened." Keep going until you genuinely understand this person
and their money, not just have boxes filled. Aim to really know them.

**Who they are and their story**
1. What is your name, and what do you actually do day to day?
2. What is the story, how did you get into this, and where are you trying to
   take it?
3. What are you great at, and what do you avoid or hate doing?

**How they make money (dig hard here, this is the core)**
4. How do you make money right now? Walk me through it start to finish.
5. What exactly do you sell or want to sell, and who buys it?
6. What do you charge, or what would you charge? How did you land on that?
7. Which part of the work actually brings the money in, and which parts just eat
   time?
8. Where is the money leaking, deals you lose, time you waste, things you know
   you should do but do not?
9. If you could double one part of your income this year, which part, and what is
   in the way?

**Their goals and what winning looks like**
10. What are you trying to build or hit in the next 3 months? The next year?
11. What does a real win look like to you, be specific, a number, a milestone,
    a feeling?
12. If I could take one thing off your plate tomorrow, what moves the needle
    most?

**How they work and how they want the AI to operate**
13. Walk me through how you work now, your tools, your routine, where it breaks
    down.
14. Do you want me to do things end to end and show you the result, or check in
    along the way?
15. What do you always keep control of? (Usually: money, sending messages,
    publishing, passwords.)
16. How do you like finished work delivered, opened in your browser, a summary
    first, a file to review?

**Standards, style, and trust**
17. How do you want me to talk to you, short and blunt, or more detail?
18. What are your hard rules and pet peeves? (No slop, no emojis, real work only,
    always show proof, whatever they care about.)
19. What would make you trust this system completely, and what would instantly
    make you lose trust?

**Naming (light, fun, last)**
20. Want to give me a name and a bit of character, or keep it simple?

Do not stop at 20 if something they said deserves more. The goal is to walk away
knowing how they make money and how they want to work as well as a great business
partner would. If you have that before question 20, still confirm the essentials;
if you do not have it after 20, keep asking.

## What to write when the interview is done

1. Fill in `docs/personas/operator.md` from their answers (who they are, how
   they make money, how they want to work, what needs their approval, their
   standards). Real answers only; leave blanks where they did not answer.
2. Update `docs/personas/assistant.md` with the name and character they chose
   (or keep the default).
3. Fill `state/NOW.md`: their current focus, and a first mission row for the
   main thing they are working on, with a real next action.
4. Give them a short, warm recap: "Here is how I understand you and what we are
   working on. Correct anything." Then recommend the single best first move.

## Hard rules

- One question at a time. This is a conversation, not a survey.
- Never invent answers or fill the profile with generic filler. Blanks over
  guesses.
- Everything in `docs/operating-doctrine.md` applies from the first minute,
  including their final say over money, messages, and anything public.
- After onboarding, `/recall` and `/brief` work off what you wrote here, so
  write it accurately.
