---
name: bugfix
description: Fix a bug from its root cause with /bugfix <what's wrong> - reproduce it as a failing test, narrow it down one guess at a time, fix the cause, keep the test as the regression test - recorded as a bug ticket that ends ready-for-human. Use when something that was built or signed off is broken, throws, shows the wrong thing or is slow, for a Found note a build left, or to resume or redo a bug ticket with /bugfix <id>.
---

Load `workflow-files` (paths, ticket format, statuses, Next line), `interview` (how to ask and save) and `test-first` (the repro and regression test) first if they are not loaded. Skills in this set sit side by side: where one cannot be loaded by name, read `../<name>/SKILL.md`.

This step finds why something is broken before changing anything, fixes that cause and nothing else, and leaves a test that fails if the bug comes back. It never fixes on a guess and never marks a ticket `done`.

Forms:
- `/bugfix <what's wrong>`: a new bug.
- `/bugfix <id>`: resume a bug ticket at its first unticked item, after reading its `Tried:` lines. Reopened (Notes has `Reopened:`) → a `Fixed: <reason>` Agent item per reason not yet covered, each reproduced as a failing test first.
- `/bugfix`: the bug ticket in progress, else ask what is wrong.

## 1. Is it a bug for this step

- Broken in a ticket not yet `done` → it is that ticket's to fix: `Next: /next reopen <id> <what's wrong>`, then stop.
- Working as `feature.md` says, and the developer wants it different → a change, not a bug: `Next: /tickets tweak <what changes>`.
- A typo or one obvious line → fix it with no workflow, as the Trivial lane says.
- Otherwise a bug in done or existing code: carry on.

## 2. Reproduce

- Gather what is known: the developer's words, the feature's `feature.md` and code paths, logs and error output, recent `Found:` notes. Where git exists, read-only history (`log`, `blame`, a past version of a file) can show when it changed.
- Find the shortest way to make it happen, then write it as a failing test through `test-first`: the test must fail for the reason the developer sees.
- Ask only for facts the developer alone has (the steps, the device, the data, the account), in one round following `interview`.
- Not reproduced after that → write the ticket (section 3) with `Stuck: not reproduced` and what was tried, and stop with `Next: /bugfix <id> (after <the fact that is missing>)`. Never fix what you cannot see fail.

## 3. Write the bug ticket

As soon as the bug is reproduced, so a stopped session resumes from it.

- Home: the feature where the symptom shows, `existing` ones included; none fits → `misc`. No `index.md` → create it with that one row, as `/tickets tweak` does.
- `type: bug`, `status: in-progress`, `tdd: yes` when a test reaches the bug, else `no`.
- What to build: symptom, repro, and root cause once found.
- Agent checklist: `Original repro now passes`, `Regression test passes`, the behaviour each part of the fix restores, `Tests pass`, typecheck and lint. Human checklist: `<symptom> no longer happens` where the developer saw it.

## 4. Narrow down

One guess at a time. For each: what would be true if it were the cause, the cheapest check (a log line, a smaller input, a test, reading the code path), the result. Record each under Notes as `Tried: <guess> → <result>`, so a resumed session never repeats one.

- Stop at the root cause: why it breaks, not only where. A fix at the symptom (a null check over bad data, a retry over a race) is not a fix.
- Remove every temporary log and probe before finishing.
- Never run git commands that change the working tree or history; when `bisect` would find it fastest, give the developer the command.

## 5. Fix

- The smallest change at the cause, following `architecture.md` and the nearest code, no package `architecture.md` does not name, nothing that leaves the machine without a yes.
- What should happen is not in the docs → a decision, asked following `interview` with a ⭐, the answer written to `feature.md` Rules.
- The fix needs a new flow or more than one ticket of work → stop with the root cause in the ticket: `Next: /features <what it does>` or `/tickets tweak <what changes>`.
- The same cause elsewhere → `Found:` note, not fixed here.
- Tick each item when proven, as `workflow-files` says, and add every file to Changes. The repro test passing proves `Original repro now passes`; kept, it is the regression test.

## 6. Finish

Run the full suite, typecheck and lint. Every Agent item ticked and nothing failing that this fix caused → `status: ready-for-human`. Otherwise it stays `in-progress`.

Report the symptom, the root cause in a sentence, the fix, Changes, every `Found` and `Stuck` note, and the Human checklist. The Next line: `Next: /check <id>`, or `Next: /bugfix <id> (after <what the developer must do>)` when stuck.
