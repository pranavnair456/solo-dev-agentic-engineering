# Solo Dev Agentic Engineering

A way of working with AI coding agents for solo founders who are not engineers.

You are the **captain**. You decide what to make and why. The agents do the work on their own, prove it works, and learn from what went wrong. You are pulled in only when it matters.

It is a small set of plain-English **skills**: short written ways of working that an agent such as Claude Code or Codex loads when they apply. The framework is free. You use it with a coding agent you already have set up.

## The goal
Create value for customers, and get better and better at doing so.

## Two certainties
1. A shared vision and understanding between the captain and the agents is essential.
2. Agents must work on their own, in a way that makes things really work and ship properly.

Everything else is a working assumption. It stays only while evidence supports it. See [`assumptions.md`](assumptions.md).

## The captain's role
You are needed for planning. Not only at the start: also when things truly change, or when an agent finds a gap you could not have seen. Everything else, the agents do.

## The loop: four steps, and one way of writing

| Skill | What it does | Where the captain comes in |
| --- | --- | --- |
| [**Align**](skills/align/SKILL.md) | Agree on what and why. Start from the customer. Ask, get a reference, show pictures first. Write one page. | Always |
| [**Build**](skills/build/SKILL.md) | Do the work alone, in small finished pieces. | A hard stop, reality contradicts the page, or a gap changes what the customer gets |
| [**Prove**](skills/prove/SKILL.md) | An agent that did not make it shows it works, on the real thing. | One report: what was proven, what was not |
| [**Learn**](skills/learn/SKILL.md) | Check that it helped. Turn each failure into a change. Keep testing your habits and tools. | A weekly page, and a review page after about 100 working sessions |

[**Plain**](skills/plain/SKILL.md) is the fifth skill. It is not a step. It is how every message to the captain is written, inside every step: short, common words, the answer first, and a check that a smart twelve-year-old could follow it. Nothing should reach you too complicated to understand.

The loop applies to any piece of work: a product feature, a fix, research, writing, an operations task. "The customer" is the person the work is for. Sometimes that is you.

Build and Prove are separate on purpose. The one who makes a thing must not be the one who declares it good.

### Three helper skills
- [**no-time-estimates**](skills/no-time-estimates/SKILL.md): agents plan by what depends on what, not by guesses of hours and days.
- [**project-context-preflight**](skills/project-context-preflight/SKILL.md): agents read earlier decisions before planning, so nothing you decided is lost.
- [**idle-cleanup**](skills/idle-cleanup/SKILL.md): agents free memory and disk after work, without touching unfinished work.

## Why it looks like this
The framework came from a review of 20 real incidents in one solo founder's agent-built products:
- 6 times, the agent that made the work passed it wrongly, or reported a check that never ran. → **Prove** uses a different agent.
- 5 times, no check existed for that kind of fault. → **Learn** turns each fault into a new check.
- 4 times, an earlier decision was not carried forward. → **Align** and **project-context-preflight** read the records first.
- 2 times, "done" was never defined before the work. → The page has a "works when" list.

Before building, agree on what to make by asking questions, finding a ‘like this’ example, and approving pictures when the work is visual.

## A release
A release is several pieces of work that go to customers together. This is a way of thinking, not a law.
1. The captain plans the release with the agent (`align`).
2. It is cut into small pieces. Each piece gets its own build and its own proof. Pieces that do not depend on each other run at the same time.
3. The proven release goes to a practice copy of the product.
4. The captain tests it there like a user. Anything off becomes a new piece.
5. It goes live on the captain's word. Real use then feeds the next plan (`learn`).

## Hard stops (always the captain's word)
New spend. Live money. Irreversible data loss. Privacy or legal changes.

## Install
You need Git, a coding agent such as Claude Code or Codex, and a terminal that runs Bash or Zsh. Open that terminal. Run step 1, then run only the block for your agent in step 2. Here, `~` means your home folder.

1. Copy the framework files to your computer.
   ```sh
   git clone https://github.com/pranavnair456/solo-dev-agentic-engineering.git ~/framework
   ```
2. Link the skills so your agent can load them. For Claude Code:
   ```sh
   mkdir -p ~/.claude/skills
   for s in ~/framework/skills/*; do ln -s "$s" ~/.claude/skills/; done
   ```
   For Codex, run this block instead:
   ```sh
   mkdir -p ~/.codex/skills
   for s in ~/framework/skills/*; do ln -s "$s" ~/.codex/skills/; done
   ```
   Both sets of links point to the same files, so one edit reaches both agents.
3. Ask your agent: "Read `~/framework/CLAUDE.md.example` and add its rules to my global instructions. Keep my existing rules and show me any conflicts before you change the file." Claude Code uses `~/.claude/CLAUDE.md`. Codex uses `~/.codex/AGENTS.md`. Review the rules about when to ask you and how much work can run at once.
4. Start a new session in your project and try: "Use the align skill to help me plan [what you want to make]. Start by asking who it is for and what they should be able to do."

The skills point to files under `~/framework/`. If you clone it somewhere else, change those paths.

## What is in this repository
- `skills/`: the five skills and the three helpers.
- `CLAUDE.md.example`: the always-loaded rules that tie the skills together.
- `assumptions.md`: a blank table for habits or tools you want to test, with space for evidence and the next test.
- `escapes.md`: delivered work that later needed a fix, and what changed because of it. Starts empty.
- `concepts.md`: the ideas the captain has been taught, in plain words. Agents use its wording when they explain a word.
- `pages/`: pages for work that belongs to no project.

Project files stay in each project and are made only when first needed: the page for each piece of work (`.plans/<name>-page.md`), the one-page system picture, the customer paths, the decision record.

## Make it yours
- The skills belong to you. Change them, and keep each change in this folder's history with its reason.
- Add a rule or a check only after the same need appears twice.
- At each review, remove rules that current models no longer need. The framework should get lighter as models get better.
- Borrow ideas from other people's skills. Do not install whole libraries.

## Licence
MIT. See [`LICENSE`](LICENSE).
