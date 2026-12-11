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

## 9. Drafted `/idea`

Skills are drafted in the order of the new app lane, starting with `/idea`, instead of starting with `/setup-agent`.

**Decided:**
- `/idea` covers problem, users, core flows, scope (v1, later, not doing), constraints and done when. It never picks a stack or designs screens.
- Stack or screen details the developer raises are recorded under `## Parked` in `idea.md`, so nothing said in the interview is lost to chat.
- The developer's opening pitch is the one question with no recommended answer.
- In a repo with code, `idea.md` is optional and is described from the code and docs first.

## 10. Drafted `interview` and `glossary`

**Decided:**
- Interview rounds hold at most four questions, the limit of Claude Code's picker. Without a picker, a chat list where `ok` accepts every recommendation.
- Questions with a conventional answer are not asked; the agent decides them and lists them in a single playback before anything is written. The playback guards against misalignment without adding a round per topic.
- Glossary entries: bold term, one or two sentence meaning from the user's side, synonyms to avoid. Renaming a term in existing code is a ticket, never a side effect.
- A feature glossary sits in its home and is linked from the root `CONTEXT.md`. A pre-existing glossary is linked, not merged.
- ADRs are `NNNN-<slug>.md` per folder with Context, Decision and Rejected. Accepted ADRs are superseded, never edited. A pre-existing ADR folder keeps its format.

## 11. Interview handoff, rounds and routing

Walking through `/idea` with a real pitch (a gasoline station inventory app) showed three gaps: nothing was saved until the interview ended, so a long conversation could not be handed off; there was no sign of whether more questions were coming; and four questions per round made six topics too many rounds.

**Decided:**
- Interviews save to their file after every round. Questions about to be shown are written under `## Still to ask` first, so a new session re-shows the same questions instead of new ones. `/next` treats that section as an unfinished interview.
- Draft every answer first and ask only where a wrong guess changes what gets built. Two rounds, three at most, up to eight questions each; leftovers go to Open with a recommendation.
- Questions are numbered Q1… across rounds and sessions, marked ❓, with the recommended answer marked ⭐. `ok` accepts every ⭐. The picker is used only for rounds of four or fewer, its limit.
- The separate playback round is dropped: the final report lists the decisions made without asking, and corrections are edited in place. A message with ❓ needs answers; a message ending in `Next:` means done.
- `/idea` accepts a fill-in outline of its six topics; filled topics are not asked.
- `/idea` is for the whole app. A single new capability for an existing app goes to `/features`, a small change to `/tickets tweak`.

## 12. Open questions and single features

Questions left open after round 3 could be missed: the report suggested `/architect` and the developer might move on without seeing them.

**Decided:**
- Each Open item keeps its Q number and recommendation and names the first step that needs it. That step asks it in round 1, writes the answer back to the original file, and the `Next:` line names it (`Next: /architect (asks Q14 first)`). Nothing blocks moving on, and nothing is silently skipped.
- `/next` reads only the Open sections of the files the recommended step builds on, to stay cheap.
- `/features <what it does>` adds one feature. In an existing app it works before full adoption, creating `index.md` with just that row.

## 13. Drafted `/architect`

**Decided:**
- `/architect` decides how the app is built and nothing else: it never creates the project, installs packages, writes app code or `AGENTS.md`. A new app's create-project commands are recorded under `## Setup` in `architecture.md` for a later step to run.
- Topics: shape, stack, data, services, structure, patterns, testing, deploy. Recommendations favour what the developer already builds with, then mainstream well documented tools, with the fewest moving parts v1 needs. Versions are checked with a docs or search tool, not from memory.
- Every `idea.md` constraint must be met by a recorded choice or go to Open. A Later item that is costly to add without an early choice (offline, several organisations, several languages) is decided now.
- Parked items for /architect in `idea.md` count as the developer's preference, and are deleted from `idea.md` once recorded.
- Patterns record one way per concern, only where two agents would otherwise differ.
- In an existing app it describes what the code does, links an existing architecture doc instead of rewriting it, and asks which pattern new code follows where the code has two. No ADRs for decisions only read from the code, since their trade-off is unknown.
- `architecture.md` holds what a builder needs, with a few words of reason per choice; the longer why lives in cross-cutting ADRs.
- Still open: who runs the Setup commands (`/setup-agent` recommended, or the first ticket).

## 14. Unneeded topics and changing the architecture

Reviewing the `/architect` draft raised two gaps: nothing stopped the agent asking about, or inventing, a service or deploy setup v1 does not need; and when the architecture changes, `architecture.md` could describe only the old way or the new one, never the move between them.

**Decided:**
- A topic v1 does not need is skipped: not asked, not filled with an invented choice.
- Changing the architecture is part of `/architect`. It interviews the target and the move (recommended: new code switches now, old code moves feature by feature) and what must keep working meanwhile, and writes an ADR with the current way as Context, superseding any ADR that covered it.
- During the move, `architecture.md` records the target as the rule plus a `Moving from` note saying where the old way still lives, so old code is never copied as the pattern. A later revision deletes the note once the migration feature is done.
- The move itself is a feature, `migrate-<slug>`, ticketed like any other. `/architect` writes none of the code.
- In an existing app with no `architecture.md`, a change describes only what it touches.

## 15. Architecture styles and diagrams

**Decided:**
- The default is code organised by feature with a thin data layer. `/architect` recommends a named style (CQRS, Clean, hexagonal, event-driven) only for a need the app states, because each adds layers agents must place code in. Choosing one is an ADR. In an existing app, the style the code follows is described with the rest.
- No system diagram in `architecture.md` for now. It would mostly help the developer review, while agents read the text sections just as well, and a diagram goes stale whenever a part is added or removed. A one-diagram rule (only for three or more parts) was considered and set aside.

## 16. Drafted `/setup-agent`, made optional

The developer wanted agent setup to be optional: only for when they have specific rules for the agent.

**Decided:**
- `/setup-agent` leaves the lanes and can run at any time. Without it, every skill uses the default paths in `workflow-files` and the patterns in `architecture.md`. `/architect`, `/idea` and `/next` point to `/features` instead, mentioning `/setup-agent` only as an option.
- It writes only the root `AGENTS.md`: commands found in the repo, at most a handful of must-follow rules (drafted from the code and `architecture.md`, plus the developer's own), installed skills to load before each kind of work, installed tools, links to `architecture.md` and `CONTEXT.md` instead of copies, and `## Workflow`. Every line is read in every session, so anything else is linked.
- Commands are found, not asked. Test, lint and typecheck are run once to confirm them; nothing that changes data is run. Before the project exists, commands come from `architecture.md` and are marked unverified.
- An existing `AGENTS.md` is added to, never reworded. In Claude Code, `CLAUDE.md` imports it with `@AGENTS.md`.
- It never installs skills or tools. One the developer names that is not installed is recorded with a note to install it first.
- Changing a `## Workflow` path moves nothing; existing homes stay where `index.md` says.
- Because it is optional, it no longer creates the project. The first ticket is now the recommended owner of the Setup commands (open question 6).

## 17. Drafted `/features`

**Decided:**
- `/features` decides what gets built, in what order, and what done means per feature. It never designs screens, writes tickets or writes code.
- A feature is a capability a user sees working end to end, about three to five tickets. Shared groundwork (sign-in, the data layer) is its own feature only when others depend on it. Only v1 enters the index; Later stays in `idea.md`.
- Planning the whole list opens round 1 with the drafted list in build order, and Q1 confirms it (split, merge, rename, reorder), because the list itself is the biggest decision.
- Each `feature.md` holds flows, rules (behaviour two builders would get differently), done when, not doing, existing code it builds on, and linked docs. Rules and Not doing were added to the agreed topics so `/tickets` and the `/build` gate have something to check against.
- Enrolling an existing app groups features by what the user can do, even in code organised by layer. An existing feature gets an index row only, plus a `feature.md` just when docs live elsewhere or its code spans layers. No flows or done when are written for it.
- A small change to one feature is sent to `/tickets tweak`; `migrate-<slug>` takes its scope from the `Moving from` note in `architecture.md` and goes before the features whose code it moves.
- An unfinished features interview saves its questions under `## Still to ask` in `index.md`, with a `Resume with:` line, for both forms. `/next` already reads the index, so it finds the interview without opening every `feature.md`.
- Parked items for /design move from `idea.md` and `architecture.md` into the matching `feature.md`, so `/design` reads only its feature.
- A slug is never renamed, and a row never deleted, once its feature has tickets.

## 18. Drafted `/design`

The developer designs in Stitch through its MCP server, but other developers use other tools, and asked four things: how to name the tool, whether making the design is separate from building it, how to check a generated design is what was expected, and where branding and theme go.

**Decided:**
- No tool is built in. `/design` records the tool once in `design-system.md`: ⭐ one the agent can reach (Stitch, Figma or similar through an MCP server), else the developer's own tool with links and exported images, else text-only screen specs. The skill names Stitch only as an example.
- Making the design is separate from building it. `/design` makes or reads screens and records them; it never writes app code or tickets. `/tickets` turns each screen's Must match lines into checklist items and `/build` implements them. Screens the developer made in their tool are read, never edited; a change is a new copy beside them.
- Brand, theme, components and accessibility are app-wide, so they are decided once with `/design` (no argument) in `.workflow/design-system.md`, before any feature's screens. In an existing app they are described from the theme in code and existing brand docs. Once the code has a theme file, the file links it instead of repeating values. When the tool keeps its own design system, it is created from the file, which stays the source of truth.
- Design tools add things nobody asked for, so every screen is checked before approval: every flow step reached, every state shown, nothing that `feature.md` does not cover (each extra is a question, ⭐ drop it), design system and accessibility followed, glossary terms on screen, placeholders marked. Then the developer approves in round 2.
- `design.md` records per screen the flow step, states, image, tool link, Must match and Free to differ. It no longer lists which tickets use each screen; tickets name their screens in `design:` and the reverse is derived.
- Screen images are saved to `<home>/design/<screen>.png` when the tool can export them, so `/build` and `/check` work without the tool.
- A revision compares the tool's current screens with `design.md`, reports every difference, and names the tickets that use a changed screen; one already started or done is a question (⭐ a tweak ticket).
- Open question 4 (how `/design` connects to Stitch) is closed by the above.

## 19. DESIGN.md, exports, generation and tool setup

Reviewing the `/design` draft raised four questions: how `design-system.md` differs from the common `DESIGN.md`, why screen exports were fixed to `.png`, whether approval is what makes screens in Stitch, and whether `/design` should ask for the tool, set up its MCP server, add the project and write the prompts.

**Decided:**
- `design-system.md` is replaced by a root `DESIGN.md` in the open DESIGN.md format (Google Labs, Apache-2.0): tokens in YAML front matter, then fixed sections from Overview to Do's and Don'ts. Stitch imports and exports it and coding agents read it, so one file serves the tool and the build. Brand and logo go in Overview, voice in Voice & Content Strategy, accessibility rules in Do's and Don'ts. An existing `DESIGN.md` is used where it is and never reworded. The format's linter is run when installed, never installed.
- Workflow facts that are not part of that format (the tool, project, exports, which side owns the tokens) go in a new `## Design` section of `architecture.md`. Open items left by the design system interview go to `architecture.md` `## Open`, so `DESIGN.md` holds only the format's sections.
- Tokens have one source: `DESIGN.md` in a new app, the code theme in an existing one. A revision brings the other in line.
- Exports are whatever the tool gives per screen (an image, code such as Stitch's HTML, or only a link), saved in `<home>/design/` and listed per screen in `design.md`. No file type is fixed.
- Approval does not start generation. Confirming the screen list in round 1 does: the agent writes one prompt per screen (purpose, platform, regions, elements with real copy, state, ending "only these elements"), saves it in `design.md`, and generates in the tool. Round 2 approves what was generated; approval then exports the files. For the design system, approval creates the project and loads `DESIGN.md` into the tool.
- `/design` asks for the tool and the project (an existing one, or ⭐ a new one named after the app). It never installs or configures an MCP server, since that needs the developer's sign-in or key: a tool not connected is the developer's to connect, and loading and generating wait for the next `/design`. In the developer's-own-tool mode the saved prompts are what the developer pastes in.

## 20. Tool first, an explicit trigger, and `/design all`

Three more questions on `/design`: whether the tool must be gathered and connected before anything else runs, what makes the agent send prompts to Stitch or Figma, and whether every feature can be designed in one go.

**Decided:**
- The tool is settled first, in a round of its own, because the theme variants, the project and every screen depend on it. A tool already named in `AGENTS.md` Tools or a Parked item is not asked. A chosen tool with no MCP server in this session stops `/design` before any other question, with `Next: /design (after you connect <tool>)`. The agent still never installs or configures it, since that needs the developer's sign-in or key; a developer who would rather not connect it picks the own-tool or text-only way. A screens run whose recorded tool is unreachable stops the same way.
- Generation needs an explicit yes. Prompts are saved to `design.md` before round 1, so the developer can read or edit them, and round 1 ends with `Generate these <N> screens in <tool>, project <name>? ⭐ yes`. A no keeps the prompts and the next run asks again. Generated screens record their tool id and are never sent twice; a timed-out generation is looked for in the project before resending. This replaces "confirming the list starts the work" from entry 19, which sent work to an external tool without a clear yes.
- `/design all` (or any text asking for every feature) designs every feature with screens and no `design.md`, in build order, as one interview with one trigger. Each feature's questions are saved in its own `design.md`, so either form resumes them. `all` is therefore never a feature slug. After `/design`, the Next line is `/design all` when more than one feature needs screens.

## 21. Design is optional

The developer wanted to be able to skip design and still ticket and build features with screens.

**Decided:**
- `/design` is never required. A feature with screens can go straight to `/tickets`; its screens are built from `feature.md` flows and rules, `DESIGN.md` if there is one, else the UI library's defaults and the app's existing screens. Its developer checklist gets "<screen> looks right on the device" instead of a match against a design.
- Skipping is derived, not stored, for one feature: a feature with tickets and no `design.md` skipped design, and nothing suggests `/design` for it again. For the whole app, the tool question offers none, which records `Tool: none` in `architecture.md` `## Design`; running `/design` again replaces it.
- `/features` and `/next` still suggest `/design` for a feature with screens, no `design.md` and no tickets, but add "or /tickets <slug> to build without a design".

## 22. Drafted `/tickets`

**Decided:**
- `/tickets <feature>` splits one feature into vertical slices: each ticket leaves something working that can be seen or tested end to end, never a layer. Ticket 1 is the main flow's happy path; later tickets add the other flows, states, rules and failures. Roughly three to five; more than six asks to split the feature with `/features`. Groundwork lands in the first ticket that needs it, matching the `/features` rule.
- It stops before splitting when the feature is not in the index, is `existing`, has a `design.md` with `## Still to ask`, or depends on a feature with no tickets, because `blocked_by` must name real tickets.
- `blocked_by` holds only tickets that must be done before this one can be built or tested, not ones that merely come earlier, so more tickets are ready at once.
- `tdd` is drafted per ticket: ⭐ yes for behaviour a test can reach, no for layout, setup and config, and no everywhere when there is no test runner.
- Before asking, the draft is checked: every Flow step, Rule, Done when and Must match line lands in an Agent checklist, nothing from Not doing appears, and a value with no named source is a round 1 question rather than a guess. This moves part of the `/build` gate earlier, where it is cheaper.
- Agent checklist items are one observable behaviour each, sized to become one test for `test-first`. The Human checklist holds only what the agent cannot prove, and is never a copy of Agent items.
- Open question 5 is closed: in a new app whose project does not exist yet, the first ticket of the first feature runs the `## Setup` commands, with `Dev, test and lint commands run` on its Agent checklist.
- Ticket files are written before round 1 so the developer can read them, like design prompts. Unanswered questions go under `## Still to ask` in `index.md` with `Resume with: /tickets <feature>`, because `/next` already reads the index first and so resumes the interview before suggesting a build.
- A revision updates tickets not yet started in place. A started or done ticket that no longer matches is a question (⭐ a new tweak ticket, or reopen), and its checklists, Changes and Notes are never edited.
- `/tickets tweak` puts one `tweak` ticket in the home of the feature it touches, `existing` features included, else `misc`. Without `index.md` it creates one with just that row. Work bigger than one ticket goes to `/features`. A tweak that contradicts a Rule or a Must match line updates that line in the same step, so `/check` compares the build with current docs.
- `/next` now lists tickets in `existing` features' homes too, since tweak and bug tickets live there.

## 23. Statuses say whose turn it is, and checklists are ticked as work lands

The developer wanted each ticket to show plainly whether it is ready for the agent, ready for the developer, or done, with the agent ticking each checklist item as it builds and a checklist for the developer to verify.

**Decided:**
- Statuses are now `ready-for-agent → in-progress → ready-for-human → done`, replacing `todo` and `needs-review`. A status names whose turn it is. A reopened ticket goes back to `ready-for-agent`, with the reason in Notes.
- `blocked` stays derived: a `ready-for-agent` ticket is blocked while any `blocked_by` ticket is not done, and the build never starts one. Storing it would go stale whenever a blocker is signed off.
- `## Your checklist` is renamed `## Human checklist`, to pair with `ready-for-human`. Only the developer ticks it, through `/next done <id>`.
- The build ticks each Agent item as soon as that item works, never all at the end, so a stopped build resumes at the first unticked item and the developer can see progress in the file.

## 24. Drafted `/build`, and building without tickets

The developer wanted to be able to skip `/tickets`: architect → features → build, idea → features → build, or idea → build.

**Decided:**
- A build always has a ticket. When none exists, `/build <feature>` or `/build <what to build>` writes one without an interview, scoped from `feature.md` and `design.md`, else `idea.md`, else the text, and adds the index row if missing. Skipping `/tickets` skips the split and its interview, not the checklists, the Changes list or the status, because those are what let `/check`, the developer's sign-off, `/next` and a resumed session work.
- That one ticket's Agent checklist alone meets the coverage rule a feature's tickets meet together. Work bigger than one build session is said in one line, with `/tickets` as the way to split, and the build carries on; ticking items as they land keeps it resumable.
- How a ticket's sections are written (What to build, both checklists, coverage, `design`, `tdd`) moved from `/tickets` into `workflow-files`, since `/tickets` and `/build` both write tickets.
- The gate lists every value and every choice two builders would make differently and needs a source for each in the docs or code. One without a source is asked in one interview round, saved under the ticket's `## Still to ask`, so `/next` suggesting `/build <id>` resumes it. Answers go into the doc that should have held them; "build anyway" records `Assumed:` in Notes. Steps that were skipped leave their decisions to this gate: idea → build with no `architecture.md` and no code asks the stack, structure and test runner and writes them to `architecture.md`.
- `/build` stops on a ticket that is done, `ready-for-human` or blocked, and when the feature's tickets or design interview is unfinished, unless the developer says to build anyway.
- A reopened ticket gets a `Fixed: <reason>` Agent item per reopen reason, built first, so the fix is ticked like any other item.
- An item is ticked when proven, not when written. Problems outside the ticket become `Found:` notes, items that cannot work here `Stuck:` notes; neither is fixed or forced. A package not named in `architecture.md` or the ticket is a gate question.
- `/build` ends with `Next: /check <id>` instead of running `/check` itself, so the review is a fresh pass, possibly on another model.
- `/features`, `/next` and `/idea` now mention building without tickets on their Next lines.
- `/build` uses the approved design files in `<home>/design/`, never the tool's current screen, since a screen edited after approval is `/design`'s to review. A screen with no file (the tool gave only a link, or the export is missing) is fetched read only from the tool when it is reachable and saved there; otherwise the gate asks: ⭐ connect the tool and build again, drop the file in, or build from Must match alone with `Assumed:` in Notes. A feature with no `design.md` is still built without asking, since design is optional.

## 25. Drafted `test-first`, and when it runs

The developer asked whether test first should be its own step before the build, triggered by hand, or run automatically.

**Decided:**
- It runs automatically, inside `/build`, never as a command or a step before it. `/build` loads it for a ticket with `tdd: yes`; `/tickets` drafts that field (⭐ yes for behaviour a test reaches) and the developer can change it there, so the decision is made once, per ticket, where it can be read. A separate "write the tests" step was rejected: it would write every test before any code, which the design already ruled out ("Writing all tests first" in `rationale.md`), because tests written up front check imagined behaviour.
- "Test first" means per Agent item: one failing test, then the code, then the next item. `/build` stays in charge of picking, ticking and Changes; `test-first` only says how one item is proven, so the two never disagree about state.
- A test must fail on the missing behaviour, not on setup. One that passes before any code either found existing behaviour or checks nothing.
- Tests go through public interfaces and fake only the edges (network, third parties, clock, randomness), so refactors keep them green.
- Items a test cannot reach (tests pass, lint, a visual Must match line, a real device) are proven the `tdd: no` way, so a `tdd: yes` ticket with a screen still works.
- A reopen's `Fixed:` reason and a bug's repro are each the first failing test, so `/debug` loads `test-first` for its regression test whatever the ticket's `tdd` says.
- No working test command stops test-first with one question: ⭐ set the runner up in this ticket, or `tdd: no`.
- Its description names `/build` and `/debug` as the callers, so it does not compete with general TDD skills for a developer's "do TDD" request.

## 26. Each ticked item names its test

The developer asked when they can check the tests, and whether Vitest has to be set up somewhere. The runner is already settled by `/architect` (Testing), or the `/build` gate when architect was skipped, and confirmed by the first ticket's Setup and by `/setup-agent`. The checkpoint before code is the Agent checklist, since each item becomes one test. What was missing was a way to see which test proves which item.

**Decided:**
- An Agent item proven by a test gets that test after the tick, file and test name: `- [x] <item> · otp.test.ts › keeps input on wrong code`. The rule lives in `workflow-files`, so it holds for `tdd: no` items proven by a test too.
- `/check` will confirm each named test exists, proves its item and goes through a public interface.
- Rejected: pausing for the developer's yes before each test is written. It would stall every build on dozens of small approvals, and the checklist already shows what will be tested.

## 27. Drafted `/check`

**Decided:**
- `/check` judges from the files and the commands it runs, never from what a conversation says the build did, and says so when the same session built the ticket, since a fresh session reviews better. With no id it takes the `ready-for-human` ticket `/next` would name first.
- It reads the ticket, every file in Changes and the docs the build was held to, never a git diff, as the design already rules out git as an input.
- It runs the suite, typecheck and lint itself rather than trusting the build's report. To tell the ticket's failures from older ones, `/build` now records a test failing before the ticket as a `Found:` note, instead of only mentioning it in the report.
- Five things are reviewed: the proof (each ticked item's named test exists, passes, would fail without the behaviour, uses the docs' values, goes through a public interface), the scope, the conventions, silent decisions (a value with no source and no `Assumed:` note) and real bugs. Style the conventions do not state is left out.
- Findings are `must fix` or `consider`. This changes "reports only; never edits": a review left in chat would be lost with the session, breaking the rule that state lives in files. So findings are written under the ticket's Notes as `Check:` lines, a re-run replacing the earlier pass's, and `Check: clean` when there are none. Code, tests, checklists and docs are still never edited.
- Any must fix ends with one question, ⭐ reopen. A yes writes a `Reopened:` line per finding and sets `ready-for-agent`, so `/build` turns them into `Fixed:` items with no change to `/build`. A no leaves the ticket `ready-for-human`: signing off stays the developer's call. Reopening was the developer's only through `/next`; `/check` now does it too, but only on the developer's yes.
- Whether `/check` runs on a different model by default stays open.

## 28. Drafted the bug skill as `/fix`

**Decided:**
- Named `/fix`, not `/debug`, because Claude Code now ships a built-in `/debug` for troubleshooting the session. The developer picked `/fix` over `/bugfix` and `/diagnose` (which overlaps another skill set's trigger word). Entries 5 and 25 say `/debug`; they mean this skill.
- It sorts the request before working: broken in a ticket not yet done is that ticket's reopen, behaviour that matches `feature.md` is a tweak, a typo needs no workflow. Only a bug in done or existing code is `/fix`'s.
- Nothing is fixed before it is seen failing: the repro becomes a failing test through `test-first`, and it stays as the regression test. The developer is asked only for facts they alone have. A bug that cannot be reproduced gets a ticket with `Stuck: not reproduced`, never a guessed fix.
- The bug ticket is written as soon as the bug is reproduced, `in-progress`, instead of after the fix as first planned, so a stopped session resumes from the file. Each guess is recorded as `Tried: <guess> → <result>` for the same reason.
- The fix goes at the root cause, never over the symptom. Expected behaviour the docs do not state is a decision, written to `feature.md` Rules. A fix that needs a new flow goes to `/features` or `/tickets tweak`; the same cause elsewhere is a `Found:` note.
- "Asks before anything git-like" is replaced by the hard rule: read-only history (`log`, `blame`, old versions) is used, and when `bisect` would help the developer is given the command, since it changes the working tree.
- Bug tickets are always `/fix`'s, reopened ones included: `/build` sends them there and `/next` suggests `/fix <id>` for them.

## 29. Plugin name: `edatolayta-skills`

The developer weighed a product name (`docket`) against their account name. `workflow` was ruled out as already taken by another plugin and confusable with the `.workflow/` folder; `baton`, `trails`, `cairn` and `tack` were also taken.

**Decided:**
- The plugin is `edatolayta-skills`, the developer's account plus `-skills`, the same pattern other personal skill sets use. It cannot clash with another plugin, and the prefix only shows on a plugin install: `npx skills add` installs the skills with no prefix.
- The marketplace is `edatolayta`, so the install is `/plugin install edatolayta-skills@edatolayta`. Both manifests live in `.claude-plugin/`; the marketplace's one entry has `source: "./"` and the same name as `plugin.json`.
- No `version` in `plugin.json` while the set is a work in progress.
- The repo stays `skills`.
- Open question 1 is closed.

## 30. Review for other agents, token cost and coverage

A review asked three things: does the set work in Codex, Copilot and other agents; where does token use grow; what is missing.

**Decided:**
- Any agent that reads `SKILL.md` is a target, not only Claude Code. A skill loads another by name and gives its file, `../<name>/SKILL.md`, because Codex and Copilot load skills by description and have no tool to load one by name. `Next:` lines use the agent's own way of invoking a skill (`$build` in Codex). `/setup-agent` imports `AGENTS.md` into whatever file the agent reads instead (`CLAUDE.md`, `GEMINI.md`). The shared skills are `user-invocable: false`.
- The bug skill is renamed `/bugfix`, reversing entry 28: VS Code Copilot Chat ships a built-in `/fix`. `/bug` was ruled out as a Claude Code built-in, `/debug` as before.
- The skill text is cheap (3 to 7k tokens per command). What grows is what builds and reviews read, twice per ticket. `workflow-files` gains Reading and running: only the ticket's screen sections, the design image before exported code, only the `architecture.md` sections the work touches, quiet test output, and a new session per ticket.
- `/next` searches ticket files instead of opening them, lists open `Found:` notes (a ticket that takes one on appends ` → <id>`) and `Stuck:` reasons, finds unfinished interviews in every workflow file, and asks the developer to confirm `idea.md` Done when once everything is done.
- A refactor or dependency upgrade that keeps behaviour is a tweak whose existing tests must pass unchanged.
- Left open in `design.md`: a spike lane, removing a built feature, monorepos, release and deploy, test fixtures for the skills, a format version.

## 31. Test first off by default, `/test`, and pulling an existing design

The developer wanted test first off unless asked, with a command that writes tests either before the build (TDD by hand) or after it, and asked whether `/design` can redesign and pull a design already finished in Figma or Stitch.

**Decided:**
- `tdd` defaults to `no`. The build still proves each item, with a test where one is cheap.
- New command `/test <id>`, writing tests only, never app code. Unticked items get tests before their code: every one written first and seen failing, named on the item, `tdd: yes` set, then `/build` makes them pass without rewriting them. This reverses entry 25's "never all tests up front", on the developer's request only; a test written first must call an interface the docs or code name, else that is asked, which limits how much it can imagine. Ticked items get tests after their code: a failing one asks ⭐ reopen, or on a `done` ticket becomes a `Found:` note for `/bugfix`.
- `/test` sets up the runner `architecture.md` `## Testing` names (for example Vitest, Playwright) and asks when none is named. It shares `test-first`'s rules for a good test.
- Named `/test`: no built-in in Claude Code, Codex or Gemini CLI. VS Code Copilot Chat's `/tests` and `/setupTests` are close but distinct.
- `/build` ends with `Next: /test <id>` instead of `/check` when `tdd: no` left a testable item without a test; `/tickets` offers `/test <id>` beside `/build <id>`.
- `/design` pulls what an existing project in the tool already holds: `DESIGN.md` from its design system, and each screen matched to a flow step and recorded with `Prompt: none, made in the tool`. Prompts and the trigger cover only missing screens. A screen fitting no feature is a question.
- Redesign is explicit: `/design` on a finished `DESIGN.md` changes the look and applies it to existing screens where the tool can; a change named with `/design <feature>` edits the screens behind the usual trigger, check and approval. "Never sent again" now means on a resume only.

## 32. `/build` writes no tests

The developer wanted `/build` to only implement: never create, write or change a test to get green, and leave every test to `/test`.

**Decided:**
- `/build` never writes, edits, skips or deletes a test. An item naming a test is built until it passes; an item with none is proven by running it and typecheck, with no test added. This replaces entry 31's "a test where one is cheap" and entry 25's test-first inside `/build`.
- A named test that contradicts the docs, or an existing test the ticket's change left checking old behaviour, becomes a `Stuck:` note with `Next: /test <id>`. `/test` takes that in-progress ticket: it fixes the test to the docs, or keeps it and writes `Reopened:` when the code is wrong.
- `tdd: yes` with an unticked testable item naming no test sends the build to `/test <id>` first.
- `test-first` is loaded only by `/bugfix` and `/test`. The idea → build gate no longer asks for a test runner; `/test` asks when it needs one.

## 33. Versioned releases

The developer wanted to lock in a set of changes as a release instead of every push reaching users.

**Decided:**
- `plugin.json` gets `"version": "0.1.0"`, replacing "no version while a work in progress". Claude Code offers an update only when the version changes.
- `main` holds only released work; changes go through short-lived branches and pull requests. No `develop` branch: one more branch to sync, nothing gained for a solo repo.
- Semantic versioning, read for skills: a renamed skill or changed `.workflow/` format is breaking (minor bump on `0.x`), anything else a patch.
- Release notes come from GitHub's generated notes, which list merged pull requests, plus a hand-written line per breaking change. Conventional Commits and release tooling were rejected as overkill for one developer.

## 34. `/promo`, a utility outside the workflow

The developer wanted a `/promo` command that makes promo videos for his products in the pattern he settled on (hook first, branded intro and outro), kept generic so anyone installing the set can use it with their own brand, and kept out of the core workflow.

**Decided:**
- A new group, utilities: typed by hand, outside the lanes, with no ticket, no status and no `Next:` line, and not listed by `/next`. They may read workflow files but never write to them. `disable-model-invocation: true`, so they cost no context until typed.
- The skill holds only the method (structure, scene types, render and checks). Brand lives in a brand profile it reads: `.promo/brand.md` for a product with its own branding, else `~/.promo/brand.md` for the creator's personal brand. Keeping the brand out of the skill is what keeps it publishable.
- The brand profile is separate from `DESIGN.md`: one styles the app's screens, the other videos about it (clips, sound, captions, call to action). Setup drafts its answers from `DESIGN.md`.
- Hook first in every format: the branded intro sits after the hook in long-form and is left out of Reels, where the outro carries the brand.
- The story comes from the workflow's own files where they exist (`idea.md`, features, `CONTEXT.md`), so a product built with the workflow needs almost no interview.
- Output goes to `.promo/<slug>/`, never `.workflow/`; the developer reviews and commits the brief and beat sheet, and the video folders are gitignored.
- Review before release: anything that was the developer's own taste (a 3.5 s intro, a terminal-style scene preference) moved out of the skill into the brand profile, which gained an optional preferred-scenes field. Codex does not honour `disable-model-invocation`, so the skill carries `agents/openai.yaml` too. Rendering checks its tools first, since not every agent has a shell or `ffmpeg`; ChatGPT chat can at most plan (brief and beats).
