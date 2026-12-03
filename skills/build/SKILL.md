---
name: build
description: Build one ticket into working code with /build <id>, ticking each Agent checklist item as it works and moving the ticket to ready-for-human, or build without tickets with /build <feature> or /build <what to build>, which writes the one ticket the build needs first. Use to build or resume a ticket, to fix a reopened ticket, to build a feature straight from feature.md without splitting it, to build straight from idea.md or a description without planning features, or to answer the questions a stopped build asked.
---

Load `workflow-files` (paths, ticket format, statuses, Next line) and `interview` (how to ask and save) first if they are not loaded. Skills in this set sit side by side: where one cannot be loaded by name, read `../<name>/SKILL.md`.

This step turns one ticket into working code. Tests are `/test`'s: the build never writes, edits, skips or deletes a test, it only makes the ones named on its items pass. It never invents a decision, never builds outside the ticket, never ticks a Human item and never marks a ticket `done`.

Forms:
- `/build <id>`: build that ticket, or resume it.
- `/build <feature>`: the feature's in-progress ticket, else its first ready one; no tickets yet → section 2.
- `/build <what to build>`: work with no ticket and no feature → section 2.
- `/build`: the in-progress ticket, else the ready ticket `/next` would pick; no tickets anywhere and `idea.md` exists → section 2, from `idea.md`.

## 1. Pick the ticket

- Find the control folder from the root `AGENTS.md` `## Workflow` section (default `.workflow`), and the feature's home from `index.md`.
- `done` → say so and stop with `Next: /next`. `ready-for-human` → stop: it is the developer's turn, `Next: /next done <id>` (or `/next reopen <id> <reason>`).
- Blocked (a `blocked_by` ticket not `done`) → stop with `Next: /build <blocker>`, or the developer's sign-off when the blocker is `ready-for-human`.
- `index.md` `## Still to ask` has a `Resume with:` line for this feature → its tickets or scope are not settled. Stop with that command, unless the developer says to build anyway.
- A `design:` screen's `design.md` has `## Still to ask` → stop with `Next: /design <feature>`, unless the developer says to build without it.
- `type: bug` → bugs are fixed from their root cause: `Next: /bugfix <id>`.
- `tdd: yes` and an unticked item a test could reach names no test → its tests are not written yet: `Next: /test <id>`.
- A feature with `State: existing` and no ticket for this work → not built from here: `Next: /tickets tweak <what changes>`.
- A feature whose tickets are all blocked, `ready-for-human` or `done` → nothing to build: `Next: /next`.

## 2. No ticket yet: write one

Tickets were skipped (architect or idea → features → build, or idea → build). A build still needs a ticket: its checklists prove the work, its Changes feed `/check`, and its status lets `/next` and a new session follow along. Write one, without an interview.

- **Scope**, first that applies: the feature's `feature.md` and `design.md`; else `idea.md` (the v1 core flows, or the one the text names); else the text after `/build`.
- **No index row** for the work → add one, as `workflow-files` shapes it: a slug named after what is built (the app's name when it is all of v1), intent, home from the `## Workflow` pattern, `Screens`. Create `index.md` if missing.
- **The ticket**: the next number in the home's `tickets/`, `type: feature`, `status: ready-for-agent`, `blocked_by` only on tickets not yet done, written as `workflow-files` says. Its Agent checklist alone meets the coverage rule; with only `idea.md` or the text, every step of the flows being built and every Done when line it reaches.
- Bigger than one build session (more than one flow, or more than about ten Agent items) → say so in one line, with `/tickets <feature>` as the way to split it, and carry on. Ticking items as they land keeps a long build resumable.

Write the ticket before the gate, so the developer can read it.

## 3. Gate

Read the ticket, `feature.md`, the `design:` screens in `design.md` and their files in `<home>/design/`, `DESIGN.md`, `architecture.md`, `AGENTS.md`, `CONTEXT.md`, and the ADRs they link, as Reading and running in `workflow-files` says. Open items needed by /build go into this round.

List every value the ticket must show, store or produce, and every choice two builders would make differently: a provider, a package, a data shape, a limit, copy, what happens on failure. Each needs a source: those files, an ADR, or existing code that already does it. One without a source is an unmade decision: ask it, following `interview`, in one round with a ⭐ answer. Never guess it silently.

- No `architecture.md` and no code (idea → build) → the stack and the folder layout are round 1 questions, ⭐ from `idea.md` constraints and Parked. Write the answers to `architecture.md` `## Stack` and `## Structure`, so later builds follow them.
- A `design:` screen with no file in `<home>/design/` (the tool gave only a link, or the export is missing) and the tool in `architecture.md` `## Design` is reachable → fetch that screen by its In the tool id, read only (never generate, edit or send a prompt), save it to `<home>/design/` and add it to the screen's Files. Not reachable → a round 1 question: ⭐ connect the tool and run `/build <id>` again, or drop an image or the code into `<home>/design/`, or build from Must match alone with `Assumed: no design file for <screen>`.
- An answer goes into the doc that should have held it (`feature.md` Rules, `architecture.md` Patterns, `CONTEXT.md` following `glossary`), so `/check` compares the build with current docs.
- The developer says build anyway → take the ⭐ and record `Assumed: <choice> (<why>)` under Notes.
- Questions are saved under `## Still to ask` in the ticket, which stays `ready-for-agent` until they are answered; the next `/build <id>` re-shows them.

## 4. Build

- Set `status: in-progress` before the first change.
- Load the skills `AGENTS.md` names for this kind of work.
- New app, `architecture.md` has `## Setup` and the project does not exist → run those commands first, confirm the dev, test and lint commands run, then delete `## Setup`.
- Reopened (Notes has `Reopened:`) → add an Agent item per reason not yet covered, `Fixed: <reason>`, and build those first.
- Work down the Agent checklist, resuming at the first unticked item.
- An item that names a test (`/test` wrote it) → run it and see it fail, write the least code that passes it, then run it and the tests beside it. A test that contradicts the docs, or fails on its own setup → leave the item unticked, note `Stuck: <item>: <test> <why>`, and carry on.
- An item with no test → build it, then prove it without adding one: run it, typecheck.
- Tick an item (`- [x]`) the moment it is proven, not when the code is written. Add every file created or changed to Changes as you go, with a few words each.
- Code follows `architecture.md` Structure and Patterns (the new way where it says `Moving from`), then the nearest existing code. Names use `CONTEXT.md` terms.
- Screens: Must match lines are checklist items. Exported images and code from the design tool are reference only; the code follows `architecture.md` and `DESIGN.md`. Build from the files in `<home>/design/`, the approved version, never from the tool's current screen. No `design.md` → build from `feature.md` and `DESIGN.md`, else the UI library's defaults and the app's existing screens. The first UI ticket in a new app with no theme file creates it from `DESIGN.md` tokens.
- Only what the ticket asks. Nothing under Not doing. Something else broken or missing → leave it, note `Found: <what>` under Notes, and name it in the report as a `/tickets tweak` or `/bugfix`.
- A decision the gate missed comes up → stop that item and ask it as the gate does.
- An item that cannot be made to work here (a service down, a device needed, a key missing) → leave it unticked, note `Stuck: <item>: <why>`, and carry on with the rest.
- Never install a package `architecture.md` or the ticket does not name; that is a gate question. Never run deploys, migrations against shared data, or anything that leaves the machine without a yes.

## 5. Finish

Run the full test suite, typecheck and lint (commands from `AGENTS.md`, else `architecture.md`). Fix in the code what this ticket broke. A test that fails because the ticket changed the behaviour it checks, as the docs now say → never edit it: `Stuck: <test> checks the old behaviour`. Note anything that was failing before as `Found: <what> failing before this ticket` under Notes, so `/check` can tell the two apart.

Every Agent item ticked and nothing failing that this ticket caused → `status: ready-for-human`. Otherwise it stays `in-progress`.

## 6. Report

What was built in a line or two, the Changes list, every `Assumed`, `Found` and `Stuck` note, and the Human checklist the developer will run. The Next line:

- `ready-for-human` → `Next: /check <id>`, a fresh review before the developer signs off with `/next done <id>`. A ticked item a test could reach that names no test → `Next: /test <id>` instead, to add those tests first.
- Stuck on a test → `Next: /test <id>`, which fixes the test or confirms the code is wrong.
- Stuck otherwise → `Next: /build <id> (after <what the developer must do>)`.
