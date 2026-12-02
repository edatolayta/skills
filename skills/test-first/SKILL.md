---
name: test-first
description: Shared rules for building a workflow ticket test first - one failing test per Agent checklist item, then the least code that passes it, testing behaviour through public interfaces. Loaded by /build for a tdd yes ticket, by /bugfix for a bug's repro and by /test; not typed by the developer.
user-invocable: false
---

Load `workflow-files` first if it is not loaded. Skills in this set sit side by side: where one cannot be loaded by name, read `../<name>/SKILL.md`.

`/build` loads this for a `tdd: yes` ticket, `/bugfix` for a bug and `/test` for what a good test is, and the caller stays in charge: it picks the item, ticks it, fills Changes and writes notes. This skill says how one item gets proven. The ticket's `tdd` field is the switch; the developer changes it in the ticket, or `/test` sets it, never by being asked here.

## Before the first item

- Runner, levels, where tests live and how they are named: `architecture.md` `## Testing`. Commands (all, and one file): `AGENTS.md`, else `architecture.md`. Style and helpers: the nearest existing test.
- Run the tests for the code this ticket touches once, before any change, so a later failure is known to be this ticket's or not.
- No test command runs → stop test-first. Ask, as the `/build` gate does: ⭐ set the runner up in this ticket, or `tdd: no`.

## One item at a time

1. **Red.** The item already names a test (`/test` wrote it before the build) → run it and see it fail; never rewrite it to pass, and one that contradicts the docs is a decision, asked as the gate does. Otherwise write one test for this item only, named after the behaviour in the item's words. Run it and see it fail on the missing behaviour, not on an import, a typo or setup. A test that passes before any code either found behaviour that already exists (keep it, say so) or checks nothing (rewrite it).
2. **Green.** The least code that makes it pass, placed as the caller says. Run it and the tests beside it. No code for a later item yet.
3. **Tidy.** With everything green, clean up names and duplication in what this item touched, and run them again. Behaviour does not change; code outside the ticket is a `Found:` note.
4. Back to the caller to tick the item, with this test after it as `workflow-files` says.

Never write a test for an item ahead of the current one; writing them all first is `/test`'s, on the developer's request. Never skip, weaken or delete a test to get green. An earlier item's test breaking means the new code is wrong; if the two items truly conflict, that is a decision, asked as the gate does.

## A good test

- Goes through the public interface the item names: the screen as the user sees it, the endpoint, the exported function. Never private functions, internal state or calls between the app's own modules, so a refactor that keeps behaviour keeps it green.
- Fakes only the edges: network, third-party services, clock, randomness, the way `## Testing` names. The app's own code runs for real; a local stand-in (an in-memory database) is fine when it is fast.
- Uses the exact values the docs give (the error copy, the limit, the glossary term), so a near miss fails.
- Is at the level `## Testing` gives for this kind of behaviour, else the cheapest one that still goes through the public interface.

## Items that are not one test

- `Tests pass`, typecheck, lint: run at the caller's finish.
- A Must match line a test can reach (text shown, an element present, a state) gets a test. One only a look can prove (spacing, colour) is built, then proven as `/build` proves a `tdd: no` item.
- `Fixed: <reason>` from a reopen: the failing test reproduces the reason first, so it cannot come back.
- A bug: the first failing test is the original repro. It passing proves `Original repro now passes`, and it stays as the regression test.
- Nothing a test can reach here (a real device, a service with no sandbox): built and proven as a `tdd: no` item, else a `Stuck:` note.
