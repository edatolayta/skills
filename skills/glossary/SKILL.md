---
name: glossary
description: Shared rules for the app's vocabulary and decision records - keep CONTEXT.md as the one glossary and write ADRs to the right folder. Use whenever a workflow skill settles a domain term or a decision worth recording.
user-invocable: false
---

Follow `workflow-files` for where `CONTEXT.md` and the `adr/` folders live. Load it first if it is not already loaded. Skills in this set sit side by side: where one cannot be loaded by name, read `../<name>/SKILL.md`.

## CONTEXT.md

One glossary for the app, at the root. Terms and meanings only: no implementation detail, no file paths, no decisions.

```markdown
# Glossary

**Payout**: Money sent to a member's bank account once a week.
Avoid: transfer, withdrawal.

**Member**: A person with an account who can receive payouts.
```

- Add a term when it is a word from the app's domain that could mean more than one thing, has competing synonyms, or was coined for this app. Not general programming words, not every noun.
- Define it in one or two sentences, from the user's side. List the synonyms to avoid.
- Keep terms in alphabetical order. Edit a term in place; never keep two entries for one idea.
- Once a term is settled, use it in every doc, ticket and message you write, and in new code names. Renaming it in existing code is a ticket, not a side effect.
- Settle a new ambiguity when it comes up, with a recommended term, following `interview`.
- The repo already has a glossary under another name → link to it from the top of `CONTEXT.md`, don't redefine its terms, and add new terms in `CONTEXT.md`.
- A feature that is a domain area of its own (not just a flow) may get its own glossary in its home. Link it from the root one. Terms used by more than one feature stay at the root.

## ADRs

Write one only when the decision is hard to reverse, would surprise a future reader, and came from a real trade-off. Otherwise the decision belongs in the doc that needs it (`architecture.md`, `feature.md`).

Place it by the ADR rule in `workflow-files`. Number it one past the highest in that folder. A folder that existed before the workflow keeps its own naming and format; follow it instead of the one below.

```markdown
# 0003 Use one database for all features
Status: accepted        # accepted | superseded by NNNN
Date: 2026-11-30

## Context
The forces at play, in a few sentences.

## Decision
What we do.

## Rejected
Each alternative and the reason it lost.
```

Never edit an accepted ADR's decision. Write a new one and set the old one's status to `superseded by NNNN`.
