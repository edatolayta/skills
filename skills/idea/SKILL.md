---
name: idea
description: Interview the developer about an app idea and write it to .workflow/idea.md, with settled terms in CONTEXT.md. Use when starting a new app, defining what an app is for and what v1 includes, revising the app's idea or scope, or resuming an unfinished idea interview.
---

Load `workflow-files` (paths, Next line), `interview` (how to ask and save) and `glossary` (CONTEXT.md) first if they are not loaded. Skills in this set sit side by side: where one cannot be loaded by name, read `../<name>/SKILL.md`.

This step decides what the whole app is and what v1 includes. It does not pick a stack, plan features in detail or design screens. Later steps do that.

## 1. Gather before asking

- Find the control folder from the root `AGENTS.md` `## Workflow` section (default `.workflow`).
- The pitch is one capability added to an app that already has `idea.md` or code (for example "add an owner's PIN code") → this is not an idea. Say so and stop with `Next: /features <the pitch>` for a new feature, or `Next: /tickets tweak` for a small change to an existing one. Revise `idea.md` only when the pitch changes who the app is for or what v1 includes.
- `idea.md` has `## Still to ask` → resume the interview from it, following `interview`.
- `idea.md` exists otherwise → this is a revision. Interview only what the developer wants to change, and edit it in place.
- Read whatever in the repo already describes the app (README, docs, notes, `CONTEXT.md`) and use what it answers.
- The repo already has code → `idea.md` is optional. Say so once. If the developer wants it, describe the app from the code and docs, and interview only where it goes next.
- Use the text after `/idea` as the pitch. Anything it says about the topics below is settled; don't ask it again.
- With no pitch and nothing in the repo, show this outline and ask the developer to fill in what they know and leave the rest blank. It is the one question with no recommended answer.

```
/idea
Name:
Problem:
Users:
Core flows:
v1 / later / not doing:
Constraints:
Done when:
```

## 2. Interview

Topics, following `interview`:

1. **Problem**: who has it, and what they do today instead.
2. **Users**: each kind of user and what they need. Name the primary one.
3. **Core flows**: the few things a user does from start to finish, from their point of view.
4. **Scope**: what is in v1, what comes later, what the app will never do. Push for a small v1: recommend moving anything the core flows don't need to Later.
5. **Constraints**: platforms (web, iOS, Android, desktop), accounts and sign-in, offline use, payments, personal or sensitive data, integrations, deadline.
6. **Done when**: what the developer will see that proves v1 works.

When the developer uses a domain word that could mean more than one thing, or two words for the same thing, settle one term and its meaning.

If the developer brings up stack, architecture or screen details, don't decide them here. Record them under Parked and move on.

## 3. Write

`<control folder>/idea.md`, written after each round as `interview` says, in this shape, dropping empty sections:

```markdown
# <App name>
<One sentence: what it is and who it is for.>

## Problem
## Users
## Core flows
1. <Flow name>: <steps from the user's view>
## Scope
### v1
### Later
### Not doing
## Constraints
## Done when
- <observable outcome>
## Open
- Q<N> <question> ⭐ <recommended answer> · needed by /<step>
## Parked
- <for /architect or /design>: <what the developer said>
## Still to ask
<only while the interview is unfinished>
```

Add the settled terms to `CONTEXT.md` following `glossary`.

## 4. Report

Name the files written and list the v1 scope in a line or two, then finish as `interview` says. The Next line:

- New app: `Next: /architect`, to pick a stack that fits the constraints. Add "or /build to build v1 straight away" when v1 is a single core flow.
- Repo with code: `Next: /features`.
