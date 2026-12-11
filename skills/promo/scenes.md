# Scene types

Each beat is one scene. Pick the type that shows the beat's idea most directly; between equal fits, take the profile's preferred scenes. All generated scenes use the brand profile's background, text, accent and muted colours and its fonts.

## Generated, not recorded

Generate scenes with a **stepped clock**: a page (HTML, or a Remotion composition) exposes `renderAt(t)`, and the renderer calls it once per frame and saves the frame. Nothing runs on real time, so every render is frame-exact and repeatable, and sound effects can be placed on the exact frame their event happens.

## Scripted screen recording

The main proof-moment scene for a web product. Drive the real app with Playwright and film it at the target size:

- Script the flow: each step is an action plus a wait for the visible result, never a fixed sleep.
- Seed clean demo data first: no real names, emails or customer data on screen.
- Use a large, deliberate cursor (drawn as an overlay) and slow, eased moves; typing at a steady 12–18 characters per second.
- Film at the format size: 1920×1080 for long-form; for 9:16, film a mobile viewport (e.g. 430×932 at device scale 2.5) or a desktop viewport framed in a browser mock with zooms.
- Hide what the viewer doesn't need: scrollbars, cookie banners, dev overlays.

A native mobile or desktop app can't be driven this way: ask the developer to record each proof moment to the beat sheet, then trim and zoom it here.

## Zoom and highlight

Over a recording: scale toward the region that matters (eased, 0.4–0.6 s), dim the rest, add a short label. Use it whenever the important part of the screen is smaller than a quarter of the frame.

## Code typing

A code block that types itself with syntax highlighting, for "how it's built" beats. Show 6–14 lines; highlight the one line that matters after it's typed.

## Terminal

A prompt that types a command and prints output, for setup, CLI or build beats.

## Diagram build

Boxes and arrows that appear in order, for architecture or data-flow beats. One new element per 0.5–1 s; the element being talked about is drawn in the accent colour.

## Number

A single figure that counts up or switches from before to after, with a one-line label. Used for hooks and results.

## Title card

Large text on the brand background, for the hook line or section changes. One line, about 8 words at most.

## Talking head

The creator on camera. Cut pauses and retakes, frame the face, captions in the profile's style. In 9:16 with a recording, put the face in a corner circle or the top third and the screen below.

## Recorded B-roll

The creator's own clips (desk, hands, device). Trim to the action and grade toward the brand's tones. Real-world footage can't be generated here: when a beat needs it and none is supplied, ask for a clip or pick another scene type.
