---
name: architect
description: Decide or describe the app's architecture - stack, data, folder structure, patterns, testing and deploy - and write it to .workflow/architecture.md, with ADRs for the hard-to-reverse choices. Use after /idea on a new app, to describe an existing app's architecture from its code, when a new cross-cutting technical decision comes up (a database, a backend, a sign-in provider), to change the current architecture (replace a framework, database, layout or pattern), or to resume an unfinished architecture interview.
---

Load `workflow-files` (paths, Next line), `interview` (how to ask and save) and `glossary` (ADRs) first if they are not loaded. Skills in this set sit side by side: where one cannot be loaded by name, read `../<name>/SKILL.md`.

This step decides how the app is built: the stack, where code goes, and the one way to do each recurring thing. It does not create the project, install packages, write app code or `AGENTS.md`, list features or design screens. Later steps do that.

## 1. Gather before asking

- Find the control folder and the cross-cutting ADR folder from the root `AGENTS.md` `## Workflow` section (defaults `.workflow` and `.workflow/adr`).
- `architecture.md` has `## Still to ask` → resume the interview from it, following `interview`.
- `architecture.md` exists otherwise → this is a revision. Interview only what changes and edit it in place. A change that reverses an ADR supersedes it, following `glossary`.
- No code, and `idea.md` is missing or still has `## Still to ask` → the stack has to fit the idea. Stop with `Next: /idea` unless the developer says to go ahead; then platforms and constraints become round 1 questions.
- Read `idea.md`: constraints, core flows, Later scope, and Parked items for /architect. A Parked item is the developer's stated preference: settled, unless it clashes with a constraint, which makes it a question.
- Treat the text after `/architect` the same way: anything it settles is not asked.
- The repo has code → section 3, otherwise section 2. Replacing something already in use → also section 4.

## 2. New app: decide

Topics, following `interview`:

1. **Shape**: the platforms from `idea.md` and what runs where (one app, app plus own backend, app plus hosted backend service). Recommend the fewest moving parts that serve v1.
2. **Stack**: language, framework, UI library, state, backend.
3. **Data**: where data lives, where the schema is defined, migrations, and offline or sync if a flow needs it.
4. **Services**: providers for sign-in, payments, email, files and anything else the constraints name.
5. **Structure**: the folder layout and the architecture style. Recommend code organised by feature with a thin data layer. Recommend a named style (CQRS, Clean, hexagonal, event-driven) only for a need the app states, such as reads and writes that differ sharply, heavy business rules that must outlive the framework, or infrastructure expected to change; each adds layers agents must place code in. A named style is an ADR.
6. **Patterns**: the one way to handle each concern two agents would handle differently: data access, state, errors, validation, forms, config and secrets, naming, shared code.
7. **Testing**: runner, which levels (unit, integration, end to end), where tests live, plus lint, format and typecheck.
8. **Deploy**: where each part runs and which environments exist.

Skip a topic v1 does not need (no services, nothing to deploy yet): don't ask about it and don't invent something to fill it.

How to recommend:

- What the developer already builds with outweighs everything but a hard constraint. If neither the repo nor Parked says, ask it in round 1.
- Prefer mainstream, well documented tools with one obvious way to do things; agents write better code in them. No layer v1 does not need.
- Check current stable versions with a docs or search tool when one is available, not from memory.
- Every constraint in `idea.md` is met by something in Stack, Data, Services or Patterns, or goes to Open.
- A Later item that is costly to add without an early choice (offline use, several organisations sharing one app, more than one language) is decided now. The rest of Later waits.

## 3. Existing app: describe, then decide

- Describe what the code does, not what it should do: stack and versions from manifests and lockfiles, the folder layout, whether it is organised by feature or by layer, any named architecture style the code follows, and each pattern with one example file path.
- An existing architecture doc is linked under `## Existing docs`, not copied or rewritten. Describe only what it does not cover.
- Two patterns for one concern → ask which one new code follows. Moving old code over is a ticket, not part of this step.
- Interview only new decisions: what the developer's request or Open items need that the code does not settle. A decision that replaces something already in use → section 4.
- Never write an ADR for a decision read from the code; its trade-off is unknown. ADRs are for decisions made in this interview.

## 4. Changing the architecture

When the request replaces something already in use (a framework, the database, the folder layout, a pattern):

- No `architecture.md` yet → describe only what the change touches, as section 3 says. The rest can be described later.
- Interview the target and the move: does new code switch now while old code moves over feature by feature (recommend this), or does everything move before new work continues? What must keep working during the move (stored data, sign-in, live users)?
- Write an ADR whose Context is the current way and why it no longer fits. If an ADR covers the old way, supersede it.
- Until the move is done, record both in the section the change touches: the target as the rule for new code, then where the old way still lives, so old code is never copied as the pattern: `- **State**: Zustand stores in features/<slug>/store.ts. Moving from Redux, still in src/store/ until migrate-to-zustand is done · [0004](adr/0004-zustand.md)`.
- The move is a feature, `migrate-<slug>`, whose tickets move the code. This step writes none of it.
- A revision that finds a `Moving from` whose migration feature is all done deletes the old way.

## 5. Write

`<control folder>/architecture.md`, written after each round as `interview` says, in this shape, dropping empty sections:

```markdown
# Architecture
<One or two sentences: what runs where.>

## Stack
| Layer | Choice | Version | Why |
|---|---|---|---|
| Backend | Supabase | 2 | Sign-in, database and files in one hosted service · [0001](adr/0001-hosted-backend.md) |
## Data
## Services
## Structure
<top-level folders, one line each>
- Organised by: feature | layer
- Style: <named style and its layers, if any>
- New feature code goes in: <path>
## Patterns
- **<Concern>**: <the one way>. Example: <path>
## Testing
## Deploy
## Design
<written by /design: the design tool, its exports and where tokens live>
## Setup
<new apps, until the project exists: the commands that create it, in order>
## Existing docs
- <path>: <what it covers>
## Open
- Q<N> <question> ⭐ <recommended answer> · needed by /<step>
## Parked
- <for /setup-agent or /design>: <what the developer said>
## Still to ask
<only while the interview is unfinished>
```

Write an ADR, following `glossary`, in the cross-cutting folder for each decision that meets the ADR rule, and link it from the Why column. Most picks don't qualify; their reason is the few words in Why.

Once the Parked items for /architect are recorded here, delete them from `idea.md`.

## 6. Report

Name the files written and give the stack in one line, then finish as `interview` says. The Next line:

- After a change from section 4: `Next: /setup-agent (then /features migrate-<slug>)` if `AGENTS.md` describes the old way, otherwise `Next: /features migrate-<slug>`.
- A revision that changed Stack, Structure or Patterns, when `AGENTS.md` has a `## Workflow` section: `Next: /setup-agent`, to bring `AGENTS.md` in line.
- New app, or a repo with code and no `index.md`: `Next: /features`, to list the features (run `/setup-agent` first only if you want agent rules or stack skills).
- Otherwise: `Next: /features <what it does>` when a decision needs new work, else `Next: /next`.
