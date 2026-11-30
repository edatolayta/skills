# Development Workflow for AI Coding Agents

An app development workflow for AI coding agents: idea, architecture, agent setup, features, design, tickets, build, review, and debugging. It works on new apps and on existing codebases, and keeps all state in local files. It never touches git; you review and commit.

Work in progress. See `docs/design.md`.

## Install

Claude Code, as a plugin (commands read `/edatolayta-skills:next`):

```
/plugin marketplace add edatolayta/skills
/plugin install edatolayta-skills@edatolayta
```

GitHub Copilot CLI, as a plugin from the same marketplace:

```
copilot plugin marketplace add edatolayta/skills
copilot plugin install edatolayta-skills@edatolayta
```

Any agent, as plain skills:

```
npx skills add edatolayta/skills
```

Or copy the folders under `skills/` into the agent's skills folder, keeping them side by side (the skills load each other by relative path):

| Agent | Project folder | User folder | Run a skill |
|---|---|---|---|
| Claude Code | `.claude/skills/` | `~/.claude/skills/` | `/next` |
| Codex | `.agents/skills/` | `~/.agents/skills/` | `$next` |
| GitHub Copilot (VS Code, CLI) | `.github/skills/` | `~/.copilot/skills/` | `/next` |

Start with `next`: it tells you where you are and what to run.
