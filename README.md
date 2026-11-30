# skills

An app development workflow for AI coding agents: idea, architecture, agent setup, features, design, tickets, build, review, and debugging. It works on new apps and on existing codebases, and keeps all state in local files. It never touches git; you review and commit.

Work in progress. See `docs/design.md`.

## Install

Claude Code, as a plugin (commands read `/edatolayta-skills:next`):

```
/plugin marketplace add edatolayta/skills
/plugin install edatolayta-skills@edatolayta
```

Any agent, as plain skills (commands read `/next`):

```
npx skills add edatolayta/skills
```

Start with `/next`: it tells you where you are and what to run.
