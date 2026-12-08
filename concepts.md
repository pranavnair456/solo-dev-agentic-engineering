# Concepts the captain owns

This is the list of ideas the captain has already been taught, in plain words. It has two uses. Agents use its wording when they explain a word. The captain can read it any time to refresh a word. Even a word that is here still gets a short meaning the first time it appears in a message, and a word that is not here is explained or left out (see the `plain` skill). A concept is added only when it changes a decision that is the captain's. The `learn` skill keeps the list.

Each entry: the concept, then its meaning in two lines of plain words.

## How we work
- **The page.** The one-page agreement for a piece of work. Everyone builds from it, and the proof is checked against it.
- **Works when.** Plain examples on the page that a person can check. They define "done" before the work starts.
- **Maker and prover.** Two different agents. The maker builds. The prover, who did not build it, shows that it works.
- **Escape.** Delivered work that later needed a fix. Fewer escapes means the checks are getting better.
- **Assumption.** A habit or tool we have not proven. It stays only while evidence supports it.
- **Enforcer.** A check that runs by itself, so nobody has to remember the rule. Added only after a rule is broken twice.
- **Hard stop.** One of four things only the captain decides: new spend, live money, irreversible data loss, privacy or legal.
- **Release.** Several pieces of work that go to customers together. The captain plans it and tests the whole of it before it goes live.
- **Practice copy.** A full copy of the product that customers cannot see. A release is tested there first. Engineers call it "staging".
- **Signal.** Something the live product or its users tell us: an error, how people use it, feedback. A signal is a hint, not an order.
- **System picture.** One page that shows a product as a few boxes: what each does, and what the customer sees when it fails.

## Software basics
- **Repository.** The folder that holds a project's code and its full history of changes.
- **Clone.** To copy a repository to your machine. It only downloads; it runs nothing.
- **Commit.** One saved change in the history. It can be undone.
- **Push.** To upload your commits to a server such as GitHub. A plain push is a backup. It is not a release.
- **Pull request.** A proposal to add changes, made so that someone can review them first. A solo founder can work without them.
- **Hook.** A small program that runs by itself at a set moment, for example before every push.
- **Test gate.** The set of automatic checks that must pass before work moves on. Passing it does not prove the product works for a customer.
- **Licence.** The rules for using someone else's code. "MIT" allows use, copying and changes, if the copyright notice is kept.

## Agents
- **Model.** The AI that does the thinking. Stronger models cost more of the usage allowance.
- **Skill.** A short written way of working that an agent loads when it applies.
- **Fixed pipeline.** Steps written down in advance and followed the same way every time. It is predictable, but someone must design it.
- **Software factory.** A loop: customer signals feed planned work, agents build and check it, it ships, and the results feed the next plan.
