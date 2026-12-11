# Assemble, render, check

## Assemble

1. Put the scene clips in beat order, with brand clips from the profile where the sequence rules say.
2. Captions: from the beat sheet's lines, in the profile's caption style, timed to the voice-over or to the beat. In 9:16 keep them between 60% and 80% of the height, clear of the app's own buttons.
3. Watermark: the profile's watermark file in its stated corner and opacity, on every content beat (not over the intro, sting or outro).
4. Audio: voice-over first, then sound effects on their event frames, then music under everything at −18 to −24 dB, lowered a further 6 dB under speech.
5. Transitions: hard cuts by default; the profile's sting is the only branded transition.

## Render

- Video: H.264, `yuv420p`, 30 or 60 fps (match the intro clip), CRF 16–20, `-movflags +faststart`.
- Audio: AAC 192 kb/s, 48 kHz, peaks under −1 dBFS; aim for about −14 LUFS integrated on long-form.
- One file per format: `<slug>-9x16.mp4` at 1080×1920, `<slug>-16x9.mp4` at 1920×1080.
- When the scene clips are generated as frames, encode the silent video once, then mux audio with `-c:v copy` when you only change the sound.

## Checks

Every one must pass before handing over.

- **Stills:** one frame from the middle and the edges of every beat (seek with `-ss` before `-i`). Read each: right content, nothing cut off, nothing overlapping, brand colours and fonts.
- **Sync:** each sound effect's onset lands on its event frame (find onsets from the audio, compare to the beat sheet's times).
- **Safe zones:** in 9:16, nothing important in the top 14% or bottom 20% (platform UI covers them).
- **Captions:** spelled right, matching the voice-over, readable for their whole duration.
- **Length:** each format's total within its budget in `structure.md`; the hook within its budget.
- **Data:** no real personal or customer data anywhere on screen.
