# Style pack: pixel art (8bitEngineering / 8bitScience craft, for horror)

This pack borrows a **craft bar**, not a plot, from public short videos by 8bitEngineering, 8bitScience, and related 8-bit explainer channels. Those films are usually machine explainers. Here the same bar is used to tell a Thai ghost story.

This repository contains no frames or audio from their work, and is not affiliated with them.

This pack plugs default numbers into the Direction & Quality Loop in `references/direction-and-quality-loop.md`. Copy them into the direction brief first. If a pass is below the bar, raise the numbers and re-render; do not only reword the prompt.

## Look

- **One fine pixel grid for the entire picture**, including characters, rooms, props, captions and UI labels. No mixed pixel sizes, no sharp vector text on a pixel world, no smeared upscale.
- **Outlined, shaded sprites.** A thin dark outline on silhouettes. Two to four shading tones on a form, with light from a consistent direction. This is crafted pixel art, not flat unshaded 8-bit stamps.
- **Smooth motion around 30 fps.** Walks, camera moves, flickers and particle hits are fluid. Choppy "on twos" animation is a deliberate effect, not the default, and not an excuse for a stiff puppet.
- **In-scene pixel-font UI labels.** Names, times, warnings, a phone screen, a heart-monitor readout, a bus number: all sit in the world, on the same grid, in a chunky pixel font. They are part of the picture, not a modern UI overlay.
- **Planned multi-shot cutaways.** Wide, medium, close, a cut to a labelled object, a cut back. The camera can push, snap, or hold. It does not hover in one wide shot for 50 seconds.
- **Audio synced to on-screen hits.** A footstep, a blink of a label, a flash, a door slam, a scare frame: the sound lands on that frame.

Horror adaptation: the world is mostly near-black, with one practical light (a phone, a tube light, a shrine candle) and one or two accent colours (sick green, shrine red, monitor amber). Glow is reserved for events: a flash, a screen, an eye.

## Quality bar

A film in this pack should be able to stand next to a careful 8-bit short on a timeline, except that the subject is horror rather than a machine. Perspective, or at least a clear ground plane and light, is present. Sprites are drawn, outlined and shaded. Labels are typographic and on-grid.

**A rough procedural or code-drawn demo is below the bar.** Simple geometric bodies, unshaded cubes, default fonts, jittery camera, and "we will polish later" placeholders fail this pack even if the story is good. If it looks like a game jam prototype, start the look over.

## Do

- Decide the grid and the palette before the first frame, and apply them to text as well as art.
- Light from one direction. Put a contact shadow on the ground.
- Plan cutaways to the clue objects (a phone screen, a ring inscription, a monitor line) as their own shots, with a label and a synced tick.
- Keep motion smooth at 30 fps; use smear or a one-frame flash only on the scare.
- Let the scare hit be a palette flash or a hard cut, still on-grid, still outlined.

## Don't

- Don't mix pixel sizes, or drop in a high-res face "for the scare".
- Don't use a system font, a rounded UI kit, or soft-filtered upscaling.
- Don't present unshaded shapes, stick figures, or raw procedural primitives as the final look.
- Don't leave labels unsynced, or hold one master shot while the narration talks.
- Don't copy frames, characters, or title treatments from 8bitEngineering, 8bitScience, or any other specific film. Match a craft bar, not a shot.

## Style-prompt block

Copy this into a production prompt or an image/video prompt:

```text
Look: crafted pixel-art horror, vertical 9:16, one fine pixel grid for the
whole frame including typography. Outlined, shaded sprites with 2-4 tones and
a consistent light direction, not flat unshaded stamps. Smooth motion around
30 fps. In-scene chunky pixel-font labels and screens (phone, clock, monitor,
warning) sitting on the same grid, never a modern UI overlay. Planned cutaways:
wide, medium, close, object insert, back again — not one locked wide shot.
Dark near-black world, one practical light, sparse accents (sick green, amber,
shrine red). Glow only on events. Every on-screen hit (flash, footstep, slam,
scare cut) has a sound on the same frame. Quality bar: a careful 8-bit short,
not a rough procedural or code-drawn demo, not mixed pixel sizes, not a copied
shot from any existing 8-bit channel.
```


## Defaults for the direction brief

Copy this block into the template in `references/direction-and-quality-loop.md`, then adjust.

```text
Feel: a careful 8-bit short, but the subject is Thai horror. Outlined, shaded
sprites, in-world pixel labels, hits synced to the frame. Sound: voice first,
ticks and slams on the picture, one scare stab.

Quality bar: could stand next to a careful 8-bit short on a timeline, except it
is a ghost story. One grid, real light, labels on-grid. A rough procedural or
code-drawn demo is below the bar.

Detail levels (defaults):
- Frame rate: 30 fps, motion on ones for moving parts
- Average shot hold: 3.5 s or more; planned cutaways, not one locked wide
- Pixel grid: 270×480 logical pixels, nearest-neighbour upscale ×4 to 1080×1920
  (one grid for art, labels, and UI; no mixed pixel sizes)
- Outline: 1 logical pixel, even, on every silhouette
- Shading layers: 2-4 flat tones plus a 1-pixel checker dither where tones meet
- Palette: about 60% near-black; 2-3 accents (sick green, amber, shrine red);
  glow only on events
- Light: 1 key, 1 optional rim, a contact shadow on the ground
- Labels: chunky pixel font, cap-height about 7 grid cells for captions, about 14
  for titles; in-scene screens on the same grid
- Audio: about −16 LUFS, true peak ≤ −1 dBTP; every flash, footstep, slam and
  scare cut has a sound on the same frame

Good: a paused frame is already a finished pixel illustration with readable labels.
Below the bar: unshaded primitives, default fonts, mixed resolutions, soft
upscaling, a photoreal face, a game-jam greybox, a copied shot from any 8-bit channel.
```
