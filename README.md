# Development Workflow for AI Coding Agents

An app development workflow for AI coding agents: idea, architecture, agent setup, features, design, tickets, build, tests, review, and debugging. It works on new apps and on existing codebases, and keeps all state in local files. It never touches git; you review and commit.

## Install

The plugin installs from the `edatolayta` marketplace, which is this repo. Add the marketplace first, once per machine, then install the plugin. Running the install line alone fails with "not found in marketplace" or "Marketplace not found", because your agent doesn't know the marketplace yet.

Claude Code, as a plugin (commands read `/edatolayta-skills:next`). From a terminal:

```
claude plugin marketplace add edatolayta/skills
claude plugin install edatolayta-skills@edatolayta
```

Or inside a Claude Code session, run the two lines one at a time, then restart Claude Code:

```
/plugin marketplace add edatolayta/skills
/plugin install edatolayta-skills@edatolayta
```

GitHub Copilot CLI, as a plugin from the same marketplace:

```
copilot plugin marketplace add edatolayta/skills
copilot plugin install edatolayta-skills@edatolayta
```

Any agent, Codex included, as plain skills (no marketplace needed):

```
npx skills add edatolayta/skills
```

Or copy the folders under `skills/` into the agent's skills folder, keeping them side by side (the skills load each other by relative path):

| Agent | Project folder | User folder | Run a skill |
|---|---|---|---|
| Claude Code | `.claude/skills/` | `~/.claude/skills/` | `/next` |
| Codex | `.agents/skills/` | `~/.agents/skills/` | `$next` |
| GitHub Copilot (VS Code, CLI) | `.github/skills/` | `~/.copilot/skills/` | `/next` |

## Update

Skills ship in numbered releases, listed with their changes on the GitHub Releases page. Get the latest the same way you installed them. Updating replaces only the skills; your `.workflow/` files, `AGENTS.md`, `CONTEXT.md` and `DESIGN.md` stay as they are.

Claude Code plugin, from a terminal: refresh the marketplace first, so it sees the new version, then update the plugin and restart Claude Code.

```
claude plugin marketplace update edatolayta
claude plugin update edatolayta-skills@edatolayta
```

GitHub Copilot CLI plugin:

```
copilot plugin marketplace update edatolayta
copilot plugin update edatolayta-skills
```

Installed with `npx skills`:

```
npx skills update
```

Copied by hand: delete the old skill folders and copy the new `skills/` folders in their place, so a skill that was renamed or removed does not linger (`fix` became `bugfix`, for example).

## How it works

- **Files, not chat.** Every step writes to the repo (`.workflow/`, `AGENTS.md`, `CONTEXT.md`, `DESIGN.md`). Close the session, open a new one, and it picks up from the files.
- **One `Next:` line.** Every skill ends by telling you the one command to run next, and why. When unsure, run `/next`.
- **Interviews with answers drafted.** Questions come numbered, each with a ⭐ recommended answer. Reply `ok` to accept every ⭐, or answer only the ones you disagree with. A stopped interview resumes where it left off.
- **Tickets with two checklists.** The agent ticks its own checklist as it proves each item; you tick the Human checklist and sign off. Only you mark a ticket `done`.
- **You own git.** The workflow never commits, branches or pushes. Review the changes and commit when you are happy.

## The skills

| Command | What it does |
|---|---|
| `/next` | Where am I, what's next. `/next done <id>` signs off a ticket, `/next reopen <id> <reason>` sends one back |
| `/idea` | Interview the app idea and v1 scope into `.workflow/idea.md` |
| `/architect` | Decide (new app) or describe (existing app) the stack, structure and patterns |
| `/setup-agent` | Optional. Write `AGENTS.md`: commands, your rules, skills and tools to load |
| `/features [what it does]` | Plan every feature, or add or revise one |
| `/design [feature \| all]` | Optional. Set brand and theme once, then design a feature's screens, or pull ones already made in Figma or Stitch. Run again with a change to redesign |
| `/tickets <feature>` | Split a feature into tickets. `/tickets tweak <what changes>` makes one small-change ticket |
| `/build [id \| feature \| what to build]` | Build one ticket into tested code |
| `/test [id]` | Optional. Write a ticket's tests: before `/build` for TDD by hand (all failing, the build makes them pass), or after it for items with no test |
| `/check [id]` | Review a built ticket in a fresh pass before you sign it off |
| `/bugfix [what's wrong \| id]` | Reproduce a bug as a failing test, fix the root cause |

`workflow-files`, `interview`, `glossary` and `test-first` are shared rules the commands load on their own. You never type them.

### Utilities

Typed by hand, outside the workflow: they read the workflow's files but never change them, and `/next` does not track them.

| Command | What it does |
|---|---|
| `/promo [what to promote \| slug]` | Plan and render a promo video for the product: a Reel (hook → content → outro) and/or a long-form promo (hook → intro → content → outro). The look comes from a brand profile, `.promo/brand.md` in the project or your personal `~/.promo/brand.md`; the story comes from `idea.md`, the features and the live app. Work goes in `.promo/<slug>/` |

This README uses the short form (`/next`). Use your agent's form instead: `/edatolayta-skills:next` with the Claude Code plugin, `$next` in Codex.

## Scenarios

Pick the one that matches what you are doing. Every later step is a suggestion: when a scenario says a step is optional, skipping it is fine.

### Every ticket: build, check, sign off

All the scenarios that write code end in this loop, one ticket at a time.

```mermaid
flowchart LR
    B["/build id"] --> C["/check id"]
    C -- must fix --> R[reopen] --> B
    C -- clean --> H["Human checklist<br/>(you)"]
    H -- passes --> D["/next done id"]
    H -- fails --> R
    D --> N["/next"]
```

1. `/build <id>` works down the Agent checklist, ticking each item, then moves the ticket to `ready-for-human`. It writes no tests and never edits one. Tests your way: `/test <id>` before the build writes every item's failing test and the build makes them pass (TDD by hand); after the build it adds tests for items that have none.
2. `/check <id>` reviews it in a fresh session: the tests really prove each item, nothing out of scope, conventions followed. A `must fix` finding offers to reopen the ticket.
3. You run the app, go through the Human checklist, review the diff and commit.
4. `/next done <id>` signs it off. Anything that failed reopens the ticket with your note.
5. `/next` names the ticket that sign-off unblocked.

Start each `/build`, `/bugfix` and `/check` in a new session (or clear the context) so one ticket's work does not crowd the next.

### 1. A new app, from idea to v1

You have an idea and an empty folder.

```
/idea                  what the app is for, who uses it, v1 scope, done when
/architect             stack, folder structure, patterns, testing
/setup-agent           optional: your rules, stack skills, tools
/features              the v1 feature list in build order
/design                optional, once: design tool, brand and theme
/design <feature>      optional, per feature with screens
/tickets <feature>     3 to 5 tickets with blockers and checklists
/build <id>            then the ticket loop above
```

Example, a habit tracker:

1. `/idea` with "a habit tracker for people who keep forgetting streaks". The agent drafts answers for the problem, users, core flows and v1 scope; you reply `ok` or correct a few. It writes `idea.md` and starts `CONTEXT.md` with terms like *habit* and *streak*.
2. `/architect` proposes a stack fitted to the idea's constraints and the tools you know, and records the create-project commands. The first build runs them.
3. `/features` drafts `accounts`, `habits`, `streaks`, `reminders` in build order. Approve or reorder.
4. `/design` picks the tool (Stitch, Figma, your own, text only, or none) and sets the theme. `/design habits` writes one prompt per screen and generates them only after your yes. Already designed in Figma or Stitch? Pick that project and `/design` pulls its design system and screens instead of generating them.
5. `/tickets accounts` splits the first feature. The first ticket sets up the project.
6. Run the ticket loop until `/next` reports everything done. It then lists `idea.md`'s Done when for you to confirm v1.

### 2. A new app, fast: skip the planning

You want something working today and are fine deciding as you go.

```
/idea                       optional, but gives the build a scope
/build <what to build>      writes the one ticket it needs, then builds it
```

`/build` asks the stack, structure and test runner at its gate when there is no `architecture.md`, and writes them down for next time. Anything the skipped steps would have decided is asked there too, in one round. Other shortcuts that work the same way:

- idea → features → `/build <feature>`: one ticket per feature, no split.
- architect → features → `/build <feature>`.

If `/build` says the work is more than one session's worth, split it with `/tickets <feature>`.

### 3. An existing app: add one feature

You have a codebase that has never used the workflow and want to add something new to it, without enrolling the whole app first.

```
/architect                  optional: describes the current stack and patterns from the code
/setup-agent                optional: keep feature docs beside the code, e.g. src/features/<slug>/docs
/features <what it does>    short interview; creates index.md with this one row
/design <feature>           optional, if it has screens
/tickets <feature>          or /build <feature> to build it as one ticket
/build <id>                 then the ticket loop
```

Without `/architect`, the build follows the patterns in the nearby code. Running it once is worth it on a large codebase: the agent writes down what the code already does, with an example path per pattern, so every build follows the same conventions.

### 4. An existing app: adopt the workflow fully

You want `/next` to show the whole app, old features included.

```
/architect          describe the current architecture from the code
/setup-agent        optional: commands, rules, where feature docs live
/features           enroll current features as existing, linking their docs
```

Existing features show as done and are never split into tickets. From here, new work is scenario 3, small changes are scenario 5 and bugs are scenario 6. Docs you had before stay where they are and are linked, never moved or rewritten.

### 5. A small change

A new field, a changed label, a rule tweak, a refactor or a dependency upgrade that keeps behaviour.

```
/tickets tweak <what changes>     one tweak ticket in the closest feature's home
/build <id>                       then the ticket loop
```

Example: `/tickets tweak show the streak count on the habit card`. The ticket lands in the `habits` home with both checklists; if the change contradicts a rule in `feature.md`, the rule is updated in the same step. A refactor's ticket requires the existing tests to pass unchanged.

If it turns out to be more than one ticket of work, the agent sends you to `/features <what it does>` instead.

### 6. A bug

Something that was built or signed off is broken, throws, shows the wrong thing or is slow.

```
/bugfix <what's wrong>     reproduce, narrow down, fix the root cause
/check <id>                fresh review
/next done <id>            after you confirm the fix
```

1. `/bugfix` first sorts the request: a ticket not yet done goes back with `/next reopen`; behaviour that matches `feature.md` is a change, not a bug, so it becomes a tweak; a typo needs no workflow.
2. It reproduces the bug as a failing test and writes the bug ticket right away, so a stopped session can resume with `/bugfix <id>`. A bug it cannot reproduce is recorded as stuck, never fixed on a guess.
3. It tries one guess at a time, recording each, until it finds the cause, then makes the smallest fix there. The failing test stays as the regression test.
4. For `git bisect` or anything else that changes git state, it gives you the command to run.

### 7. Coming back to a project

A new session, a new day, or someone else's repo.

```
/next
```

It reads the workflow files and reports what is waiting on you, what is in progress, what is ready, what is blocked and any problems found during builds, then names one next step. It finds unfinished interviews too: if `/architect` stopped halfway, `/next` sends you back to it and the same questions come up again.

`Found:` notes are things a build noticed outside its ticket. `/next` lists them until a tweak or bug ticket takes them on.

### 8. Changing the architecture

Replacing a framework, a database, the folder layout or a pattern.

```
/architect                 interview the target and how to get there; writes a superseding ADR
/setup-agent               if AGENTS.md describes what changed
/features migrate-<slug>   the move itself, scoped from architecture.md
/tickets migrate-<slug>
/build <id>                then the ticket loop
```

Until the migration feature is done, `architecture.md` records both the target and where the old way still lives, so builds in the meantime know which to follow.

### 9. A trivial edit

A typo or a colour. Skip the workflow and just ask the agent. The rule of thumb: if you would want a checklist to review, make a ticket; if not, don't.

## Where things end up

```
AGENTS.md            agent rules and the ## Workflow map (from /setup-agent)
CONTEXT.md           the app's glossary
DESIGN.md            brand and theme (apps with screens)
.workflow/
  index.md           every feature, its home, build order
  idea.md
  architecture.md
  adr/               decisions that span features
  features/<slug>/
    feature.md       what it does, rules, done when
    design.md        screens and what the build must match
    tickets/NN-<slug>.md
.promo/              only if you use /promo
  brand.md           optional: this product's own video branding
  <slug>/            one promo: brief, beats, scenes, renders
```

Feature homes can live beside the code instead (for example `src/features/<slug>/docs/`); `index.md` records where each one is. The full layout and every decision are in `docs/design.md`, and why each piece exists is in `docs/rationale.md`.
