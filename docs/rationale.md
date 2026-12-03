# Rationale

Why each principle and skill exists, and what we chose not to do. The decisions themselves are in `design.md`.

---

## Failure modes we design against

| Failure | What it looks like | Our answer |
|---|---|---|
| Misalignment | The agent builds something other than what you meant | `interview`: questions in rounds, each with a recommended answer, before anything is built |
| Lost context | A new session doesn't know what was decided or where things are | State in repo files at fixed paths; `## Workflow` map in `AGENTS.md` |
| No sense of progress | After planning, unclear what to do next; across features, unclear where you are | Lanes, a `Next:` line on every skill, `/next` |
| Guessed conventions | The agent invents patterns instead of following the repo's | `architecture.md` names one way per concern with an example path; optional `/setup-agent` adds the developer's own rules to `AGENTS.md` |
| Invented decisions | Mid-build, the agent quietly picks a provider, data shape or behaviour nobody decided | `/build` gate |
| Unproven work | Code "done" but never checked against what was asked | Agent checklist, `/check`, Human checklist, developer-only `done` |
| Vocabulary drift | The same concept gets three names, the agent uses twenty words where one would do | `glossary` (`CONTEXT.md`) |
| Bloated skills | Long instructions loaded on every run cost tokens and attention | Lean skills, shared rules stated once |

## Principles

**State in repo files.** A conversation ends; a file stays. If every step reads its input from a known path and writes its output to a known path, any session can be cleared and resumed, and a teammate can pick it up.

**No git writes.** The developer stays in control of history. Reviewing a diff and committing is the developer's checkpoint, and the workflow must work in repos where git isn't used the same way, or isn't used at all. Review reads a ticket's Changes list instead of a git diff for the same reason.

**Local files for tickets.** No external tracker means no setup, no network, no account, and status reads stay fast and offline. Checklists sit next to the work.

**Store facts, derive the rest.** Anything stored can go stale. `blocked` follows from blockers not being done, so it is computed. The status says only whose turn it is. The one stored state, `existing`, is stored because nothing else could reveal it.

**Only the developer marks done.** The agent can prove what it can test. Feel, visuals, behaviour on a real device and fit with the product are the developer's judgment. Two checklists make that split explicit.

**Never move existing docs.** Moving docs breaks links and history and makes adoption feel like a takeover. Linking keeps existing apps as they are.

**One recommended answer per question.** A neutral list of options pushes the thinking back onto the developer. A recommendation with a short reason is faster to accept or override.

**Facts are the agent's job, decisions are the developer's.** Never ask something the agent could find in the code or files.

**Lean skills.** A skill is loaded in full every time it runs, and the build loop runs once per ticket, often dozens of times per app. Every line must change what the agent does. Shared rules live in one skill (`workflow-files`) instead of being repeated.

## Why the layout looks like this

**Feature homes.** On a big codebase, developers want a feature's docs beside its code. On a new app, a single `.workflow/` folder is simpler. A home path in the index supports both, and mixing, without changing any skill.

**`.workflow/` as the control folder.** `/next` needs one place to start from. The index, cross-cutting decisions and misc tickets live there in every project.

**`## Workflow` in `AGENTS.md`.** Agents already read `AGENTS.md` at the start of every session, so the map of where things live costs nothing extra to load.

**Ticket ids use the feature slug.** Feature folders in real code can't be renamed to numbered folders, so `user-03` instead of `01-03`.

**ADR placement.** A decision that touches one feature belongs with that feature. One that touches several belongs at the root, where every feature can find it. ADRs only for decisions that are hard to reverse, would surprise a reader, and came from a real trade-off, so they stay worth reading.

**Design before tickets.** A UI ticket's checklist depends on what the screen looks like, so designing first avoids rewriting tickets. It stays optional, since many screens are clear enough from the feature's flows and rules, and some developers design in code.

## Why each skill exists

| Skill | Reason |
|---|---|
| `/idea` | The app needs a written definition the next session can read |
| `/architect` | Stack and structure are decided once, on purpose, and recorded |
| `/setup-agent` | Rules the developer wants in every session, and the right skills loaded before coding. Optional, because the workflow already runs on default paths and `architecture.md`; a step most runs would skip should not stand in the lane |
| `/features` | A full overview before splitting into tickets, so order and dependencies make sense |
| `/design` | The look is decided once for the whole app, and each feature's screens exist and are checked against the feature before UI tickets are written. Tool-agnostic, because developers design in different tools; a design already finished in the tool is pulled rather than made again; the design system uses the open DESIGN.md format so design tools and coding agents read one file |
| `/tickets` | Work comes in small, end-to-end slices, each with blockers and both checklists |
| `/build` | One ticket at a time, gated against unmade decisions. It writes no tests and never edits one: a builder that can change its own tests can bend them to go green, so tests are `/test`'s alone and the build only makes them pass. It writes its own ticket when `/tickets` was skipped, because the checklists, the Changes list and the status are what make the work provable, reviewable and resumable |
| `/test` | Tests on the developer's terms: written before the build for TDD by hand, or after it when the build was quick. Before or after is decided per ticket when the developer sees it, and either way each test is named on its item so `/check` can match them |
| `/check` | A separate review pass, against conventions and against the ticket. A builder grading its own work trusts its own story, so the review judges from files and commands alone. Its findings go in the ticket, because a review left in chat is lost with the session |
| `/bugfix` | Find the root cause from a reproduction, not a guess, and leave a regression test. The bug ticket is written as soon as the bug is reproduced and every guess is recorded, because debugging is the work most likely to be cut off mid-way |
| `/next` | One place that answers "where am I" and "what now" |
| `interview` | One consistent way of asking, reused by every planning skill |
| `glossary` | One vocabulary across docs, code and conversation |
| `test-first` | One failing test per checklist item, so tests prove the ticket. Loaded, not typed: `/bugfix` and `/test` share it, so what makes a good test is stated once |

## What we chose not to do

- **Git integration.** No branches, commits or diffs as inputs.
- **External issue trackers.** Local files only.
- **Rigor tiers or mandatory verification chains.** Lanes and optional steps cover small vs large work more simply.
- **Writing all tests first by default.** Tests written up front can check imagined behaviour, so by default `/test` writes them after the code. `/test` before the build does it only when the developer asks, one test per checklist item, each calling an interface the docs or code name.
- **Handoff files outside the repo.**
- **Ticketing work that already exists.** Existing features are enrolled, not backfilled.
