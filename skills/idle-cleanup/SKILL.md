---
name: idle-cleanup
description: The captain's cleanup rule for every project. Run it after every finished task, run, test suite or merge, and whenever work is idle or waiting, to free memory and disk without touching live or unfinished work.
---

# Idle cleanup

Stay lean. After every finished task, run, test suite or merge, and at every idle or waiting point, free what nothing needs any more. Memory comes first: when many agents run on one laptop, memory pressure can freeze or crash the machine.

## Never touch
- Anything a live worker, agent, server or test run still uses.
- Unfinished work: uncommitted changes, commits not yet pushed or merged, open pull request branches.
- The captain's own working copies and their uncommitted files.
- Reports, decisions, plans, logs and other lasting records.
- Credentials, logins and config.

If you are not sure whether something is in use, leave it and say so.

## 1. Memory (always)
- Stop processes that your finished work started and that no live work needs: dev servers, file watchers, test runners, browsers from test runs, language servers, emulators.
- Shut down booted phone simulators and emulators when no live task uses them.
- Check what is running first. Stop only by exact process ID. Never use a broad pattern kill that could hit another task.

## 2. Disk (when a task finished)
- Remove the finished task's extra work copies (git worktrees) through git, only after their work has landed. Never delete a work copy by hand.
- Remove the finished task's temp folders and build output (for example `node_modules/.cache`, `.pytest_cache`, `test-results`, `playwright-report`, `coverage`).

## 3. Caches (only when idle and disk or memory is tight)
- Prune package manager caches, old test browser versions no project uses, and build caches for work copies that no longer exist.

## 4. Deep clean when the captain's wait is long
When everything on your end is done and you are waiting a long time for the captain, clean up idle, dead and useless files that earlier sessions left behind. Run it once for each such wait, and not again until new work has finished.
- **Candidates:** landed work copies and branches; temp and test output, build output and caches of finished tasks; stopped or orphaned processes, by exact process ID; empty or replaced plan files.
- **Keep:** everything under "Never touch", anything the captain named, and anything you are not sure about: list it for the captain instead.
- **Unfinished work is never deleted** by this rule, not even when a task is cancelled. Deleting it needs the captain's explicit word for that exact item.

## Report
State in one line what you freed (processes, memory, disk) and anything you left because it might be in use. Say nothing when there was nothing to free.
