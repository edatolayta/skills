---
name: features
description: Plan the app's features into .workflow/index.md and a feature.md per feature, or add or revise one feature with /features <what it does>. Use after /architect on a new app, to enroll an existing app's current features, to add a new feature (including a migrate-<slug> feature after an architecture change), to revise a feature's scope or the build order, or to resume an unfinished features interview.
---

Load `workflow-files` (paths, index, Next line), `interview` (how to ask and save) and `glossary` (CONTEXT.md, ADRs) first if they are not loaded. Skills in this set sit side by side: where one cannot be loaded by name, read `../<name>/SKILL.md`.

This step decides what gets built, in what order, and what "done" means for each feature. It does not design screens, write tickets or write code. Later steps do that.

Two forms:
- `/features`: plan the whole feature list, or enroll an existing app's features.
- `/features <what it does>`: add one feature, or revise one already in the index.

## 1. Gather before asking

- Find the control folder and the new feature home pattern from the root `AGENTS.md` `## Workflow` section (defaults `.workflow` and `.workflow/features/<slug>`). No `## Workflow` section and the code already keeps docs per feature (for example `src/features/*/docs`) → new homes follow that pattern. Say which pattern you used.
- `index.md` has `## Still to ask` → resume the interview from it, following `interview`.
- Read `idea.md` (core flows, v1 scope, Later, done when), `architecture.md` (structure, `Moving from` notes) and their `## Open` items needed by /features.
- The argument names a feature already in the index, by slug or by what it does → revise its `feature.md`. Interview only what changes.
- The argument is a small change to one existing feature (a field, a label, a rule) → not a feature. Stop with `Next: /tickets tweak`.
- The argument is `migrate-<slug>` → take the target and where the old way lives from the matching `Moving from` note in `architecture.md`.
- No argument, no code, and `idea.md` or `architecture.md` is missing or still has `## Still to ask` → stop with `Next: /idea` or `Next: /architect`, whichever comes first, unless the developer says to go ahead.
- No argument and the repo has code → section 3 first, then section 2 for any planned work.
- Treat the text after `/features` as settled; don't ask what it answers.

## 2. Decide

Draft everything from the files and the code, then ask following `interview`.

For the whole list, round 1 starts with the drafted list (slug, intent, depends on, screens, in build order), and Q1 asks whether to split, merge, rename or reorder, ⭐ as listed. Later questions go to the features where a wrong guess changes what gets built.

What makes a feature:

- A capability a user can see working end to end, sized for roughly three to five tickets. Split a bigger one; merge a smaller one into its closest neighbour.
- Shared groundwork (sign-in, the data layer) is a feature only when others depend on it. Otherwise its work lands in the first feature that needs it.
- Only v1 goes in the index. Later stays in `idea.md` until the developer brings it in.

For each feature:

1. **Slug**: one or two lowercase words, joined with a hyphen, using the glossary term if there is one. It prefixes ticket ids, so never rename one that has tickets. Never `all`, which `/design all` uses.
2. **Intent**: one line, from the user's side.
3. **Flows**: what the user does, step by step.
4. **Rules**: the behaviour two builders would get differently: limits, permissions, what happens on failure or empty data.
5. **Done when**: what the developer will see that proves it works.
6. **Not doing**: what someone could assume is included and is not.
7. **Depends on**: features whose tickets must be done before this one can be built or tested. No cycles.
8. **Screens**: yes if it adds or changes a screen.
9. **Home**: from the pattern above. Ask only when the repo suggests more than one place.

Order rows by build order: dependencies first, then the flow that proves the app's done when soonest. A `migrate-<slug>` feature goes before the features whose code it moves.

## 3. Existing app: enroll

- List the features the code already has: feature folders, routes, screens, modules, and their docs. Code organised by layer → group by what the user can do, not by folder.
- Each becomes an index row with `State: existing`. Its home is its own docs folder if it has one, otherwise where the pattern puts it, created only when a tweak or bug ticket needs it.
- Write a `feature.md` for an existing feature only when an agent could not find something from its home: docs kept elsewhere, or code spread across layers (one path per layer). Never write Flows or Done when for it.
- Ask only where the grouping is unclear (one feature or two, which name). Never create tickets for existing features.

## 4. Write

`<control folder>/index.md` in the shape `workflow-files` gives, written after each round. A single feature in a repo with no `index.md` creates it with just that row; the rest can be enrolled later. Unanswered questions go under `## Still to ask` at the end of `index.md`, for either form, starting with the line `Resume with: /features <argument>`, so `/next` finds the unfinished interview from the index alone.

`<home>/feature.md` for each new or revised feature, in this shape, dropping empty sections:

```markdown
# <Feature name>
<One sentence: what the user can do once it ships.>

## Flows
1. <Flow name>: <steps from the user's view>
## Rules
- <behaviour that must hold>
## Done when
- <observable outcome>
## Not doing
## Code
- <existing path this feature changes or builds on>: <what is there>
## Docs
- <existing doc>: <what it covers>
## Open
- Q<N> <question> ⭐ <recommended answer> · needed by /<step>
## Parked
- for /design: <what the developer said>
```

- Settled terms go to `CONTEXT.md` following `glossary`. A decision only this feature cares about that meets the ADR rule goes in its home `adr/`.
- Move Parked items for /design from `idea.md` and `architecture.md` into the feature they belong to, then delete them from the source file.
- Never delete an index row whose feature has tickets. Removing a planned one without tickets is a question.

## 5. Report

Name the files written and show the index rows added or changed, then finish as `interview` says. The Next line, for the first feature in build order that is not `existing` and has no tickets:

- `Screens: yes`, no `design.md`, and `architecture.md` `## Design` does not say `Tool: none` → `Next: /design <slug>`, or `Next: /design` when there is no `DESIGN.md` yet. Add "or /tickets <slug> to build without a design".
- Otherwise → `Next: /tickets <slug>`. Add "or /build <slug> to build it as one ticket".
- A revised feature that already has tickets → `Next: /tickets <slug>`, to bring them in line.
- Enrolling only, nothing new planned: no `architecture.md` → `Next: /architect`, to describe the code's patterns before new work; otherwise `Next: /features <what it does>` when there is new work.
