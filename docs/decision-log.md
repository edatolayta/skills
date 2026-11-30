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
