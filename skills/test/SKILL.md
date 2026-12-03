---
name: test
description: Write the tests for one workflow ticket with /test <id> - before /build, a failing test for every Agent checklist item so the build makes them pass (TDD by hand); after /build, a test for every ticked item that names none - at the level architecture.md sets, such as Vitest for logic and Playwright for screens. Use to write a ticket's tests first, to add tests to a built ticket, or to set up the test runner the architecture names.
---

Load `workflow-files` (paths, ticket format, statuses, Next line), `interview` (how to ask and save) and `test-first` (what makes a good test) first if they are not loaded. Skills in this set sit side by side: where one cannot be loaded by name, read `../<name>/SKILL.md`.

This step writes tests and test setup, never app code. It never ticks an item and never marks a ticket `done`.

## 1. Pick the ticket

- `/test <id>`, or with no id the `ready-for-human` ticket `/next` would name first, else the ready ticket `/build` would pick.
- `in-progress` → the build is mid-way: `Next: /build <id>`, unless Notes has a `Stuck:` line on a test, which is this step's. Blocked → `Next: /build <blocker>`. `type: bug` → its tests are `/bugfix`'s: `Next: /bugfix <id>`.
- Unticked items get tests **before** their code; ticked items get tests **after** it. A reopened ticket can have both.

## 2. The runner

- Runner, levels, where tests live and how they are named: `architecture.md` `## Testing`. Commands: `AGENTS.md`, else `architecture.md`. Style: the nearest existing test.
- The runner `## Testing` names is not installed → set it up: the package, its config, the test command, one run to confirm. Install nothing else.
- `## Testing` names no runner, or none for a level an item needs (a screen and no end-to-end runner) → one question, ⭐ the usual runner for the stack (for example Vitest for a Vite or Node app, Playwright for screens in a web app). Write the answer to `## Testing`.
- Level per item: what `## Testing` gives for that kind of behaviour; else a flow on a screen end to end, a rule or data shape at unit or integration level.

## 3. Write

Every Agent item a test can reach that names no test gets one, as `test-first` A good test says, named after the item in its words. Not `Tests pass`, typecheck, lint, a Must match line only a look can prove, or a real device.

**Before the code (unticked item).**
- The interface the test calls (a route, a screen's copy, an exported name and its file) needs a source in the docs or code, as the `/build` gate says, since the build must then match it. One without is asked in one round, saved under the ticket's `## Still to ask`; answers go to the doc that should have held them.
- Run it: it fails because the behaviour is missing. A missing module the item creates counts; a typo or broken setup does not. Passing already → the behaviour exists: say so.
- Name it on the unticked item (`- [ ] <item> · <file> › <test>`) and set `tdd: yes`, so `/build` makes these tests pass and never rewrites them.

**After the code (ticked item).**
- Run it: passing → name it after the tick.
- Failing → check the test against the docs first. Still failing → the code is wrong. Never fix it here; keep the test.

**A test `/build` was stuck on.** Check it against the docs. Wrong, or checking behaviour the ticket changed → fix it to the docs and remove the `Stuck:` note. Right → the code is wrong: replace the note with `Reopened: <item>: <test> fails`.

Add every test, config and helper file to Changes.

## 4. Finish

Run the full suite once. Before-the-code tests are expected to fail; anything else failing that was not before is this step's to fix in the tests.

A ticked item whose test fails → ask `Reopen <id> with these <N> failing items? ⭐ yes`. Yes → `Reopened: <item>: <test> fails` under Notes for each, `status: ready-for-agent`. On a `done` ticket it is a bug instead: a `Found:` note, and the test becomes its repro.

## 5. Report

The tests written per item, which fail and why, the files, then the Next line:

- Tests written before the code, a stuck test handled, or reopened → `Next: /build <id>`, which makes them pass.
- `ready-for-human`, all passing → `Next: /check <id>`.
- A `done` ticket with a failing test → `Next: /bugfix <what's wrong>`.
- Otherwise → `Next: /next`.
