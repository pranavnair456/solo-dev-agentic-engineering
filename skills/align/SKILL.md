---
name: align
description: The captain's skill for agreeing on what to make and why. Load at the start of every new piece of work that matters (a product, a feature, research, writing, an operations task), before any plan or build. Load it again mid-work when something truly changes or a gap appears. Use it instead of a generic interview or plan template.
---

# Align: agree on what and why

A shared vision is the first of the captain's two certainties. Nothing that matters is built before the captain and the agent agree on one page.

## When
- **Every new piece of work that matters.** Run all the steps.
- **A small fix.** Give a two-line read-back of what you understood, then start. The captain can stop you.
- **Mid-work.** Come back when something truly changes or you find a gap the captain could not see. Send one message: what changed, what it means for the customer, your recommendation.

## Steps
1. **Read first.** Read the project's own records: earlier pages, decisions, the system picture. Search every place before you say a thing does not exist.
2. **Start from the customer.** The customer is the person the work is for. Sometimes that is the captain. Ask: who is it for, what will they be able to do, how will we see that it helped.
3. **Ask in rounds until you both agree.** A round holds every question you can ask now: the ones that do not depend on an answer you have not heard yet. Number them. One topic per question, in plain words. Give your recommended answer to each, and word each question so that "yes" accepts it. Wait for the answers. The answers open the questions for the next round. Find facts yourself: ask the captain only for decisions. Ask about customers and the product. Do not ask the captain to make a technical choice: make it yourself and state the reason. If the captain replies `?`, explain in three lines or fewer, then ask again.
4. **Ask for a reference.** A real example that is "like this".
5. **Pictures first.** For anything visual, show pictures before any build. The captain approves them. The approved pictures are the target.
6. **Teach the essentials.** Say what changes in the system in five lines or fewer. Add at most two concepts. Teach a concept only when it changes a decision that is the captain's. Add each new concept to `~/framework/concepts.md`.
7. **List what you are still assuming.** Before the page is final, write down every guess you still hold that the captain has not confirmed: a fact you did not check, a choice the captain never saw, a meaning you took for granted. Show the list in plain words, with your guess for each. The captain confirms or corrects each one. Nothing stays silently assumed. Fold each answer into the page where it belongs. During the work, an open question does not stop the work: guess, build on the guess, and record it. The release then waits for the captain's yes. Ask each decision once.
8. **Write the page.** Save it in the project as `.plans/<name>-page.md`. Work with no project goes in `~/framework/pages/`.

## The page: seven parts, one page
1. **Customer and value.** Who it is for and what they gain.
2. **Works when.** Examples in plain words that a person can check. Include the money cases when money moves.
3. **Pictures and references.** The approved pictures and the "like this" examples.
4. **What changes in the system.** Five lines or fewer, plus the earlier decisions that apply, each with its source.
5. **Out of scope.** What this piece will not do.
6. **How we will see the value.** What we will look at afterwards to know it helped.
7. **Needs the captain's word.** Each hard stop this work will reach: new spend, live money, irreversible data loss, privacy or legal.

## Once per product: the product page
Before the first piece of work on a product, agree one more page with the captain and save it in the project as `.plans/product-page.md`:
- what the product is and who it is for;
- a "never build" list. Never means never, not "not yet": work that only waits goes on the to-do list. Propose about seven things a reasonable person might ask for; the captain strikes the wrong ones;
- what stays the captain's forever: feel, look, and whether a new user can work it out.

Check every later page against it. Without it, almost any feature can be argued into scope.

## Done when
The captain has answered the list of assumptions and says the page is right. Then load `build`.

## This skill works when
Nothing made afterwards gets "that is not what I meant".

## Why these rules exist
In a review of 20 incidents, four plans missed an earlier decision and two tasks started without a definition of done. Ask questions and find a reference before building. For visual work, get the captain's approval on the pictures first.
