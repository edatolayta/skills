---
name: workflow-files
description: Shared rules for the app workflow - feature homes, index, ticket format, statuses, lanes, and the Next line. Use whenever a workflow skill reads or writes features, tickets, or .workflow.
user-invocable: false
---

The single source of truth for where workflow state lives and what shape it has. Every workflow skill follows this; none redefines it.

## Hard rules

- All state lives in the repo at the paths below. Never in chat, never in a temp folder. A fresh session continues from the files alone.
- Never run git commands that change anything (commit, push, branch, checkout, stash, reset, merge, tag, bisect). The developer reviews and commits. The workflow does not depend on git existing.
- Store facts, derive the rest. Never store `blocked`, counts, or feature progress; compute them when read.
- Only the developer moves a ticket to `done`.
- Never move or rewrite docs that existed before the workflow. Link to them.

## Where things live

Read the `## Workflow` section of the root `AGENTS.md` first; it overrides the defaults below. If it is missing, use the defaults.

```markdown
## Workflow
- Control folder: .workflow
- New feature homes: .workflow/features/<slug>     # or e.g. src/features/<slug>/docs
- Cross-cutting ADRs: .workflow/adr                # or an existing path
```

```
AGENTS.md                 conventions, skills to load before coding, ## Workflow
CONTEXT.md                one glossary for the app (the glossary skill maintains it)
DESIGN.md                 brand, theme, components, in the open DESIGN.md format (apps with screens)
.workflow/                control folder, always
  index.md                every feature and where its home is
  idea.md                 new apps (optional in existing ones)
  architecture.md
  adr/NNNN-<slug>.md      decisions spanning more than one feature
  features/misc/          home for tweaks and bugs with no feature
<feature home>/           wherever index.md says
  feature.md              overview, done when, links to existing docs and code paths
  design.md               screens: tool links, states, what the build must match
  design/                 what the design tool exports per screen (image, code)
  CONTEXT.md              only if the feature is a domain area of its own
  adr/NNNN-<slug>.md      decisions only this feature cares about
  tickets/NN-<slug>.md
```

Create files and folders lazily, only when there is something to write. ADR rule: a decision touching one feature goes in its home `adr/`; touching more goes in cross-cutting ADRs.

## .workflow/index.md

```markdown
# Features

| Feature | Home | Intent | Depends on | Screens | State |
|---|---|---|---|---|---|
| user | src/features/user/docs | Accounts and profiles | - | yes | existing |
| payouts | .workflow/features/payouts | Weekly payouts | user | no | |
```

- Row order is build order. `Feature` is the slug used in ticket ids.
- `Screens: yes` → the feature may get `design.md` before tickets. Design is optional: it is skipped for a feature once it has tickets and no `design.md`, and for the whole app when `architecture.md` `## Design` says `Tool: none`. A skipped feature's screens are built from `feature.md` and `DESIGN.md`.
- `State: existing` marks a feature built before the workflow: shown as done, never split into tickets (only tweak and bug tickets), never suggested as work. Leave `State` empty otherwise; progress is derived from tickets (none → planned, any not done → in progress, all done → done).

## Ticket file

Id is `<feature>-<NN>`, e.g. `user-03` is `<user home>/tickets/03-<slug>.md`. Blockers may cross features.

```markdown
---
id: user-03
title: OTP verify screen
type: feature           # feature | tweak | bug
status: ready-for-agent # ready-for-agent | in-progress | ready-for-human | done
blocked_by: [user-01, auth-02]
design: [otp-screen]    # screen slugs from design.md, or []; which tickets use a screen is derived from this
tdd: no                 # yes | no
---

## What to build
End to end behavior from the user's view. For a bug: symptom, repro, root cause.

## Agent checklist
- [ ] What the agent can prove itself: behavior, tests, typecheck, lint

## Human checklist
- [ ] What only the developer can judge: on device, feel, copy, visuals

## Changes
Files touched, written by the build step. Review reads this list, not git.

## Notes
Reopen reasons, assumptions made during build, open questions, a fix's `Tried:` lines, and the review's `Check:` lines.
```

Writing one, whichever step does it:

- **What to build**: the behaviour from the user's view, naming the flow steps and rules it covers in `feature.md`'s words, the screens, and the code paths it touches (from `feature.md` Code or `architecture.md` Structure). Point to the docs; don't copy whole sections.
- **Agent checklist**: one observable behaviour per item, small enough to become one test (`Wrong code shows "Code doesn't match" and keeps the input`), then `Tests pass`, and typecheck and lint where the app has them. Per `design` screen, one item for each Must match line it covers. Free to differ lines are never checked.
- **Human checklist**: only what the agent cannot prove: on a real device, feel, final copy, real third-party services. Per `design` screen: `<screen> looks like the design on the device`; a screen built with no `design.md`: `<screen> looks right on the device`. Never repeat an Agent item.
- **Coverage**: a feature's tickets together put every Flow step, Rule and Done when line in `feature.md`, and every Must match line in `design.md`, in an Agent checklist, and nothing under Not doing.
- **`design`**: the screen slugs from `design.md` the ticket builds, else `[]`.
- **`tdd`**: `no` unless the developer wants the ticket built test first. The build writes no tests: it proves each item by running it and makes any test named on an item pass. `/test <id>` writes tests before or after the build; written before, it sets `yes`.
- `CONTEXT.md` terms throughout.

Every ticket has both checklists, always. Never ask whether to add them. The build step ticks each Agent item (`- [x]`) as soon as that item works, never all at the end, so a stopped build resumes at the first unticked item. An item proven by a test gets that test after it, file and test name, so the developer and `/check` can match each test to its item: `- [x] Wrong code shows "Code doesn't match" and keeps the input · otp.test.ts › keeps input on wrong code`. A test `/test` wrote before the build is named the same way on the unticked item, and the build makes it pass. Only the developer ticks Human items. A bug ticket's Agent checklist always includes `Original repro now passes` and `Regression test passes`.

A `Found:` note stays open until a ticket takes it on: the step that writes that ticket appends ` → <new id>` to the note, so `/next` lists only the rest.

## Status

```
ready-for-agent → in-progress → ready-for-human → done
       ↑______________ reopened ______________|
```

| Stored status | Means | Set by | When |
|---|---|---|---|
| `ready-for-agent` | the agent's turn | tickets / bugfix step, or `/next` or `/check` on reopen | created, or the developer sends it back |
| `in-progress` | the agent is building it | build step | starts work |
| `ready-for-human` | the developer's turn | build / bugfix step | every Agent checklist item ticked |
| `done` | completed | developer only, via `/next done <id>` | every Human checklist item ticked |

Derived: a `ready-for-agent` ticket is **blocked** while any `blocked_by` ticket is not `done`; the build step never starts a blocked ticket.

## Lanes

- **New app**: idea → architect → features → design (screens only, optional) → tickets → build.
- **Adopt an existing app**: features (lists existing ones as `existing`, links their docs) → then the feature lane for new work.
- **Agent setup** is optional in every lane: `/setup-agent` writes `AGENTS.md` when the developer wants agent rules, skills or tools, or homes outside `.workflow/`. Without it, the defaults above apply.
- **Feature**: `/features <what it does>` adds the index row and `feature.md` → design if screens (optional) → tickets → build. Works in an existing app before full adoption.
- **Skipping tickets** (or more): `/build <feature>` or `/build <what to build>` writes the one ticket it needs, so idea → features → build, idea → build and architect → features → build all work. Planning steps skipped leave their decisions to the build's gate.
- **Tweak**: one ticket in the closest feature's home (or `misc`), both checklists, then build. A refactor or dependency upgrade that keeps behaviour is a tweak too.
- **Bug**: `/bugfix` → bug ticket → developer signs off.
- **Trivial** (typo, a color): no workflow at all.

## Reading and running

Builds and reviews run once per ticket, so read only what the step needs:

- `design.md`: only the sections of the ticket's `design:` screens. `<home>/design/`: the image first, an exported code file only for what the image does not show.
- `architecture.md`: the sections the work touches (Structure, Patterns, Testing, and any other it names). ADRs: only those linked from what you read.
- `CONTEXT.md`: search it for the terms the work uses once it is too long to skim.
- Test, lint and typecheck: quiet or summary output; read the failures, not the passing list.

Start `/build`, `/bugfix` and `/check` in a new session, or after clearing the context, when the current one already holds another ticket's work.

## Ending every skill

End every workflow skill's report with exactly one line: `Next: /<command> <arg>`, then a short reason. Write the command the way this agent invokes skills (for example `$build` in Codex, `/edatolayta-skills:build` in the Claude Code plugin). If the next step is the developer's (signing off a ticket), say so instead of naming a command.
