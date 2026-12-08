---
name: project-context-preflight
description: The captain's rule against lost context. Load before you plan, scope, start, resume or steer project work, before you write instructions for a helper agent, and before you answer "do we have / how do we use / what did we decide about X". Also load when the captain gives a new instruction, approval or stop.
---

# Project context preflight

Read earlier decisions and their sources before planning. Give those sources to each helper so the work carries forward what the captain already decided.

## 1. Read the source map first
- Each project has one source map: `.plans/source-map.md` in the project. It lists every record, plan and decision, with a one-line digest of each.
- Read its digest and the records that touch the task. Read those records in full, not only their titles.
- No source map yet? Build one before planning.

## 2. Plans inherit, they never start fresh
- Every plan has an **Inherited decisions** section. Each line cites its source path.
- A plan that narrows scope still inherits the product direction. A newer plan replaces only what it names.

## 3. Helper instructions carry the sources
- Every set of helper instructions has a **Sources** block: the source map and the records that bind this task.
- The helper writes a short acknowledgement before its first edit: one line per source, saying what it changes in the build.
- Read that acknowledgement before you accept the helper's first progress report. Missing or shallow: stop the helper and correct it.

## 4. Search everything before "not found"
Search every place records can live before you say a thing does not exist: the project's `.plans/` and docs, your agent's saved plans, past session transcripts, and any notes folders you keep. Use a full-text search (for example `rg -il`) across all of them.

## 5. Record authority in the same turn
- A new instruction, approval, deadline or scope change goes into the project's decision record, in the captain's words, in the same turn.
- Update the affected helper's instructions and the source map in the same turn.

## 6. Do not ask twice
- A direct instruction is the approval. "Implement" means do it; "plan" means plan only.
- Ask only for a new expense, a destructive or irreversible act, a security-sensitive act not yet covered, or a real fork. Ask all such questions in one batch, early.

## 7. A stop is a proven stop
A stop is done only when the helper's state proves it (its process is gone, or it exited). If not proven, say so and check again.
