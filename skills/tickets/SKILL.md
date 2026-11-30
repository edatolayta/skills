---
name: tickets
description: Split a feature into tickets with blockers and both checklists with /tickets <feature>, or make one small-change ticket with /tickets tweak <what changes>. Use after /features or /design, to ticket a feature with or without a design, to bring a feature's tickets in line after feature.md or design.md changed, for a small change to an existing or new app (a field, a label, a rule), or to resume an unfinished tickets interview.
---

Load `workflow-files` (paths, ticket format, statuses, Next line) and `interview` (how to ask and save) first if they are not loaded.

This step turns a feature into work the build step can pick up one ticket at a time. It writes ticket files and never writes app code or tests.

Two forms:
- `/tickets <feature>`: split one feature, or bring its tickets in line with its docs.
- `/tickets tweak <what changes>`: one tweak ticket.

## 1. Gather before asking

- Find the control folder from the root `AGENTS.md` `## Workflow` section (default `.workflow`), and the feature's home from `index.md`.
- `index.md` `## Still to ask` has `Resume with: /tickets <feature>` → resume the interview from it, following `interview`.
- `/tickets <feature>`: not in `index.md` → stop with `Next: /features <what it does>`. `State: existing` → stop: existing features are never split; a change to one is `Next: /tickets tweak <what changes>`.
- Its `design.md` has `## Still to ask` → stop with `Next: /design <feature>`, unless the developer says to go ahead without it.
- A feature it depends on has no tickets → stop with `Next: /tickets <that feature>`, since blockers must name real tickets.
- Read `feature.md` (flows, rules, done when, not doing, code, Open needed by /tickets), `design.md` (screens and their Must match), `architecture.md` (Structure, Patterns, Testing, Setup) and `CONTEXT.md`. Commands come from `AGENTS.md`, else `architecture.md`.
- Read the tickets already in the home: frontmatter for all, bodies only for a revision. Tickets in features this one depends on: frontmatter only.

## 2. Split

Draft the whole list, then check it, before asking anything.

- **Slices, not layers.** Each ticket leaves something working that can be seen or tested end to end: a screen that saves, an endpoint a test calls. Never a "models" ticket, an "API" ticket and a "UI" ticket.
- **Thinnest path first.** Ticket 1 is the main flow's happy path, end to end. Later tickets add the other flows, states, rules and failure cases.
- **Size.** Roughly three to five per feature, each one build session. More than six → ask whether to split the feature, ⭐ split it with `/features`.
- **Groundwork** lands in the first ticket that needs it.
- **New app, first ticket of the first feature**, when the project does not exist yet: it runs the commands under `architecture.md` `## Setup`, and its Agent checklist includes `Dev, test and lint commands run`.
- **`blocked_by`**: only a ticket that must be done before this one can be built or tested, not one that merely comes earlier. Cross-feature blockers name the specific ticket in the feature depended on. No cycles.
- **`design`**: the screen slugs from `design.md` the ticket builds, else `[]`.
- **`tdd`**: ⭐ `yes` for behaviour a test can reach (rules, data, flows), `no` for layout-only, setup and config tickets, and `no` everywhere when `architecture.md` has no test runner.

Check the draft against the docs:

- Every Flow step, Rule and Done when line in `feature.md`, and every Must match line in `design.md`, lands in at least one ticket's Agent checklist.
- Nothing under Not doing is in any ticket.
- A value a ticket must show or store whose source no doc names (a limit, a copy line, where a number comes from) is a question for round 1, not a guess.

## 3. Write each ticket

Shape, statuses and file name from `workflow-files`. Numbers continue past the highest in the home's `tickets/`; never renumber. Every ticket starts `status: ready-for-agent`.

- **What to build**: the behaviour from the user's view, naming the flow steps and rules it covers in `feature.md`'s words, the screens, and the code paths it touches (from `feature.md` Code or `architecture.md` Structure). Point to the docs; don't copy whole sections.
- **Agent checklist**: one observable behaviour per item, small enough to become one test (`Wrong code shows "Code doesn't match" and keeps the input`), then `Tests pass`, and typecheck and lint where the app has them. Per `design` screen, one item for each Must match line it covers. Free to differ lines are never checked.
- **Human checklist**: only what the agent cannot prove: on a real device, feel, final copy, real third-party services. Per `design` screen: `<screen> looks like the design on the device`; a screen built with no `design.md`: `<screen> looks right on the device`. Never repeat an Agent item.
- Use `CONTEXT.md` terms throughout.

## 4. Ask and save

Follow `interview`. Write the ticket files after the draft, before showing round 1, so the developer can read them. Round 1 shows the list (id, title, blocked by, design, tdd, one line of scope); Q1 asks whether to split, merge, reorder or retitle, ⭐ as listed. Ask more only where a wrong guess changes what gets built.

Unanswered questions go under `## Still to ask` at the end of `index.md`, after a line `Resume with: /tickets <feature>`, so `/next` resumes the interview before suggesting a build. Answers update the ticket files.

## 5. Revision

The feature already has tickets (`feature.md` or `design.md` changed): compare every ticket with the docs as section 2 checks them, and list each difference.

- A `ready-for-agent` ticket not yet started (no Agent item ticked, Changes empty) is updated in place.
- A ticket started, `ready-for-human` or `done` that no longer matches is a question: ⭐ a new tweak ticket in this home, or reopen it with the reason in Notes.
- New work → new tickets, numbered on. A ticket not yet started that is no longer needed → a question, ⭐ delete it, after checking no `blocked_by` names it.
- Never edit the checklists, Changes or Notes of a started ticket.

## 6. Tweak: `/tickets tweak <what changes>`

- More than one ticket of work, or a new flow → not a tweak. Stop with `Next: /features <what it does>`.
- Home: the feature whose code or flows the change touches, `existing` ones included. None fits → `misc` (id `misc-NN`). No `index.md` → create it, with a row for that feature as `/features` would enroll it (`State: existing`), and nothing else.
- `type: tweak`, `blocked_by` only on tickets not yet done, both checklists as section 3 says. Ask only where a wrong guess changes what gets built; usually nothing.
- The change contradicts a Rule in `feature.md` or a Must match line in `design.md` → update that line in the same step, so the docs match the build, and say so in the report.

## 7. Report

Name the files written and show the tickets as a table (id, title, blocked by, tdd), then finish as `interview` says. The Next line: `Next: /build <id>` for the first `ready-for-agent` ticket that is not blocked, preferring the one that unblocks the most. A revision that left nothing ready: `Next: /next`.
