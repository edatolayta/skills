---
name: workflow-files
description: Shared rules for the app workflow - feature homes, index, ticket format, statuses, lanes, and the Next line. Use whenever a workflow skill reads or writes features, tickets, or .workflow.
---

The single source of truth for where workflow state lives and what shape it has. Every workflow skill follows this; none redefines it.

## Hard rules

- All state lives in the repo at the paths below. Never in chat, never in a temp folder. A fresh session continues from the files alone.
- Never run git commands that change anything (commit, push, branch, checkout, stash, reset, merge, tag, bisect). The developer reviews and commits. The workflow does not depend on git existing.
- Store facts, derive the rest. Never store `ready`, `blocked`, counts, or feature progress; compute them when read.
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
- `State: existing` marks a feature built before the workflow: shown as done, never ticketed, never suggested as work. Leave `State` empty otherwise; progress is derived from tickets (none → planned, any not done → in progress, all done → done).

## Ticket file

Id is `<feature>-<NN>`, e.g. `user-03` is `<user home>/tickets/03-<slug>.md`. Blockers may cross features.

```markdown
---
id: user-03
title: OTP verify screen
type: feature           # feature | tweak | bug
status: todo            # todo | in-progress | needs-review | done
blocked_by: [user-01, auth-02]
design: [otp-screen]    # screen slugs from design.md, or []; which tickets use a screen is derived from this
tdd: yes                # yes | no
---

## What to build
End to end behavior from the user's view. For a bug: symptom, repro, root cause.

## Agent checklist
- [ ] What the agent can prove itself: behavior, tests, typecheck, lint

## Your checklist
- [ ] What only the developer can judge: on device, feel, copy, visuals

## Changes
Files touched, written by the build step. Review reads this list, not git.

## Notes
Reopen reasons, assumptions made during build, open questions.
```

Every ticket has both checklists, always. Never ask whether to add them. A bug ticket's Agent checklist always includes `Original repro now passes` and `Regression test passes`.

## Status

| Stored status | Set by | When |
|---|---|---|
| `todo` | tickets / debug step | created |
| `in-progress` | build step | starts work, or ticket reopened |
| `needs-review` | build / debug step | every Agent checklist item ticked |
| `done` | developer only, via `/next done <id>` | Your checklist confirmed |

Derived: a `todo` ticket is **ready** when every `blocked_by` ticket is `done`, otherwise **blocked**.

## Lanes

- **New app**: idea → architect → features → design (screens only, optional) → tickets → build.
- **Adopt an existing app**: features (lists existing ones as `existing`, links their docs) → then the feature lane for new work.
- **Agent setup** is optional in every lane: `/setup-agent` writes `AGENTS.md` when the developer wants agent rules, skills or tools, or homes outside `.workflow/`. Without it, the defaults above apply.
- **Feature**: `/features <what it does>` adds the index row and `feature.md` → design if screens (optional) → tickets → build. Works in an existing app before full adoption.
- **Tweak**: one ticket in the closest feature's home (or `misc`), both checklists, then build.
- **Bug**: debug → bug ticket → developer signs off.
- **Trivial** (typo, a color): no workflow at all.

## Ending every skill

End every workflow skill's report with exactly one line: `Next: /<command> <arg>`, then a short reason. If the next step is the developer's (signing off a ticket), say so instead of naming a command.
