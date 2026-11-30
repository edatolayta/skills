---
name: interview
description: Shared rules for interviewing the developer - draft answers first, ask only what matters in two or three numbered rounds, each question with a recommended answer, saved to the repo after every round. Use whenever a workflow skill needs decisions from the developer.
user-invocable: false
---

How every workflow skill asks the developer for decisions. The calling skill names the topics and the file the answers go in; this skill says how to ask.

## Draft first

- Look facts up yourself: code, docs, workflow files, `AGENTS.md`, `CONTEXT.md`. Ask only for decisions, or for facts only the developer knows (their users, their business, their deadline).
- Read the `## Open` sections of earlier workflow files (`idea.md`, `architecture.md`, `feature.md`). Items needed by this step go into round 1.
- Fill every topic with your best recommendation. Ask only where a wrong guess would change what gets built. The rest is decided without asking and listed at the end.

## Rounds

Aim for two rounds, three at most.

- **Round 1**: every high-impact unknown, up to eight questions, grouped by topic.
- **Round 2**: only the follow-ups the answers raised.
- After round 3, anything still unknown goes to the file's `## Open` section instead of another round, keeping its number and recommendation and naming the first step that cannot go ahead without it: `- Q14 Monthly or per-station pricing? ⭐ Per station · needed by /features`. That step asks it in its round 1. Whichever step settles it writes the answer into the file it came from and deletes it from Open.

Number questions across the whole interview (Q1, Q2, … continuing in later rounds and sessions), so the developer can answer by number. Start each round with `**Round N**` and show each question like this:

```
❓ **Q1. What does "do chores" mean?**
⭐ Recommended: shift checklists (opening, closing, tank readings). Most stations run on these.
Other options: maintenance log · cleaning schedule
```

End the round with: `Reply ok to accept every ⭐, or answer by number (for example Q2: several stations).`

A round of four questions or fewer, each with clear options, may use the agent's multiple-choice tool instead (in Claude Code, `AskUserQuestion`): header `Q1 <topic>`, the recommended option first, labelled `⭐ <answer> (Recommended)`.

- "You decide" or "not sure" → take the recommendation. That is a decision.
- Never ask again what is already settled, in this interview or in the files.
- The calling skill may name a question with no recommended answer.

## Saving

The file is the interview's memory, so a fresh session can continue from it.

- Write the file after round 1 with everything drafted so far.
- Before showing a round, write its questions under `## Still to ask`, numbered and with recommendations, exactly as shown.
- When answers come in, move each into its section and delete it from `## Still to ask`.
- Resuming (the file has `## Still to ask`): show those questions again unchanged, then continue.

## Finishing

When nothing is left to ask, delete `## Still to ask` and let the calling skill report. The report lists the decisions you made without asking, so the developer can correct any of them in a reply, then every Open item with the step that needs it, and ends with the `Next:` line. When the next step needs Open items, say so on the Next line: `Next: /architect (asks Q14 first)`.

So the developer can always tell where they are: a message with ❓ questions needs answers; a message ending in `Next:` means the interview is over.
