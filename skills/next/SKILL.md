---
name: next
description: Show where I am in the app workflow and what to do next. Use for status, where am I, what is next, or to sign off or reopen a ticket with /next done or /next reopen.
---

Follow the `workflow-files` skill for paths, ticket shape, and status rules. Load it first if it is not already loaded. Skills in this set sit side by side: where one cannot be loaded by name, read `../<name>/SKILL.md`.

Three forms:
- `/next`: report (read only).
- `/next done <id>`: the developer signs off a ticket.
- `/next reopen <id> <reason>`: the developer sends a ticket back.

## /next (read only)

1. Find the control folder from the root `AGENTS.md` `## Workflow` section (default `.workflow`). If its `index.md` is missing:
   - The repo has code (a package manifest or source tree) → report: "This repo isn't using the workflow yet. For a new feature, run `/features <what it does>`. For a small change, make a tweak ticket with `/tickets tweak`. To enroll its current features, run `/features`." Then stop.
   - Empty project → recommend the first of these that is missing or still has a `## Still to ask` section (an unfinished interview): `idea.md` → `/idea`, `architecture.md` → `/architect`, else `/features`. An `AGENTS.md` with `## Still to ask` comes first → `/setup-agent`. Then stop.
2. Read `index.md`. If it has `## Still to ask`, a features or tickets interview is unfinished: recommend its first `Resume with` command before anything else. Then search `idea.md`, `architecture.md`, `AGENTS.md`, `DESIGN.md` and each `design.md` for a `## Still to ask` line (search, don't read them): an unfinished interview → `/idea`, `/architect`, `/setup-agent`, `/design` or `/design <feature>`.
3. For each feature, search `<home>/tickets/` if it exists (an `existing` feature has only tweak and bug tickets), plus `.workflow/features/misc/tickets/`, instead of opening each ticket: only the frontmatter fields `id`, `title`, `type`, `status`, `blocked_by`, and the lines holding `Found:`, `Stuck:` or `## Still to ask`. Never read ticket bodies here.
4. Derive blocked and feature progress. Flag: a home path that does not exist, a `blocked_by` id that does not exist, a dependency cycle, a ticket `in-progress` with every Agent checklist item ticked.
5. Report in this shape, dropping empty sections:

```
## Where you are
user        existing
auth        3/4 done
payouts     0/5 · no design yet

## Waiting on you
- auth-04 Logout flow (ready-for-human): run `/next done auth-04` after its Human checklist

## In progress
- payouts-01 Payout form · Stuck: needs the bank sandbox key

## Ready now
- payouts-02 Save payout (unblocks 2)
- payouts-03 Payout history (answers 2 questions first)

## Found
- auth-03: logout leaves the session cookie

## Blocked
3 tickets, waiting on payouts-01 and payouts-02

## Problems
- payouts-05 blocked by billing-01, which does not exist

Next: /build payouts-02 (unblocks the most tickets)
```

Pick Next in this order, first match wins:
1. Anything ready-for-human → your sign-off (it unblocks others).
2. Anything in-progress → `/build <id>` to resume (`/bugfix <id>` for a `type: bug` ticket, here and in 3).
3. A ready-for-agent ticket that is not blocked → `/build <id>`, preferring the one that unblocks the most, then the earliest index row.
4. A feature with `Screens: yes`, no `design.md` and no tickets, unless `architecture.md` `## Design` says `Tool: none` → `/design <feature>`, or `/design` first if there is no `DESIGN.md`. Add "or /tickets <feature> to build without a design". A feature with tickets and no `design.md` skipped design; never suggest it.
5. A non-existing feature with no tickets → `/tickets <feature>`. Add "or /build <feature> to build it as one ticket".
6. A `Found:` note with no ` → <id>` → `/bugfix <what's wrong>` for a defect, `/tickets tweak <what changes>` for missing work.
7. Everything done → list `idea.md` Done when for the developer to confirm v1 works, then `/features` to plan more.

Found lists only notes with no ` → <id>`; Stuck shows the reason beside its ticket.

## /next done <id>

1. Find the ticket via the index's Home for its feature. If status is not `ready-for-human`, say so and ask whether to continue anyway.
2. Show the Human checklist items and ask which passed (one question, all items).
3. All passed → tick them, set `status: done`. Report which tickets this unblocked.
4. Any failed → tick the passed ones, set `status: ready-for-agent`, add under Notes: `Reopened: <item>: <what the developer saw>`.

## /next reopen <id> <reason>

Set `status: ready-for-agent`, add `Reopened: <reason>` under Notes. Report it.

End every form with the Next line from `workflow-files`. Read only the `## Open` sections of the files the recommended step builds on (`idea.md`, `architecture.md`, that feature's `feature.md`). Items needed by that step go on the Next line: `Next: /architect (asks Q14 first)`.
