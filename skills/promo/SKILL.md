---
name: promo
description: Plan and render a promo video for the current product with /promo - a Reel (hook, content, outro) and/or a long-form promo (hook, intro, content, outro) - from a brand profile and the product's own docs. A utility outside the workflow.
disable-model-invocation: true
---

Load `interview` (how to ask and save) first if it is not loaded. Skills in this set sit side by side: where one cannot be loaded by name, read `../<name>/SKILL.md`.

A utility, not a workflow step: it reads the workflow's files but never writes to `.workflow/`, `AGENTS.md`, `CONTEXT.md` or `DESIGN.md`, and ends with no `Next:` line. Everything for one promo goes in `.promo/<slug>/` (`<slug>` = short kebab-case name); the developer reviews and commits `brief.md` and `beats.md`. Add `.promo/*/scenes/` and `.promo/*/renders/` to `.gitignore` the first time: video stays out of git.

The method lives here; everything brand-specific (colours, fonts, logo, intro, sting and outro clips, sound, voice, call to action) lives in a **brand profile**, read on every run and never written into this skill.

Forms:
- `/promo [what to promote]`: a new promo. No argument: the whole product.
- `/promo <slug>`: resume at the first step whose file in `.promo/<slug>/` is missing or not yet approved.

## 1. Brand profile

Use the first that exists:

1. `.promo/brand.md` in the project: a product with branding of its own.
2. `~/.promo/brand.md`: the creator's personal brand, shared by all their products. Agents with no home folder of the developer's (cloud agents) see only the project profile.

Read it whole and check every asset path it lists exists. None found → the setup interview in [brand-profile.md](brand-profile.md), drafting answers from the root `DESIGN.md`, logo files and theme tokens before asking; write the profile where the developer picks, then carry on.

**Done when:** you can name the profile's colours, fonts, sequence rules, call to action, and each brand clip's path or that it is missing.

## 2. Brief

Read the product as it describes itself, in this order, skipping what does not exist: `.workflow/idea.md`, `.workflow/index.md` and each listed feature's `feature.md` and `design.md` (at its Home), `CONTEXT.md` for the product's own words, `README`, the live URL. Interview only what those leave open: audience, the result to lead with, formats (Reel 9:16, long-form 16:9, or both), and what to film (URL, build, seeded demo data).

Write `.promo/<slug>/brief.md`: audience, problem, the **result** (the one-line outcome the hook shows), three **proof moments** (things the product visibly does, taken from Flow steps or Done when lines where they exist), call to action, formats, what to film.

**Done when:** the developer approves the brief and each proof moment is something a camera can show (a screen, an action, a number changing), not a claim.

## 3. Beats

Build the beat sheet from [structure.md](structure.md). Each **beat**: time range, scene type, what is on screen, caption or voice-over line, sound. Write `.promo/<slug>/beats.md`.

**Done when:** the hook shows the result within its budget, brand clips sit where the profile's sequence rules put them, every proof moment has a beat, the total is within the format's budget, and the developer approves it.

## 4. Scenes

First check the tools steps 4–6 need: a shell, `ffmpeg` and `ffprobe`, and a headless browser (Playwright) for generated and recorded scenes. Missing → ask ⭐ install them, or stop here with `brief.md` and `beats.md` as the plan.

Make each beat as its own clip in `.promo/<slug>/scenes/`, choosing its type from [scenes.md](scenes.md). Generated scenes use the profile's colours, fonts and caption style; intro, sting and outro come from the profile's clips, never rebuilt. A brand clip marked missing is a question: ⭐ make it now to the profile's description and save it beside the profile, or leave its beat out.

**Done when:** every beat in `beats.md` has a clip at the right length and size for each format.

## 5. Render

Assemble and render as [render.md](render.md) says, one file per format in `.promo/<slug>/renders/`.

**Done when:** each format's render exists and plays end to end at the planned length.

## 6. Check

Run every check in [render.md](render.md#checks). Fix what fails and render again. Report the render paths, the beat sheet and anything assumed; the developer decides whether it ships.

**Done when:** every check passes.
