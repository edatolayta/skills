# Workflow design

The decision record for this skill set. Read this before adding or changing a skill. When a decision changes, update this file in the same change.

Status: design settled, fifteen skills drafted (`workflow-files`, `next`, `idea`, `interview`, `glossary`, `test-first`, `architect`, `setup-agent`, `features`, `design`, `tickets`, `build`, `test`, `check`, `bugfix`). Plugin name decided: `edatolayta-skills`.

---

## 1. Goal

One skill set for building apps with an AI coding agent, covering:

- a **new app** from idea to shipped features,
- an **existing app** adopting the workflow gradually,
- **small changes and bugs** without the full ceremony.

It is fully independent: no dependency on any other skill set, one install gets everything. Why each piece exists is in `rationale.md`.

## 2. Problems it solves

1. **No guidance between idea and build.** After an interview session it was unclear whether to make tickets or build right away. Fix: lanes (section 4) and a `Next:` line at the end of every skill.
2. **No "where am I, what's next".** Fix: the `/next` skill, which reads the workflow files and recommends one next step.
3. **Lost handoffs.** Notes passed between sessions were saved outside the repo (a temp folder), so the next session never found them. Fix: rule that anything the next step needs lives in the repo at a fixed path.

## 3. Principles (decided)

- **State lives in files in the repo**, at known paths. A fresh session continues from the files alone. Never in chat, never in a temp folder.
- **No git writes, ever.** The workflow never commits, pushes, branches, checks out, stashes, resets, merges, tags or bisects. The developer reviews and commits. The workflow must work even with no git at all.
- **Local files only** for tickets. No GitHub Issues or other tracker.
- **Store facts, derive the rest.** `blocked`, counts and feature progress are computed when read, never stored, so they cannot go stale.
- **Only the developer marks a ticket `done`.**
- **Never move or rewrite docs that existed before the workflow.** Link to them.
- **Every question comes with a recommended answer.** The agent finds facts itself and only asks the developer for decisions.
- **Every skill ends with one `Next:` line**: one command and a short reason. During an interview, a message with ❓ questions needs answers; a message ending in `Next:` means it is over.
- **Interviews save after every round.** A file with a `## Still to ask` section is an unfinished interview; running the same skill in a new session resumes it with the same questions, and `/next` points to it.
- **Open questions travel forward.** Anything left open names the first step that needs it (`needed by /architect`). That step asks it in its first round, the `Next:` line says so, and the answer is written back to the file it came from.
- **Every later step is a suggestion.** Lanes let small work skip whole stages.
- **Lean skills.** Every line in a skill is paid on every run. State a rule once, in one place. The same goes for what a skill makes the agent read: builds and reviews read only the doc sections the ticket needs (`workflow-files` Reading and running).
- **Any agent.** The set works in any agent that reads `SKILL.md` (Claude Code, Codex, Copilot, Cursor, Gemini CLI). A skill loads another by name and gives its file, `../<name>/SKILL.md`, for agents that cannot load skills by name. `Next:` lines use the agent's own way of invoking a skill (`/build`, `$build`, `/edatolayta-skills:build`). Agent-specific steps are conditional (the `CLAUDE.md` or `GEMINI.md` import, the multiple-choice tool).

## 4. Lanes

| Lane | Path |
|---|---|
| New app | idea, architect, features, design (features with screens only, optional), tickets, build |
| Adopt an existing app | features (lists current features as `existing`, links their docs), then the feature lane for new work |
| Feature | `/features <what it does>` adds the index row and `feature.md`, then design if it has screens, tickets, build. Works in an existing app before full adoption |
| Skip tickets | `/build <feature>` (from features, with or without architect) or `/build <what to build>` (straight from the idea) writes the one ticket it needs, then builds it. Decisions the skipped steps would have made are asked at the build's gate |
| Tweak | one ticket in the closest feature home (or `misc`), both checklists, then build. Also a refactor or dependency upgrade that keeps behaviour: existing tests must pass unchanged |
| Bug | `/bugfix`, which ends in a bug ticket; developer signs off. A bug in a ticket not yet done is a reopen instead |
| Trivial (typo, a colour) | no workflow at all |

`/setup-agent` is optional in every lane: run it when the developer wants rules every agent session follows, skills or tools loaded before coding, or feature homes outside `.workflow/`. Without it, every skill uses the default paths and the patterns in `architecture.md`.

Rule of thumb: if you would want a checklist to review, make a ticket. If not, skip the workflow. Building always has a ticket; skipping `/tickets` only skips the split and its interview.

### The new app flow, step by step (the developer's original plan, with agreed changes)

1. **Idea.** Interview with suggested answers to define the app and its scope. Writes `.workflow/idea.md` and the glossary. No temp handoffs.
2. **Architecture.** Stack, folder structure, patterns, best practices. Writes `architecture.md` and ADRs.
3. **Agent setup** (optional, only when the developer has rules of their own). `AGENTS.md` with orchestration rules (for example "load ponytail before coding"), stack specific skills (React Native patterns, mobile design patterns), and optional tools (graphify, qmd).
4. **Features.** The full feature overview, every feature described.
5. **Design** (moved before tickets, optional). Once per app: the design tool and project, then brand and theme in `DESIGN.md`. Then for each feature with screens: its screens, generated through the tool's MCP server (Stitch, Figma, or text only) from saved prompts and checked against the feature. Moved earlier because UI tickets' checklists depend on the screens. Skippable per feature (go straight to tickets) or for the whole app (`Tool: none`); the build then works from `feature.md` and `DESIGN.md`.
6. **Tickets.** Each feature is split into tickets (roughly 3 to 5 per feature) with dependencies and both checklists. Checklists are always created; the developer never has to ask for them.
7. **Build.** Gate first: every value and choice the ticket needs has a source in the docs or code, or is asked. Tests are `/test`'s alone: the build never writes, edits, skips or deletes one. Test first is off by default (`tdd: no`): the build proves each item by running it. `/test <id>` is the developer's switch: before the build it writes every agent checklist item's failing test and sets `tdd: yes`, so the build makes them pass; after the build it adds tests for items that have none. A ticket set to `tdd: yes` by hand with no tests named is sent to `/test` first.
8. **Verify.** The agent completes its checklist and ticks each item as it works, then moves the ticket to `ready-for-human`. `/check` reviews it in a fresh pass; the developer does the Human checklist and signs off.
9. **Next ticket.** Whatever the sign-off unblocked; `/next` shows it.

## 5. Files and layout

### Where things live

A feature's docs live in its **home folder**. One central index records where each home is. A new app keeps homes inside `.workflow/`; an existing app can keep them inside the feature code (for example `src/features/user/docs/`), because big codebases are easier for developers when the docs sit beside the feature. Mixing is allowed.

`.workflow/` is always the control folder, in both kinds of project.

```
AGENTS.md                 conventions, skills to load before coding, ## Workflow section
CONTEXT.md                one glossary for the app
DESIGN.md                 brand, theme, components, in the open DESIGN.md format (apps with screens)
.workflow/
  index.md                every feature and where its home is
  idea.md                 new apps (optional in existing ones)
  architecture.md         decided (new app) or described from the code (existing app)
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

### The `## Workflow` section in root `AGENTS.md`

Agents read `AGENTS.md` at the start of every session anyway, so the "where things live" map costs nothing extra. `/setup-agent` writes it when run; every other skill reads it, and uses the defaults below when it is missing. Changing a path moves nothing: existing homes stay where `index.md` says.

```markdown
## Workflow
- Control folder: .workflow
- New feature homes: .workflow/features/<slug>     # or e.g. src/features/<slug>/docs
- Cross-cutting ADRs: .workflow/adr                # or an existing path
```

### ADR rule

A decision that touches one feature goes in that feature's home `adr/`. A decision that touches more than one goes in cross-cutting ADRs. Only write an ADR when the decision is hard to reverse, would surprise a future reader, and came from a real trade-off. ADRs are numbered per folder (`NNNN-<slug>.md`) with Context, Decision and Rejected sections; an accepted one is never edited, only superseded by a new one. An ADR folder that existed before the workflow keeps its own format.

### Glossary

One `CONTEXT.md` at the root. Glossary only, no implementation detail. Per-feature glossaries only if a feature is a true domain area, not a flow; it sits in the feature home and is linked from the root one. A glossary that existed before the workflow is linked from `CONTEXT.md`, not merged.

### `.workflow/index.md`

```markdown
| Feature | Home | Intent | Depends on | Screens | State |
|---|---|---|---|---|---|
| user | src/features/user/docs | Accounts and profiles | - | yes | existing |
| payouts | .workflow/features/payouts | Weekly payouts | user | no | |
```

- Row order is build order. `Feature` is the slug used in ticket ids.
- `Screens: yes` means the feature may get `design.md` before tickets. Design is skipped for a feature that has tickets and no `design.md`, and for the whole app when `architecture.md` `## Design` says `Tool: none`.
- `State: existing` marks a feature built before the workflow: shown as done, never split into tickets (only tweak and bug tickets go in its home), never suggested as work. It is the one stored state, because nothing in the tickets could reveal it.

### Ticket file

Id is `<feature>-<NN>` (for example `user-03`). Feature folders in real code can't be renamed to numbered folders, so ids use the slug.

```markdown
---
id: user-03
title: OTP verify screen
type: feature           # feature | tweak | bug
status: ready-for-agent # ready-for-agent | in-progress | ready-for-human | done
blocked_by: [user-01, auth-02]
design: [otp-screen]
tdd: no
---
## What to build
## Agent checklist
## Human checklist
## Changes        (files touched; written by build, read by check instead of a git diff)
## Notes          (Reopened, Assumed, Found, Stuck, Tried and Check lines, open questions)
```

A bug ticket's agent checklist always includes "Original repro now passes" and "Regression test passes".

A `Found:` note stays open until a ticket takes it on; the step that writes that ticket appends ` → <id>`. `/next` lists the open ones, so nothing a build noticed is lost.

### Status lifecycle

```
ready-for-agent → in-progress → ready-for-human → done   (reopen → ready-for-agent)
```

| Status | Set by | When |
|---|---|---|
| ready-for-agent | tickets / fix, `/next` or `/check` on reopen | created, or sent back |
| in-progress | build | starts work |
| ready-for-human | build / fix | every agent checklist item ticked |
| done | developer only, via `/next done <id>` | every Human checklist item ticked |

Derived: a `ready-for-agent` ticket is blocked while any blocker is not done. The build ticks each Agent item as soon as it works, so a stopped build resumes at the first unticked one; an item proven by a test names it after the tick (`· otp.test.ts › keeps input on wrong code`), so each test can be matched to its item. Only the developer ticks Human items.

## 6. Skill set

### Commands (typed by the developer)

| Skill | Job | Draft |
|---|---|---|
| `/idea` | Interview the app idea (problem, users, core flows, v1 scope, constraints, done when); write `idea.md` and the glossary. Accepts a fill-in outline of the six topics so filled ones are not asked. Stack and screen talk is parked in `idea.md` for later steps, not decided. A single new capability for an existing app is sent to `/features` or `/tickets tweak` instead. Optional in a repo with code | **drafted** |
| `/architect` | New app: interview shape, stack, data, services, structure, patterns, testing and deploy, fitted to `idea.md` constraints and the developer's familiar tools; record the create-project commands under Setup. Existing app: describe what the code does (by feature or by layer, one example path per pattern), link existing architecture docs, interview only new decisions. Topics v1 does not need (services, deploy) are skipped, not asked or invented. A named architecture style (CQRS, Clean, hexagonal, event-driven) only for a stated need, recorded as an ADR; otherwise code by feature with a thin data layer. Changing the architecture: interview the target and the move, write a superseding ADR, record the target plus where the old way still lives (`Moving from …`) until a `migrate-<slug>` feature moves the code. Writes `architecture.md` and cross-cutting ADRs (never for decisions only read from code). Never creates the project or writes `AGENTS.md` | **drafted** |
| `/setup-agent` | Optional. Write the root `AGENTS.md`: commands found in the repo (test, lint and typecheck run once to confirm), at most a handful of must-follow rules drafted from the code and `architecture.md` plus the developer's own, installed skills to load before each kind of work, installed tools and when to use them, links to `architecture.md` and `CONTEXT.md` instead of copies, and `## Workflow`. In an existing app, existing per-feature docs and ADR folders set the paths. Adds to an existing `AGENTS.md` without rewording it; for an agent that reads its own file instead (Claude Code `CLAUDE.md`, Gemini CLI `GEMINI.md`), adds `@AGENTS.md` to it. Never installs skills or tools, never creates the project, writes only the root file | **drafted** |
| `/features [what it does]` | No argument: plan the v1 feature list into `index.md` and `feature.md` files, round 1 opening with the drafted list in build order; in an existing app, enroll current features as `existing` (grouped by what the user can do, even in code organised by layer), with a `feature.md` only for docs kept elsewhere or code spread across layers. A feature is a capability seen end to end, about three to five tickets; shared groundwork is its own feature only when others depend on it; Later stays in `idea.md`. Without a `## Workflow` section, new homes follow the pattern of existing per-feature docs if the code has one. With an argument: add or revise one feature after a short interview (intent, flows, rules, done when, not doing, screens, depends on, where its home goes); a small change to one feature is sent to `/tickets tweak`; `migrate-<slug>` takes its scope from the `Moving from` note. In an existing app with no `index.md` yet, create it with just that row; the rest can be enrolled later. Unanswered questions go under `## Still to ask` in `index.md` with a `Resume with:` line, so `/next` finds them. Moves Parked items for /design into the matching `feature.md`. Never renames a slug or deletes a row that has tickets | **drafted** |
| `/design [feature \| all]` | Optional: nothing later requires a design. No argument, once per app: the design tool first, in a round of its own (settled without asking when `AGENTS.md` Tools or a Parked item names it; ⭐ one the agent reaches through an MCP server, else the developer's own tool fed with prompts the agent writes, else text only, or none to skip design for the whole app). A chosen tool not connected stops the step before any other question, with `Next: /design (after you connect <tool>)`; never installs or configures an MCP server. Then the project (an existing one or ⭐ a new one) and brand, theme, components and rules in a root `DESIGN.md` in the open DESIGN.md format, theme picked from variants generated on the main screen. After approval it creates the project and loads `DESIGN.md` into the tool. Records tool, exports and token source in `architecture.md` `## Design`. With a feature: the screen list and one prompt per screen (ending "only these elements") are saved to `design.md` before round 1; round 1 ends with the trigger, `Generate these <N> screens in <tool>, project <name>? ⭐ yes`, and nothing is sent without that yes. A screen with a tool id is never sent again on a resume. `all`: every feature with screens and no `design.md`, in build order, one interview with one trigger. The developer's own screens are read, never edited. A project that already holds a design system or screens is pulled, not made again: `DESIGN.md` is written from its design system, and each screen is matched to a flow step and recorded with `Prompt: none, made in the tool`; prompts and the trigger cover only missing screens, and a screen fitting no feature is a question (⭐ leave it out, or `/features`). Redesign: `/design` on a finished `DESIGN.md` changes the look (the tool's design system updated and applied to screens where it can, the code theme via `/tickets tweak`); a change named with `/design <feature>` updates the prompts and edits the screens in the tool behind the same trigger, check and approval, replacing the exports. Every screen is checked against `feature.md` (each flow step reached, states shown, nothing added), `DESIGN.md` and `CONTEXT.md`, then approved in round 2; approved screens are exported into `<home>/design/` in whatever form the tool gives. `design.md` records per screen the prompt, what the build must match and what may differ, never which tickets use it. A revision compares the tool's screens with `design.md` and names affected tickets. Never writes app code or tickets | **drafted** |
| `/tickets <feature>` | Split one feature into vertical slices (thinnest end-to-end path first, roughly three to five, more than six asks to split the feature), groundwork in the first ticket that needs it. Stops when the feature is not in the index or is `existing`, its `design.md` has `## Still to ask`, or a feature it depends on has no tickets. `blocked_by` only for real build or test dependencies, naming the specific ticket across features. `tdd` ⭐ no; the Next line also offers `/test <id>` to write the tests first. Checks every Flow step, Rule, Done when and Must match line lands in an Agent checklist, nothing from Not doing, and asks about any value with no named source. Agent items are one test-sized behaviour each plus tests, typecheck and lint; one per Must match line a screen covers; Human checklist only what the agent cannot prove, with `<screen> looks like the design on the device` (or `looks right` with no `design.md`). In a new app with no project yet, the first ticket runs the `## Setup` commands. Ticket files are written before round 1; unanswered questions go under `## Still to ask` in `index.md` with `Resume with: /tickets <feature>`. A revision updates tickets not yet started in place; a started or done ticket that no longer matches is a question (⭐ a new tweak ticket, or reopen). `/tickets tweak <what changes>`: one `tweak` ticket in the home of the feature it touches (`existing` included), else `misc`; creates `index.md` with that one row if missing; more than one ticket of work goes to `/features`; a contradicted Rule or Must match line is updated in the same step. Never writes app code or tests | **drafted** |
| `/build [id \| feature \| what to build]` | One ticket into working code; never writes, edits, skips or deletes a test. Stops on a ticket that is done, `ready-for-human`, blocked, `tdd: yes` with an unticked testable item naming no test (`/test`), or whose feature's tickets or design interview is unfinished. No ticket (tickets skipped): writes one without an interview, scoped from `feature.md` and `design.md`, else `idea.md`, else the text, adding the index row if missing; its Agent checklist alone meets the coverage rule; more than one build session's work is said in one line, with `/tickets` as the way to split. Gate: every value and choice two builders would make differently needs a source in the docs or code; otherwise one interview round saved under the ticket's `## Still to ask`, answers written to the doc that should have held them, `Assumed:` in Notes when the developer says build anyway. Idea → build with no `architecture.md` and no code asks stack and structure and writes them to `architecture.md`; the test runner is `/test`'s. Runs `## Setup` on a new app's first build, then deletes it. Reopen reasons become `Fixed:` Agent items built first. Works down the Agent checklist: an item naming a test is built until that test passes; one with none is built and proven by running it and typecheck, never by adding a test. A named test that contradicts the docs, or an existing test the ticket's change left checking old behaviour, is a `Stuck:` note, `Next: /test <id>`. Ticks each item when proven, fills Changes as it goes; follows `architecture.md`, then nearby code; design exports are reference only, and the build uses the approved files in `<home>/design/`, never the tool's current screen; a screen with no file is fetched read only from a reachable tool, else asked at the gate (⭐ connect the tool, or drop in the file, or build from Must match with `Assumed:`). Out-of-scope problems become `Found:` notes, unworkable items `Stuck:` notes. Never installs an unnamed package. Full suite, typecheck and lint at the end; all ticked and green → `ready-for-human`, `Next: /check <id>`, or `/test <id>` first when an item a test could reach names no test | **drafted** |
| `/test [id]` | A ticket's tests, never app code. Each Agent item a test can reach that names no test gets one, per `test-first`'s rules, at the level `architecture.md` `## Testing` gives (for example Vitest for rules, Playwright for screens). Unticked item, before the build: the interface it calls needs a source in the docs or code, else asked; the test must fail on the missing behaviour; it is named on the item and `tdd: yes` is set, `Next: /build <id>`, which makes them pass and never rewrites them. Ticked item, after the build: must pass and is named after the tick; one failing asks ⭐ reopen (on a `done` ticket, a `Found:` note and `Next: /bugfix`). Sets up the runner `## Testing` names when it is missing; none named is one question, written there. Handles a test `/build` noted `Stuck:` on: fixed to the docs, or kept with `Reopened:` when the code is wrong. Stops on `in-progress` (`/build`) unless such a note exists, blocked and bug (`/bugfix`) tickets | **drafted** |
| `/check [id]` | A fresh pass between `/build` and sign-off, judged from files and commands, never from the conversation (says so when the same session built it). No id: the `ready-for-human` ticket `/next` would name first. Reads the ticket, every file in Changes (not a git diff) and the docs the build was held to; runs suite, typecheck and lint. Reviews the proof (each ticked item's named test exists, passes, would fail without the behaviour, uses the docs' values, goes through a public interface), the scope (What to build, nothing under Not doing or outside the ticket), the conventions (`AGENTS.md`, `architecture.md`, `CONTEXT.md` names, no unnamed package, Must match and `DESIGN.md` tokens), silent decisions (a value with no source and no `Assumed:`) and real bugs. Findings are `must fix` or `consider`, written to Notes as `Check:` lines (replacing an earlier pass, or `Check: clean`). Any must fix asks ⭐ reopen; yes writes `Reopened:` per finding and sets `ready-for-agent`, `Next: /build <id>`. Never edits code, tests, checklists or docs, never ticks or marks done | **drafted** |
| `/bugfix [what's wrong \| id]` | Named `/bugfix` because Claude Code ships `/debug` and `/bug`, and VS Code Copilot Chat ships `/fix`. First sorts the request: broken in a ticket not yet done → `/next reopen`; working as `feature.md` says → `/tickets tweak`; a typo → no workflow. Otherwise reproduces the bug as a failing test through `test-first` (asking only for facts the developer alone has); not reproduced → a ticket with `Stuck: not reproduced`, never a fix on a guess. Writes the bug ticket as soon as it is reproduced (home where the symptom shows, else `misc`; `in-progress`), so a stopped session resumes. Narrows down one guess at a time, each recorded as `Tried: <guess> → <result>`, to the root cause, never a symptom patch; temporary probes removed. Read-only git history only; `bisect` is given to the developer as a command. The smallest fix at the cause; expected behaviour missing from the docs is asked and written to `feature.md` Rules; a fix needing a new flow goes to `/features` or `/tickets tweak`; the same cause elsewhere is a `Found:` note. The repro test stays as the regression test. Suite, typecheck and lint → `ready-for-human`, `Next: /check <id>`. Bug tickets are always `/bugfix`'s: `/build` and `/next` send them there | **drafted** |
| `/next` | Where am I, what's next; `/next done <id>` to sign off, `/next reopen <id> <reason>`. Searches tickets for frontmatter fields and `Found:`, `Stuck:` and `## Still to ask` lines instead of opening them. Finds any unfinished interview (`idea.md`, `architecture.md`, `AGENTS.md`, `DESIGN.md`, `design.md`, `index.md`, a ticket's gate). Lists open `Found:` notes as work; once everything is done, shows `idea.md` Done when for the developer to confirm v1 | **drafted** |

### Shared rules (loaded by the agent, not typed)

Marked `user-invocable: false`, so agents that honour it (Claude Code, Copilot) keep them out of the slash menu while still loading them.

| Skill | Job | Draft |
|---|---|---|
| `workflow-files` | Paths, index, ticket format and how each section is written (checklists, coverage, `design`, `tdd`), statuses, lanes, what builds and reviews read and how they run commands, a new session per ticket, Next line | **drafted** |
| `interview` | Draft every answer first and ask only where a wrong guess changes what gets built. Two rounds, three at most, up to eight questions each, numbered Q1… across rounds, each with ❓ and a ⭐ recommended answer; `ok` accepts every ⭐. The picker only for rounds of four or fewer. Saves to the target file after every round, with unanswered questions under `## Still to ask`, so a new session re-shows the same questions | **drafted** |
| `glossary` | Maintain `CONTEXT.md` and write ADRs to the right folder by the ADR rule | **drafted** |
| `test-first` | Never typed: `/bugfix` loads it for a bug's repro, `/test` for what a good test is; `/build` never does. Reads runner, levels and test locations from `architecture.md` `## Testing`, runs the touched tests once for a baseline, then per Agent item: one failing test (failing on the behaviour, not setup), the least code to pass, tidy while green, back to the caller to tick. Never a test ahead of the current item (writing them all first is `/test`'s), never weakened or deleted to get green. Tests go through public interfaces, fake only the edges, use the docs' exact values. Non-test items (tests pass, lint, visual Must match) are proven by running them; a bug's repro is the first failing test. No working test command → asks ⭐ set it up in this ticket, or prove the fix without a test | **drafted** |

### Utilities (typed by the developer, outside the workflow)

Not lanes and not steps: no ticket, no status, no `Next:` line, and `/next` does not list them. They may read workflow files but never write to `.workflow/`, `AGENTS.md`, `CONTEXT.md` or `DESIGN.md`. Marked `disable-model-invocation: true`, so they cost no context until typed; Codex ignores that field and reads `agents/openai.yaml` (`policy: allow_implicit_invocation: false`) beside the skill instead.

| Skill | Job | Draft |
|---|---|---|
| `/promo [what to promote \| slug]` | A promo video for the product, in fixed order: Reel (9:16) hook → optional sting → content → outro; long-form (16:9) hook → intro → content → outro. Brand comes from a brand profile, never from the skill, including clip lengths and preferred scene types: `.promo/brand.md` in the project, else `~/.promo/brand.md` (cloud agents see only the project one); none → a setup interview drafted from `DESIGN.md` and the project's logo and theme files. The story comes from `idea.md`, `index.md`, each feature's `feature.md` and `design.md`, `CONTEXT.md` and the live app: three proof moments a camera can show, taken from Flow steps and Done when. Steps: profile → `brief.md` (approved) → `beats.md` (approved) → tool check (`ffmpeg`, headless browser; missing → install or stop with the plan) → scenes → render → checks (stills per beat, sound sync, safe zones, captions, length, no real data). Scenes are generated on a stepped clock (frame-exact, repeatable) or filmed as scripted Playwright runs of the real app (native apps: the developer records, the skill trims). All output in `.promo/<slug>/`, with `scenes/` and `renders/` gitignored; resumes from the first missing or unapproved file | **drafted** |

### Ideas to bring into specific skills

- Split long docs into "what the builder needs" and "why we decided" so builds don't pay for history. Section-level reading (`workflow-files` Reading and running) is the first step.
- `/check` could optionally run on a different model than the one that wrote the code.

## 7. Naming and packaging

- **Repo:** `skills` (install reads as `<user>/skills`). Use `<name>-skills` only if more sets are published later.
- **Plugin name:** `edatolayta-skills`, the developer's account plus `-skills`, so commands read `/edatolayta-skills:next`. The marketplace is `edatolayta`, so the install is `/plugin install edatolayta-skills@edatolayta`. Installed with `npx skills add` instead, commands have no prefix.
- **Avoid built-in command names** in every supported agent, not only Claude Code. Claude Code has `/status`, `/review`, `/debug` and `/bug`, and VS Code Copilot Chat has `/fix`, which is why the status skill is `/next`, review is `/check` and the bug skill is `/bugfix`. `/test` matches no built-in; Copilot Chat's `/tests` and `/setupTests` are the nearest. Codex invokes skills with `$`, so its built-ins don't clash.
- **Packaging:** a Claude Code plugin (`.claude-plugin/plugin.json` and `.claude-plugin/marketplace.json`, whose one entry has `source: "./"`) with skills under `skills/<name>/SKILL.md`. Copilot CLI reads the same `.claude-plugin/` manifests, so one marketplace serves both. `plugin.json` carries a `version`; Claude Code offers an update only when it changes. Also installable with `npx skills add <user>/skills`, or by copying `skills/` into the agent's skills folder (Codex `.agents/skills/`, Copilot `.github/skills/`), keeping the folders side by side.
- **Releasing:** `main` holds only released work, because `npx skills` and hand copies always take `main`. Work happens on short-lived branches merged by pull request; no long-lived `develop` branch. A release bumps `version` in `plugin.json` (semantic versioning: on `0.x` a breaking change such as a renamed skill or a changed `.workflow/` format bumps the minor, anything else the patch; `1.0.0` once names and file format are stable), merges to `main`, tags `vX.Y.Z` and creates a GitHub Release with generated notes plus a hand-written line for each breaking change. No `CHANGELOG.md` and no release automation. The developer runs every git and release step.
- **No dependency** on any other plugin or skill set.
- **Avoid running alongside another skill set with overlapping skills** (another TDD or interview skill), since similar skills compete to trigger on the same request.

## 8. Open questions

1. In existing apps, should tickets inside the code tree be committed (team visibility) or gitignored (personal)? A team choice; the workflow never commits either way.
2. Existing app code organised by feature vs by layer: by layer means `feature.md` lists paths across several folders. (`/setup-agent` writes only the root `AGENTS.md` either way; `/features` groups by what the user can do and lists one path per layer.) Still to try on a real by-layer codebase.
3. Whether `/check` should run on a different model by default.
4. A spike lane: a time-boxed experiment for when the build gate's question can't be answered without trying something.
5. Removing a built feature. Today only a planned row with no tickets can be removed.
6. Monorepos with more than one app: one `architecture.md` and one `.workflow/` per app, or one for the repo.
7. Release and deploy: a step of its own, or out of scope like git (then say so in `rationale.md`).
8. Testing the skills themselves: a small fixture repo per lane (empty app, existing by-layer app) with the files each step should write.
9. A format version for workflow files, so a later change to the ticket shape can tell old files from new.

## 9. Next steps

1. Try `/idea`, `/architect`, `/setup-agent`, `/features`, `/design`, `/tickets` and `/build` on a real app idea, including a lane that skips tickets, to test `interview` and `glossary` early.
2. Try the full flow on a real project, then the adopt lane on an existing one.
