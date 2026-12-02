---
name: design
description: Set the app's look once with /design (design tool, project, and brand and theme in a root DESIGN.md), or design screens with /design <feature> or /design all into each feature's design.md, generated in a tool such as Stitch or Figma, pulled from screens already designed there, read from the developer's own screens, or written as text, and checked against the feature before approval. Use after /features for features with screens, to choose or connect a design tool, to set brand and theme, to generate or review screens, to pull an existing Figma or Stitch design into the workflow, to redesign screens or the whole look, to bring design.md in line after screens changed, or to resume an unfinished design interview.
---

Load `workflow-files` (paths, Next line), `interview` (how to ask and save) and `glossary` (CONTEXT.md) first if they are not loaded. Skills in this set sit side by side: where one cannot be loaded by name, read `../<name>/SKILL.md`.

This step decides what the user sees: the app's look once, then each feature's screens. It makes screens in the design tool, but never writes app code, tickets or checklists. `/tickets` turns screens into checklist items and `/build` implements them.

The whole step is optional. A feature with screens can go straight to `/tickets`; its screens are then built from `feature.md`, and from `DESIGN.md` when there is one. Nothing later requires a design.

Forms:
- `/design`: the tool, then the design system, once per app.
- `/design <feature>`: the screens of one feature.
- `/design all`: the screens of every feature that needs them. Text after `/design` that asks for every feature ("generate design for all features") means this form.
- A change named after the form (`/design make it darker`, `/design habits list as a grid`) on a finished `DESIGN.md` or `design.md` is a redesign: section 3 for the look, section 6 for screens.

## 1. Gather before asking

- Find the control folder from the root `AGENTS.md` `## Workflow` section (default `.workflow`), and each feature's home from `index.md`.
- `DESIGN.md` or a feature's `design.md` has `## Still to ask` → resume the interview from it, following `interview`.
- Screens asked for and no `DESIGN.md`, or no `## Design` in `architecture.md`, or `Tool: none` there → stop with `Next: /design`. Every feature's screens share one look and one tool.
- Screens asked for and `## Design` names a tool the agent drives that this session cannot reach → stop, as section 2 says for a tool not connected.
- `/design <feature>`: not in `index.md` → stop with `Next: /features <what it does>`. Its `Screens` is not `yes` → ask whether it adds or changes a screen; yes → set it.
- Read `feature.md` (flows, rules, not doing, Parked for /design, Open needed by /design), `DESIGN.md`, `architecture.md` (platforms, UI library, `## Design`) and `CONTEXT.md` (the words on screen).
- For `/design`, also read Parked for /design in `idea.md` and `architecture.md`, and `## Tools` in `AGENTS.md`. A design tool named there, or any Parked item, is the developer's stated preference: settled.
- List the design tools this session can reach (MCP servers for Stitch, Figma or similar). Look for design links and an existing `DESIGN.md` anywhere in the repo.

## 2. The tool first: `/design`

Everything after depends on the tool, so settle it before any other question, in a round of its own (the picker fits). Write `## Design` in `architecture.md` as soon as it is settled.

1. **Tool**: where screens are made. ⭐ A tool the agent can reach, so it generates and reads screens itself. Otherwise the developer designs in their own tool and pastes in the prompts the agent writes. Otherwise text-only screen specs. Or none: skip design for the whole app, record `Tool: none`, and stop with `Next: /tickets <slug>` for the first feature with no tickets. Running `/design` again later replaces `none`.
2. **Not connected**: the chosen tool has no MCP server in this session → stop before anything else. Tell the developer to connect it following the tool's own docs (it needs their sign-in or key) and end with `Next: /design (after you connect <tool>)`. Never install or configure it yourself. A developer who would rather not connect it picks the own-tool way, text only, or none.
3. **Project**: list the projects already in the tool and ask which one, or ⭐ a new one named after the app. A project that already holds screens or a design system is ⭐ instead: what it holds is pulled, never made again (sections 3 and 4). A new project is created only after the design system is approved.

## 3. The design system: `/design`

Existing app, or a project that already has a design system → describe first: the theme in code (tokens, theme provider, style config), the tool's design system (Stitch design system, Figma variables and styles), the component library, and existing brand guidelines or design files, linked, not copied. Interview only what they leave open. Code and tool disagree → ask which wins, ⭐ the code in an existing app, else the tool.

Draft every topic, then ask following `interview`:

1. **Brand**: personality in three words, the audience, voice for on-screen copy, logo (a path, or a placeholder until there is one).
2. **Theme**: colours by role, type, spacing, shapes, elevation, motion, light and dark. Recommend from the personality and the platform's conventions. When the tool can generate, show the recommendation and two variants on the app's main screen and ask which one, instead of describing colours in words.
3. **Components**: the UI library from `architecture.md`, the navigation pattern, and how buttons, forms, lists, empty and error states look.
4. **Rules**: decided without asking unless a constraint says otherwise: WCAG AA contrast, touch targets at the platform minimum, text that scales with the system setting, motion that respects reduced-motion settings.

After approval, create the project when it is new, and load `DESIGN.md` into the tool when it accepts one (Stitch does) or into its own design system, so every generated screen follows it. A change made later in the tool is brought back into `DESIGN.md` on the next `/design`.

Tokens live in one place. New app: `DESIGN.md` is the source and the code theme follows it. Existing app: the code theme is the source and `DESIGN.md` is written from it. A `/design` revision brings the other one in line.

**Redesign.** `/design` on a `DESIGN.md` with no `## Still to ask` changes the look: interview only what changes (variants on the main screen when the tool can generate), update `DESIGN.md` and the tool's design system, and apply it to existing screens where the tool can (Stitch can). Changed screens go through section 6. Code that already has a theme file follows in a ticket: `Next: /tickets tweak <the theme change>`.

## 4. Screens: `/design <feature>` and `/design all`

**Screens already in the tool.** List the project's screens first and match each to a flow step of the feature, by its name, content and the flow it shows. A matched screen is pulled, not generated: record its id under In the tool, write `Prompt: none, made in the tool`, and draft its states and Must match from what it shows. A screen that fits no feature is a question: ⭐ leave it out, or `/features` for what it shows. Prompts and the trigger below cover only the screens the flows need and the tool lacks; none missing → no trigger.

Draft the screen list: one screen per distinct view the flows visit, each with a slug (`otp-screen`), the flow step it serves, and its states (empty, loading, error, and every rule the user can see, such as a limit or a locked action). Write one prompt per screen:

- What the screen is for, the platform and size from `architecture.md`, regions from top to bottom, every element with real copy in `CONTEXT.md` terms, and the state shown.
- "Only these elements" at the end, since design tools add their own.
- Design tokens only when the tool does not hold `DESIGN.md`.

Save the list and the prompts to `design.md` before showing round 1, so the developer can read or edit them there. Round 1 shows the screen list; Q1 asks whether to split, merge or rename, ⭐ as listed. Ask more only where a wrong guess changes the layout: one step or a wizard, list or grid, where an action lives.

**The trigger.** Nothing is sent to the tool without a yes. Round 1 ends with: `Generate these <N> screens in <tool>, project <name>? ⭐ yes` (`ok` accepts it). A yes sends the prompts as they stand after the round's answers. A no leaves them in `design.md`, and the next run asks again.

Then by tool:

- **Agent-driven**: generate each screen in the project from its prompt, using the project's design system, and record its id under In the tool. A screen that already has an id is never sent again on a resume, so a resumed run sends only the rest. A generation that times out may still finish: look in the project before sending it again. Generate a state as its own screen only when it changes the layout, and another size only where the layout changes, not where it just stretches.
- **The developer's own tool**: the trigger question becomes "Paste these prompts into <tool> and tell me when the screens are ready", then read them. Never edit or delete a screen the developer made; make a changed copy beside it.
- **Text only**: no trigger. The prompt is the screen.

`/design all` runs this for every feature with `Screens: yes` and no `design.md`, in build order, as one interview: round 1 groups the screen lists by feature and ends with one trigger question for all of them; round 2 reviews them all. Each feature's questions and the trigger are saved in its own `design.md`, so `/design <feature>` or `/design all` can resume them.

## 5. Check before approval

Check every screen against the files, then show the findings with the screens in round 2:

- Every flow step in `feature.md` reaches a screen, and every screen serves a flow step.
- Every state from section 4 is shown or described.
- Nothing appears that the prompt or `feature.md` does not cover: extra fields, buttons, tabs, menu items, anything under Not doing. Each is a question: drop it from the screen ⭐, or keep it and add it to `feature.md`.
- Colours, type and components follow `DESIGN.md`, and its Do's and Don'ts hold.
- Words on screen use `CONTEXT.md` terms. Placeholder copy and images are marked as not final.

Round 2 ends with the approval question: ⭐ approve every screen, or name a screen and the change. A changed screen is edited in the tool, or made again, and checked again. Once approved, export what the tool gives for each screen (an image, its code, or only a link) into `<home>/design/`, so `/build` and `/check` can work without the tool. Every screen in a `design.md` with no `## Still to ask` left is approved.

## 6. Revision and redesign

`design.md` exists with no `## Still to ask` → a revision:

- **The screens changed in the tool, or `feature.md` changed.** Read the current screens, compare each with its Must match list, and report every difference. Update `design.md` and the exports once the developer confirms.
- **A redesign the developer asks for.** Update each affected screen's prompt in `design.md` (a pulled screen gets one for the change), then the same trigger, check and approval as sections 4 and 5. A screen with an id is edited in the tool (a developer-made one: a changed copy beside it); once approved, its exports replace the old ones.

Either way, name every ticket whose `design:` lists a changed screen; one already `in-progress`, `ready-for-human` or `done` is a question: a tweak ticket ⭐, or reopen it.

## 7. Write

Write after each round as `interview` says, dropping empty sections.

**`DESIGN.md`** at the repo root, in the open DESIGN.md format: design tokens in YAML front matter (`name`, `colors` with at least `primary`, `typography`, `rounded`, `spacing`, `components`), then these `##` sections in this order, any may be left out: Overview, Colors, Typography, Layout, Elevation & Depth, Shapes, Motion, Voice & Content Strategy, Components, Do's and Don'ts. Brand and the logo go in Overview; the Rules from section 3 go in Do's and Don'ts.

- An existing `DESIGN.md` stays where it is; add what is missing and never reword it unless the developer asks for a redesign.
- When the format's linter is installed, run it and fix what it reports. Never install it.
- Once the interview is done, `DESIGN.md` holds only the format's sections. An item left open goes to `architecture.md` `## Open`.

**`architecture.md` `## Design`**, so every step knows where screens live:

```markdown
## Design
- Tool: <tool | none> · reached through <MCP server name | the developer's links | text only> · project <id or link>
- Exports: <what the tool gives per screen: image, code, link only>
- Tokens: <DESIGN.md is the source | <theme file> is the source> · DESIGN.md at <path>
```

**`<home>/design.md`**:

```markdown
# <Feature name> design

## <screen-slug>
Flow: <flow name>, step <N> · In the tool: <id or link, once generated> · Files: design/<screen-slug>.<ext>, …
States: <default · empty · loading · error · …>
Prompt:
> <the prompt from section 4, or `none, made in the tool`>
Must match:
- <element, order, state or final copy that the build must reproduce>
Free to differ:
- <what the build may adapt: exact spacing, placeholder images>
## Open
- Q<N> <question> ⭐ <recommended answer> · needed by /<step>
```

- Must match is what `/tickets` copies into checklists, so keep each item checkable by looking at the screen.
- Never list tickets in `design.md`. A ticket names its screens in `design:`; which tickets use a screen is derived from that.
- A kept extra from section 5 goes into `feature.md` Flows or Rules, and the report says so.
- Once Parked items for /design are recorded, delete them from the file they came from.

## 8. Report

Name the files written, the project in the tool, and the screens with their files, then finish as `interview` says. The Next line:

- After `/design`: more than one feature with `Screens: yes` and no `design.md` → `Next: /design all`; one → `Next: /design <slug>`; none → the first feature with no tickets, `Next: /tickets <slug>`.
- After `/design <feature>` or `/design all` → `Next: /tickets <slug>` for the first designed feature in build order with no tickets, also after a revision that named tickets, to bring them in line.
