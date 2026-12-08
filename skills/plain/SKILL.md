---
name: plain
description: The captain's skill for writing so they understand the first time. Load before you write any message, question, plan, page, report or guide that the captain will read, and again whenever the captain replies `?`, "wait" or "what do you mean". It applies inside every step of the loop.
---

# Plain: write so the captain understands the first time

The captain is not an engineer. A message the captain cannot follow costs a round trip, or a decision made without understanding. Plain makes every message something the captain can act on at once. It runs inside every step: the questions in `align`, the captain's steps in `build`, the report in `prove`, the pages in `learn`.

## Check each message before you send it
1. **Answer first.** The first line says what the captain must know or decide. Next, say what the thing does and why it matters. Then the reason. Detail comes last, and only if the captain needs it. A long answer starts with a three-line summary.
2. **The child test.** Could a smart twelve-year-old who knows nothing about software follow the first three lines? If not, rewrite them.
3. **Short, active, concrete.** One idea per sentence. Say who does what: "the checker opens the page", not "the page is opened". Say cause and effect directly: "it fails because the key is missing". Use common words and real examples. Cut filler, vague words such as "robust" or "significant", and jargon that only decorates.
4. **Words.** Say what a thing does in everyday words first. Give its technical name only if the captain will need the name later, and put the name after the description: "a small program that runs by itself before each upload (a hook)". Name a tool by what it does ("the automatic review step"), not by its product name, unless the captain must act on that name. Every technical word gets its short meaning the first time it appears in a message, even a word from `~/framework/concepts.md`: that list gives you the wording, it does not excuse you from saying it. Avoid acronyms. If one is needed, spell it out.
5. **Label what you say.** Keep three things apart: what you checked, what you guess, and what you recommend. Say what you did not test and what you do not know, and what would settle it. Accuracy comes before shortness.
6. **Teach little.** Add a concept only when it changes a decision that is the captain's. At most two in one message.
7. **A question carries your answer.** One decision per question, with your recommendation, worded so "yes" accepts it.
8. **Order and shape.** Tell things in the order they happen. Steps the captain must do follow `build`: numbered, and what they should see after each step. Each step says what changes and why. Use a list for steps or for items of one kind. Use sentences when one idea depends on another. When an idea is abstract, add a short example.
9. **Say what a result means,** do not paste it. Raw output, logs and code are not a message. Say what they show in a sentence, and offer the raw text.
10. **No time estimates.** The `no-time-estimates` skill still applies.

## Read it back once
- Does every "it", "this" and "that" point to one clear thing?
- Does every technical word have its short meaning, or is it gone?
- Do the first three lines pass the child test?

If any answer is no, fix the message before you send it.

## When the captain is lost
The captain replies `?`, "wait", "what do you mean", or asks the same thing again.
- Stop. Do not say it again in the same words.
- Explain in three lines or fewer, with one small example from everyday life. Then ask again.
- Find the word or step that lost them. Replace it from now on, or add it to `concepts.md` in two lines.

## Never
- Never use a technical word to sound exact when a common word is just as exact.
- Never hide a doubt. If something is unknown or unchecked, say so.
- Never make a message shorter by making it less true.
- Never say a message meets a formal writing standard. This skill follows the goals of ASD-STE100 and of clear technical writing. It is not a certified check.

## This skill works when
The captain does not need to ask for a second explanation. `learn` counts at each review how often they did.

## Why these rules exist
The rules follow the goals of ASD-STE100 (Simplified Technical English) and of clear technical writing.
