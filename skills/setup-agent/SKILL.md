---
name: setup-agent
description: Optional step that writes the root AGENTS.md - commands, the developer's must-follow rules, skills to load before coding, tools, and the ## Workflow map of where workflow files live. Use when the developer wants rules every agent session follows, wants stack skills or tools loaded before coding, wants feature docs kept somewhere other than .workflow, after /architect changed something AGENTS.md describes, or to resume an unfinished agent setup.
---

Load `workflow-files` (paths, Next line) and `interview` (how to ask and save) first if they are not loaded. Skills in this set sit side by side: where one cannot be loaded by name, read `../<name>/SKILL.md`.

This step is optional. Without it, every skill uses the default paths in `workflow-files` and the patterns in `architecture.md`. It writes `AGENTS.md` and its import into the agent's own instruction file, nothing else: it does not create the project, install anything, or change decisions in `architecture.md`.

## 1. Gather before asking

- `AGENTS.md` has `## Still to ask` → resume the interview from it, following `interview`.
- `AGENTS.md` has `## Workflow` → this is a revision. Re-check commands, paths and skill names against the repo and fix what drifted, including anything that still describes an old way `architecture.md` has replaced. Interview only what the developer wants to change.
- Read every agent instruction file already in the repo (`AGENTS.md`, `CLAUDE.md`, `GEMINI.md`, `.cursor/rules/`, `.github/copilot-instructions.md`, nested `AGENTS.md`), `architecture.md`, and its Parked items for /setup-agent.
- **Commands**: find dev, build, test (all, and one file), lint, format and typecheck in manifests, scripts and CI config. No project yet → take them from `architecture.md` and mark them unverified.
- **Where things live**, existing app only: existing per-feature docs folders (for example `src/features/*/docs`) set the pattern for new feature homes; an existing ADR folder becomes the cross-cutting ADR path. Otherwise keep the defaults.
- **Skills**: from the skills installed in this session, pick the ones that fit the stack or a kind of work (UI, a framework, testing). Leave out this workflow's own skills; they load themselves.
- Treat the text after `/setup-agent` as the developer's rules. Anything it settles is not asked.

## 2. Interview

Topics, following `interview`. Usually one round.

1. **Rules**: what the agent must always or never do. Draft at most five from the code and `architecture.md`, only ones an agent would get wrong on an ordinary task without being told: the package manager, generated or vendored files never edited by hand, old code under a `Moving from` that must not be copied, asking before adding a dependency. Ask what else the developer wants.
2. **Before coding**: which skills to load before which kind of work. Recommend the ones found above.
3. **Tools**: MCP servers or CLIs the agent should use for a job (docs lookup, code search, design), and when. Recommend only tools already installed that fit; otherwise none.
4. **Where things live**: only when the existing docs suggest a home pattern other than the default, or two patterns compete.

Commands are found, not asked. Ask only when one the workflow needs is missing, such as no test command at all.

## 3. Write

Every line of `AGENTS.md` is read in every session. Put in only what every session needs, link the rest, and never repeat what `architecture.md`, `CONTEXT.md` or another agent file already says. Write it after each round as `interview` says, in this shape, dropping empty sections:

```markdown
# <App name>
<One sentence: what it is, and the stack in a few words.>

## Commands
- Test: `pnpm test` · one file: `pnpm test <path>`
## Rules
- <always or never, one line each>
## Before coding
- Load `<skill>` before <kind of work>.
## Tools
- <tool>: <what for, and when>
## Read when needed
- .workflow/architecture.md: stack, structure, patterns
- CONTEXT.md: domain terms
## Workflow
- Control folder: .workflow
- New feature homes: .workflow/features/<slug>
- Cross-cutting ADRs: .workflow/adr
## Still to ask
<only while the interview is unfinished>
```

- `AGENTS.md` existed before the workflow → add the missing sections and lines; never reword or delete the developer's lines. A line that clashes with `architecture.md` is a question.
- Run test, lint and typecheck once each to confirm they work. Never run deploy, migrations, seeds or anything else that changes data or leaves the machine. A command that fails is left out and reported.
- A skill or tool the developer names that is not installed is recorded with a note that it must be installed first. Never install or download skills or tools yourself.
- Changing a `## Workflow` path moves nothing. Existing feature homes stay where `index.md` says; only new ones follow the new path.
- Write only the root `AGENTS.md`. Leave nested agent files as they are.
- Codex, Copilot and Cursor read `AGENTS.md` themselves. An agent that reads its own file instead (Claude Code `CLAUDE.md`, Gemini CLI `GEMINI.md`) gets an import of it: no such file → create it with the single line `@AGENTS.md`; one that does not import it → add `@AGENTS.md` as its first line.
- Once Parked items for /setup-agent are recorded, delete them from `architecture.md`.

## 4. Report

Name the files written, list the rules and skills in a line each, and name any command that failed or is unverified. Then finish as `interview` says. The Next line:

- `architecture.md` has a `Moving from` whose `migrate-<slug>` feature is not in `index.md` → `Next: /features migrate-<slug>`.
- No `index.md` → `Next: /features`, to list the features.
- Otherwise → `Next: /next`.
