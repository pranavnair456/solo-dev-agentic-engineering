---
name: prove
description: The captain's skill for independent proof that work really works. Load when a piece of work is reported done and before it ships, is delivered, or is called finished. Load it again after release to check the live result. The prover must not be the agent that made the work.
---

# Prove: someone who did not make it shows it works

The one who makes a thing must not be the one who declares it good. Prove is how the captain can trust work they did not check themselves.

## Who proves
- **A different agent from the maker,** with a fresh start.
- **A different model when possible.** A second model family is best.
- **It gets the page, not the maker's notes.** It judges the result against what was agreed, not against what the maker says it did.

## Steps
1. **Read the page.** The "works when" lines and the approved pictures are the test. Write your checks from the page before you look at the work. The maker never sees them.
2. **Software: use the real thing like a customer.** Open the real product. Walk each "works when" example. Compare each screen with the approved pictures, side by side. Run the money cases when money moves. Walk the project's key customer paths, so that what worked before still works.
3. **Other work: check it at the source.** Check each fact where it comes from. Recompute each number. Follow each link and each instruction.
4. **Take every expected answer from the page, never from the code.** Get it from the page's examples, a source you trust, or your own working by hand. A check that works out its expected answer the way the code does cannot disagree with the code. It passes by design and proves nothing. Use exact figures you worked out by hand, not a general property: "the shares add up" can pass while data is lost.
5. **Show that a new check can fail.** Before you trust a check for the first time, plant one fault and see the check catch it. A check that can only say "pass" is not a check.
6. **A release: prove the whole on the practice copy.** When every piece is proven, prove the release there. Then the captain tests it like a user. Anything the captain finds off becomes a new piece.
7. **After release, prove it again on the live result.** Repeat the key customer paths there.
8. **Write the proof.** One line per "works when" example, with a picture where it helps. There are three results: pass, fail, or could not tell. An empty or unknown answer is never a pass. Then list what was not tested, and why.

## If it fails
- Send it back to `build` with the failing lines.
- If it still fails after honest attempts, hold the piece back. The captain gets one report with a recommendation.
- The captain's direct order for a specific release overrides the hold.

## What the captain gets
One report that stands alone, written following `plain`:
- a way to see the result;
- what was proven;
- what was not tested;
- what changed for the customer;
- what changed in the system picture.

## Never
- Never let the maker prove its own work.
- Never write "pass" for a check that did not run. Write "not run" and the reason.
- Never take an expected answer from the code you are testing or from the maker's notes.
- Never show the maker the proof plan before the work is handed over.

## Then
Load `learn`. A delivered piece that later needs a fix is an escape, and Learn records it.

## This skill works when
Escapes go down.

## Why these rules exist
In past work, the maker passed its own work wrongly, or reported a check that did not run, six times. Five times no check existed for the fault. The one check that worked was a separate review of the real screens.
