# Decision log

How the design was reached, in order, from the planning sessions on 29 and 30 November 2026. The settled result is in `design.md`.

---

## 1. Studied existing agent workflows

Compared two styles of agent workflow: one pipeline where each skill owns specific files, and one set of small composable skills where state lives in the conversation. The lessons are in `rationale.md`. A lean skill set with durable repo files came out as the target.

## 2. Named the gaps

The developer felt two gaps in their current flow:

1. Between planning and building there was no guidance on what to do next: make tickets, or build right away?
2. There was no "where am I, what's next" view.

Notes passed between sessions were also being lost, because they were saved outside the repo.

The developer described their planned 9-step app flow: idea, architecture, agent setup, features, tickets with dependencies and checklists, design per feature (Stitch), test-first build (optional), agent checklist plus developer's final checklist, then the next unblocked ticket. Small changes may skip steps.

**Decided:**
- Lanes, plus a `Next:` line on every skill.
- A status skill.
- Ready and blocked are derived, never stored.
- Every ticket has an agent checklist and a developer checklist.
- Lean skills, because the per-ticket loop repeats many times.

## 3. Storage and git

**Decided:**
- Local files only, no external tracker.
- No git writes of any kind. The developer reviews and commits.
- Design comes before tickets for features with screens.

## 4. Existing repos and small changes

**Decided:**
- Adopt by need: trivial changes skip the workflow, a tweak is one ticket, a new feature gets a feature home, full adoption runs `/setup-agent`.
- Features built before the workflow are marked `existing` and never ticketed.
- The status skill detects a repo with code but no workflow files.
- Architecture is described from the code in existing apps.

## 5. Per-feature docs and debugging

**Decided:**
- Docs grouped by feature, with cross-cutting decisions at the root.
- Existing docs are never moved, only linked.
- A `## Workflow` section in `AGENTS.md` maps where things live.
- ADR placement rule.
- A `/debug` skill that ends in a bug ticket and asks before anything git-like.

## 6. Docs inside the feature code

The developer's existing large codebase keeps docs inside each feature, so developers see them beside the code. New apps should still use `.workflow/`.

**Decided:**
- Feature homes: each feature's home path is recorded in `.workflow/index.md`, either inside `.workflow/features/` or inside the code. Mixing is allowed.
- `.workflow/` is always the control folder.
- Ticket ids are `<feature>-<NN>`.
- Bug tickets added.

## 7. Name and independence

**Decided:**
- Repo name `skills`; plugin name still open.
- Status skill named `/next` and review named `/check`, because `/status` and `/review` are built-in Claude Code commands.
- Fully independent skill set, written from scratch, with no dependency on any other skill set.

## 8. Moved to Claude Code

Design, rationale, this log and the first two skill drafts (`workflow-files`, `next`) saved to the repo.

## 9. Drafted `/idea`

Skills are drafted in the order of the new app lane, starting with `/idea`, instead of starting with `/setup-agent`.

**Decided:**
- `/idea` covers problem, users, core flows, scope (v1, later, not doing), constraints and done when. It never picks a stack or designs screens.
- Stack or screen details the developer raises are recorded under `## Parked` in `idea.md`, so nothing said in the interview is lost to chat.
- The developer's opening pitch is the one question with no recommended answer.
- In a repo with code, `idea.md` is optional and is described from the code and docs first.

## 10. Drafted `interview` and `glossary`

**Decided:**
- Interview rounds hold at most four questions, the limit of Claude Code's picker. Without a picker, a chat list where `ok` accepts every recommendation.
- Questions with a conventional answer are not asked; the agent decides them and lists them in a single playback before anything is written. The playback guards against misalignment without adding a round per topic.
- Glossary entries: bold term, one or two sentence meaning from the user's side, synonyms to avoid. Renaming a term in existing code is a ticket, never a side effect.
- A feature glossary sits in its home and is linked from the root `CONTEXT.md`. A pre-existing glossary is linked, not merged.
- ADRs are `NNNN-<slug>.md` per folder with Context, Decision and Rejected. Accepted ADRs are superseded, never edited. A pre-existing ADR folder keeps its format.

## 11. Interview handoff, rounds and routing

Walking through `/idea` with a real pitch (a gasoline station inventory app) showed three gaps: nothing was saved until the interview ended, so a long conversation could not be handed off; there was no sign of whether more questions were coming; and four questions per round made six topics too many rounds.

**Decided:**
- Interviews save to their file after every round. Questions about to be shown are written under `## Still to ask` first, so a new session re-shows the same questions instead of new ones. `/next` treats that section as an unfinished interview.
- Draft every answer first and ask only where a wrong guess changes what gets built. Two rounds, three at most, up to eight questions each; leftovers go to Open with a recommendation.
- Questions are numbered Q1… across rounds and sessions, marked ❓, with the recommended answer marked ⭐. `ok` accepts every ⭐. The picker is used only for rounds of four or fewer, its limit.
- The separate playback round is dropped: the final report lists the decisions made without asking, and corrections are edited in place. A message with ❓ needs answers; a message ending in `Next:` means done.
- `/idea` accepts a fill-in outline of its six topics; filled topics are not asked.
- `/idea` is for the whole app. A single new capability for an existing app goes to `/features`, a small change to `/tickets tweak`.

## 12. Open questions and single features

Questions left open after round 3 could be missed: the report suggested `/architect` and the developer might move on without seeing them.

**Decided:**
- Each Open item keeps its Q number and recommendation and names the first step that needs it. That step asks it in round 1, writes the answer back to the original file, and the `Next:` line names it (`Next: /architect (asks Q14 first)`). Nothing blocks moving on, and nothing is silently skipped.
- `/next` reads only the Open sections of the files the recommended step builds on, to stay cheap.
- `/features <what it does>` adds one feature. In an existing app it works before full adoption, creating `index.md` with just that row.

## 13. Drafted `/architect`

**Decided:**
- `/architect` decides how the app is built and nothing else: it never creates the project, installs packages, writes app code or `AGENTS.md`. A new app's create-project commands are recorded under `## Setup` in `architecture.md` for a later step to run.
- Topics: shape, stack, data, services, structure, patterns, testing, deploy. Recommendations favour what the developer already builds with, then mainstream well documented tools, with the fewest moving parts v1 needs. Versions are checked with a docs or search tool, not from memory.
- Every `idea.md` constraint must be met by a recorded choice or go to Open. A Later item that is costly to add without an early choice (offline, several organisations, several languages) is decided now.
- Parked items for /architect in `idea.md` count as the developer's preference, and are deleted from `idea.md` once recorded.
- Patterns record one way per concern, only where two agents would otherwise differ.
- In an existing app it describes what the code does, links an existing architecture doc instead of rewriting it, and asks which pattern new code follows where the code has two. No ADRs for decisions only read from the code, since their trade-off is unknown.
- `architecture.md` holds what a builder needs, with a few words of reason per choice; the longer why lives in cross-cutting ADRs.
- Still open: who runs the Setup commands (`/setup-agent` recommended, or the first ticket).

## 14. Unneeded topics and changing the architecture

Reviewing the `/architect` draft raised two gaps: nothing stopped the agent asking about, or inventing, a service or deploy setup v1 does not need; and when the architecture changes, `architecture.md` could describe only the old way or the new one, never the move between them.

**Decided:**
- A topic v1 does not need is skipped: not asked, not filled with an invented choice.
- Changing the architecture is part of `/architect`. It interviews the target and the move (recommended: new code switches now, old code moves feature by feature) and what must keep working meanwhile, and writes an ADR with the current way as Context, superseding any ADR that covered it.
- During the move, `architecture.md` records the target as the rule plus a `Moving from` note saying where the old way still lives, so old code is never copied as the pattern. A later revision deletes the note once the migration feature is done.
- The move itself is a feature, `migrate-<slug>`, ticketed like any other. `/architect` writes none of the code.
- In an existing app with no `architecture.md`, a change describes only what it touches.

## 15. Architecture styles and diagrams

**Decided:**
- The default is code organised by feature with a thin data layer. `/architect` recommends a named style (CQRS, Clean, hexagonal, event-driven) only for a need the app states, because each adds layers agents must place code in. Choosing one is an ADR. In an existing app, the style the code follows is described with the rest.
- No system diagram in `architecture.md` for now. It would mostly help the developer review, while agents read the text sections just as well, and a diagram goes stale whenever a part is added or removed. A one-diagram rule (only for three or more parts) was considered and set aside.

## 16. Drafted `/setup-agent`, made optional

The developer wanted agent setup to be optional: only for when they have specific rules for the agent.

**Decided:**
- `/setup-agent` leaves the lanes and can run at any time. Without it, every skill uses the default paths in `workflow-files` and the patterns in `architecture.md`. `/architect`, `/idea` and `/next` point to `/features` instead, mentioning `/setup-agent` only as an option.
- It writes only the root `AGENTS.md`: commands found in the repo, at most a handful of must-follow rules (drafted from the code and `architecture.md`, plus the developer's own), installed skills to load before each kind of work, installed tools, links to `architecture.md` and `CONTEXT.md` instead of copies, and `## Workflow`. Every line is read in every session, so anything else is linked.
- Commands are found, not asked. Test, lint and typecheck are run once to confirm them; nothing that changes data is run. Before the project exists, commands come from `architecture.md` and are marked unverified.
- An existing `AGENTS.md` is added to, never reworded. In Claude Code, `CLAUDE.md` imports it with `@AGENTS.md`.
- It never installs skills or tools. One the developer names that is not installed is recorded with a note to install it first.
- Changing a `## Workflow` path moves nothing; existing homes stay where `index.md` says.
- Because it is optional, it no longer creates the project. The first ticket is now the recommended owner of the Setup commands (open question 6).

## 17. Drafted `/features`

**Decided:**
- `/features` decides what gets built, in what order, and what done means per feature. It never designs screens, writes tickets or writes code.
- A feature is a capability a user sees working end to end, about three to five tickets. Shared groundwork (sign-in, the data layer) is its own feature only when others depend on it. Only v1 enters the index; Later stays in `idea.md`.
- Planning the whole list opens round 1 with the drafted list in build order, and Q1 confirms it (split, merge, rename, reorder), because the list itself is the biggest decision.
- Each `feature.md` holds flows, rules (behaviour two builders would get differently), done when, not doing, existing code it builds on, and linked docs. Rules and Not doing were added to the agreed topics so `/tickets` and the `/build` gate have something to check against.
- Enrolling an existing app groups features by what the user can do, even in code organised by layer. An existing feature gets an index row only, plus a `feature.md` just when docs live elsewhere or its code spans layers. No flows or done when are written for it.
- A small change to one feature is sent to `/tickets tweak`; `migrate-<slug>` takes its scope from the `Moving from` note in `architecture.md` and goes before the features whose code it moves.
- An unfinished features interview saves its questions under `## Still to ask` in `index.md`, with a `Resume with:` line, for both forms. `/next` already reads the index, so it finds the interview without opening every `feature.md`.
- Parked items for /design move from `idea.md` and `architecture.md` into the matching `feature.md`, so `/design` reads only its feature.
- A slug is never renamed, and a row never deleted, once its feature has tickets.
