---
name: check
description: Review a built ticket with /check <id> in a fresh pass - its Changes against AGENTS.md conventions, architecture.md and the design, and every ticked Agent item against the test that proves it - then save the findings in the ticket and, on the developer's yes, reopen it. Use after /build moves a ticket to ready-for-human, before signing it off with /next done, or to review a ticket again after a rebuild.
---

Load `workflow-files` (paths, ticket format, statuses, Next line) first if it is not loaded. Skills in this set sit side by side: where one cannot be loaded by name, read `../<name>/SKILL.md`.

This step is a second pair of eyes between the build and the developer's sign-off. It never edits code, tests, checklists or docs, never ticks an item and never marks a ticket `done`. It writes only `Check:` lines in the ticket's Notes and, on the developer's yes, reopens it.

Judge from the files and the commands you run, never from what a conversation says the build did. If this session built the ticket, say so in the report: a new session reviews better.

## 1. Pick the ticket

- `/check <id>`, or with no id the `ready-for-human` ticket `/next` would name first; others waiting are named in the report.
- Not `ready-for-human` → say its status and ask whether to check anyway. `in-progress` checks only what is ticked.

## 2. Read

- The ticket in full, and every file in Changes in full.
- What the build was held to: `feature.md`, the `design:` screens in `design.md` and their files in `<home>/design/`, `DESIGN.md`, `architecture.md`, `AGENTS.md`, `CONTEXT.md` and the ADRs they link, as Reading and running in `workflow-files` says.

## 3. Run

The full test suite, typecheck and lint, with the commands from `AGENTS.md`, else `architecture.md`. A failure is must fix unless the ticket's Notes say it was failing before.

## 4. Review

**The proof.** For each ticked Agent item:
- The test named after it exists, passes, and asserts that item's behaviour with the values the docs give. A test that would still pass with the behaviour removed proves nothing.
- It goes through the public interface and fakes only the edges, as `test-first` says.
- An item proven by a test but naming none, or a `tdd: yes` item with no test and no reason, is a finding.

Unticked items and `Stuck:` notes are listed, not judged.

**The scope.** The code does what What to build says, every Flow step and Rule the ticket covers in `feature.md`'s words, and nothing under Not doing or outside the ticket.

**The conventions.** `AGENTS.md` rules, `architecture.md` Structure and Patterns (the new way where it says `Moving from`), names in `CONTEXT.md` terms, no package `architecture.md` or the ticket does not name, screens matching each Must match line and using `DESIGN.md` tokens instead of raw values.

**The gate.** A value or choice in the code with no source in the docs and no `Assumed:` note was decided silently: a finding.

**Bugs.** Real defects in the changed code: wrong logic, unhandled failure the Patterns cover, secrets in code, input trusted that should not be. Not taste.

## 5. Findings

Each finding: `file:line`, what is wrong, and the line it breaks (the item, the Rule, the convention). Two kinds:

- **must fix**: an item not really proven, a failing command, scope missed or exceeded, a broken convention or Must match line, a silent decision, a bug.
- **consider**: worth a look, not blocking. A few at most; leave out style the conventions do not state.

Write them under the ticket's Notes as `Check: must fix: <finding>` or `Check: consider: <finding>`, replacing the `Check:` lines of an earlier pass. No findings → one line, `Check: clean`.

Any must fix → ask one question: `Reopen <id> with these <N> must fix findings? ⭐ yes`. Yes → add `Reopened: <finding>` under Notes for each, set `status: ready-for-agent`. No → leave it `ready-for-human`; signing off is the developer's call.

## 6. Report

The commands run and their result, then the findings, must fix first, then the Human checklist the developer still runs. The Next line:

- Reopened → `Next: /build <id>`, which fixes the reopen reasons first.
- Otherwise the developer's turn: run the Human checklist, then `Next: /next done <id>`.
