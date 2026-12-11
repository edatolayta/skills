# Brand profile

The one file that makes promos look like they come from one creator or one product. `/promo` reads it on every run and keeps all brand decisions here. It is separate from the app's `DESIGN.md`: that file styles the product's screens, this one styles videos about it (clips, sound, captions, call to action).

## Where it lives

- `~/.promo/brand.md`: the creator's personal brand, used by every project.
- `.promo/brand.md` in a project: a product with branding of its own. It replaces the personal profile for that project.

Asset paths in the profile are relative to the profile's own folder. Keep the assets beside it, e.g. `~/.promo/assets/`.

## Fields

Copy this shape. Every field is required unless marked optional.

```markdown
# Brand: <name>

## Identity
- Name: <how the brand is written on screen>
- Handle: <page or account name>
- Tagline: <optional>
- Voice: <3–5 words for tone, plus one sentence on how it talks>

## Colours
- Background: <hex>
- Text: <hex>
- Accent: <hex> — <what it is used for>
- Muted: <hex>

## Type
- Display: <font, weight, case rules>
- Body / captions: <font, weight>
- Font files: <path or package>

## Logo
- Symbol: <path to svg>
- Lockup: <path to svg>  (optional)
- Watermark: <path>, <corner>, <size as % of width>, <opacity>

## Brand clips
- Intro (16:9 / 9:16): <paths>, <length>
- Sting (16:9 / 9:16): <paths or "missing">, <length>
- Outro (16:9 / 9:16): <paths or "missing">, <length>
- Sound signature: <description, and the source file if any>

## Sequence rules
- Short vertical: <order>
- Long-form: <order>

## Scenes (optional)
- Preferred: <scene types from scenes.md to favour when two fit equally>

## Captions
- Style: <font, size, colours, case, background or outline>

## Call to action
- <the line the outro and captions use>
```

## Setup interview

Run it when no profile exists, through `interview`, drafting each ⭐ answer from what the project already shows (the root `DESIGN.md`, logo files, CSS variables or theme tokens, the README). Cover, in this order:

1. Personal brand or this product's own brand? (decides where the file goes)
2. Name, handle, and voice.
3. Logo files, colours and fonts: point to existing files or tokens before asking for values.
4. Existing intro, sting, outro and sound: paths, or "none yet".
5. Call to action.

Use the default sequence rules from `structure.md` unless the user wants others. Write the profile, then list any brand clip still missing: offer to make it before the first promo, since every promo will reuse it.
