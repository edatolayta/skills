# Skills repo

An app development workflow for AI coding agents, packaged as agent skills. It covers new apps, existing apps, small changes and bugs.

## Read first

- `docs/design.md`: every settled decision, the file layout, the skill list and what is still open. Read it before adding or changing a skill.
- `docs/rationale.md`: why each principle and skill exists, and what we chose not to do.
- `docs/decision-log.md`: how the decisions were reached, in order.

## Layout

- Skills: `skills/<name>/SKILL.md`, plus reference files beside it only when they are long and rarely needed.
- Docs: `docs/`.
- Plugin manifest: `.claude-plugin/plugin.json` and `marketplace.json`. The plugin is `edatolayta-skills`; keep the name the same in both files.

## Rules for working in this repo

- Never commit, push, or run any git command that changes state. The developer reviews and commits.
- Write everything originally. No text copied from other skill sets or docs.
- No dependency on any other skill set. Each skill stands alone, except for loading our own shared skills (`workflow-files`, `interview`, `glossary`, `test-first`).
- Keep skills lean. Each line must change what the agent does; cut anything the agent would do anyway. State a rule once and point to it from elsewhere.
- `workflow-files` is the single source of truth for paths, ticket format and statuses. Other skills follow it and never redefine it.
- Every workflow skill ends with one `Next:` line.
- Avoid names that clash with built-in Claude Code commands (for example `/status`, `/review`).
- When a decision changes, update `docs/design.md` in the same change.
