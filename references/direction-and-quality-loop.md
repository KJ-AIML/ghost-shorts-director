# Direction & Quality Loop

This is the core of the skill. It is style-agnostic. Do it **before any production**, and again after every draft or render, until the film passes the bar you wrote down.

On a first-time build, the setup wizard in `references/setup-onboarding.md` comes even before this brief. Story engines, the layout picker (now a step inside setup), engagement rules and style packs come after. They plug numbers, typography and narrative rules into this loop. If the loop is solid, a change of style still comes out good, because "good" was defined as craft numbers and a bar, not as a mood adjective.

## Why the brief still comes before production

A model that starts by "making the video" usually produces a soft first draft and then rewords the prompt ("more cinematic, more detailed, scarier"). That does not raise the skill level. A model that first writes a direction brief is forced to say, in numbers, what the picture and the sound must be. When the draft is below the bar, the next move is to **raise those numbers** and re-render: more mesh, more in-betweens, another shading layer, a cleaner mix — not a new adjective.

## Part 1 — Direction brief (before any production)

Write this down and keep it next to the film. Fill every heading. If a style pack is already chosen, start from its **defaults for the direction brief** and adjust. If no pack is chosen yet, invent numbers that match the feel, then pick a pack (or a custom look) that can actually hit them.

Do not start full production until this brief exists. On a first-time build, run `references/setup-onboarding.md` first, wait for every pick, and paste the Setup block at the top of this brief before you fill the rest. The typography and length answers come from `references/layout-picker.md`, which is a step inside that wizard. Never leave the render tool, the voice source, or the style for a lane to choose later.

### Template (fill in)

```text
# Direction brief

## Setup (locked)
Team mode: solo / 5-agent team / custom (___ lanes):
Style pack: low-poly 3D / pixel 8-bit / 2D Thai ghost / manga B/W / AI image plus motion / custom:
Render tool: Remotion / HTML-canvas / Three.js / Veo or Google Flow / other (name it):
Voice source: Gemini TTS (AI Studio) / Gemini CLI proxy / ElevenLabs / other TTS / user recording:
Voice cast (role → voice):
Image source: Gemini or Nano Banana / other (name it) / none (drawn in the render tool):
Layout and length: (A / B / C / D typography) + Short 45-59 s or format (E) 8-16 min:
Budget: lean / max quality:
Posting targets (do not post until the user says yes):

## Feel and references
Look we want it to feel like:
Sound we want it to feel like:
References (describe the craft only; do not copy shots, frames, or characters):
Feeling 10 seconds in:
Feeling at the ending:

## Format (locked unless the user says otherwise)
Length: 45-59 seconds for a Short, or 8-16 minutes for format (E) a long vertical episode: ___
Frame: vertical 9:16, 1080×1920
Frame rate: 30 fps
Layout pick (A full-bleed captions / B 16:9 letterbox / C comic stack / D POV minimal) and format (E long vertical episode, 8-16 min, usually with A). Fill after the first-time picker: ___
Typography and safe zones (title, episode tag, captions, CTA): ___
Engagement goal (comment question, rewatch hook, pinned-comment plan): ___
Captions: burned in, Thai-capable, readable at phone size, placement follows the layout pick

## Quality bar
One sentence for the bar (what this must be able to stand next to):
Must-have craft (3-6 bullets, testable in a still or a mute pass):

## Detail levels (concrete numbers)
Fill every line that applies. Delete a line only if the medium cannot have it, and say why. Do not write "high detail" or "quality textures" without a number.

- Frame rate: ___ fps (animation of motion; camera may be 30 even if artwork is held)
- Average shot hold: ___ seconds (default 3.5 or more)
- Pixel grid / sprite resolution: ___ × ___ logical pixels, upscale method ___, sprite size ___
- 3D mesh budget: environment ___ tris per hero prop; character / hands ___ tris; no unshaded greybox in the final
- Texture size and filtering: ___ px, filter ___ (often nearest-neighbour)
- Line weight: ___ px at 1080 width for silhouettes; interior lines ___
- Shading layers / tone count: ___ tones on a form, plus ___ (dither / hatch / screentone / rim)
- Palette rules: ___% of the frame is near-black or paper; accent colours: ___, used only for ___
- Light setup: ___ key lights, direction ___, shadow ___, event light ___
- Animation density: idle motion every ___ frames; blinks; in-betweens on fast moves; smear yes/no
- Caption size: cap-height ___ px; safe margins top ___ / bottom ___
- Audio: integrated loudness about ___ LUFS (default −16); true peak ≤ ___ dBTP (default −1); SFX ___ dB under the voice; scare hit punches but stays under the voice peak

## What "good" looks like
A still frame:
Motion:
Sound:

## What is below the bar (automatic fail for this film)
-
-
-
```

### Rules for the numbers

- Every number must be checkable from a still, a frame-step, a contact sheet, or a loudness meter. If you cannot check it, it is not a detail level yet.
- Prefer ranges only when a single number would be dishonest (for example "hands 800-2,000 tris"). Still give a floor.
- References describe **craft** ("outlined sprites on one grid, labels in-world, hits synced to the frame"), not a shot to copy.
- Format numbers (45-59 s, 9:16, −16 LUFS, −1 dBTP, 3.5 s holds) stay locked unless the user changes them. Craft numbers are allowed to go **up** in later loops. They should not go down to make the job easier.

## Part 2 — Improvement loop (after every draft or render)

Run this loop on a beat-board, a still pass, a rough cut, and the "final" render. One cycle:

1. **Watch or inspect against the brief**, not against your memory of the prompt. Use stills, a contact sheet, frame-step, and headphones.
2. **Score the critique scorecard below.** Be harsh. Half points are allowed.
3. **List concrete fixes**, each tied to a timestamp or a shot, and to a number in the brief ("the hand is a 200-tri mitt in shot 4; rebuild at 1,200 tris with knuckles and a palm crease").
4. **Raise the skill level** where the film missed the bar. Change a craft parameter. Do not only reword the prompt.
5. **Re-render** the affected shots or the whole film.
6. **Repeat** until the scorecard passes and no hard fail is left, or until the user stops you.

Three cycles is a normal minimum when the first pass is below the bar. Stopping after one soft draft is a failure of the loop, not a finished film.

### Raise the skill level (required when below the bar)

"More cinematic" and "add more detail" are not upgrades. An upgrade changes a number or a concrete craft setting, then you render again. Pick from this list, or invent an equally specific one:

| If you see this | Raise this |
|---|---|
| Boxy, faceted, or toy-like 3D | Mesh budget (more tris, bevels, a second edge loop on hands and faces). Texture size up one step. |
| Flat, sticker-like, no form | One more shading tone or layer. A single key light and a contact shadow. A rim or underlight only on the event. |
| Soft, mushy, mixed resolutions | Lock one grid. Nearest-neighbour upscale. One outline width. Redraw off-grid parts. |
| Stiff or twitching motion | More in-betweens. Animate on ones at 30 fps for the moving parts. Add idle breath and blinks. Hold the shot longer (raise the hold toward 3.5-4 s). |
| "Demo" animation (mouth flap only) | Add body, head, and hand poses; a smear or impact frame on the scare. |
| Weak or even lighting | Reduce fill. Strengthen one key. Darken the world. Make the hero or the hook the brightest thing. |
| Thin or messy line art | Raise silhouette line weight to the brief, tidy interiors, replace muddy grey with screentone steps. |
| Photoreal insert in a stylised film | Rebuild the scare in the same medium and the same detail numbers. |
| SFX in front of the voice, clipping, TTS zip or pop | Drop SFX 6-8 dB, re-limit to ≤ −1 dBTP, trim bursts and head-pops, re-measure −16 LUFS. |
| Captions covering faces or too small | Raise cap-height, move into the safe area, clear before the next line. |

After you raise a number, **write the new number into the direction brief** so the next cycle is judged against the higher bar, not the old one.

### Critique scorecard

Score each line 0, 0.5, or 1. This scorecard is about direction and craft. Score the story separately with the rubric in `SKILL.md`.

| # | Check | 0 / 0.5 / 1 | Evidence (shot or timestamp) | Fix and the number you will raise |
|---|---|---|---|---|
| 1 | The picture and sound match the written feel and references (craft, not a copied shot) | | | |
| 2 | A still from a main shot clears the quality bar and is not a "below the bar" example | | | |
| 3 | The stated detail numbers are actually visible (grid, mesh, line, tones, texture) | | | |
| 4 | Light and depth: you can tell where the light comes from; the hook is readable | | | |
| 5 | Motion and holds: frame rate and average hold match the brief; nothing is stiff or twitchy by accident | | | |
| 6 | One look: no style drift, no photoreal insert, no mixed resolutions | | | |
| 7 | Audio: voice leads, scare hit is on the frame, loudness and true peak match the brief, no TTS artefacts | | | |
| 8 | Captions and typography match the brief and leave faces and hook objects clear | | | |
| 9 | This cycle named at least one craft number to raise if the film was below the bar (or justified a pass) | | | |
| 10 | After fixes, a stranger could see the difference in a still or a mute pass | | | |

**Pass:** 8/10 or more, and no line scored 0.

**Hard fails** (the cycle does not pass, whatever the total):
- The direction brief was never written, or has adjectives instead of numbers
- The film is a rough procedural or placeholder demo
- Below-the-bar items from the brief are still present
- The "fix" was only a reworded prompt, with no craft number changed
- Mix fails the locked audio targets, or obvious TTS bursts remain

Write the filled scorecard into your notes each cycle, with the new detail numbers.

## How style packs plug in

A style pack does not replace this loop. It supplies:

- a feel-and-references paragraph
- default detail numbers for the template
- a pack-specific quality bar and below-the-bar list
- a style-prompt block you can paste into production

Copy those defaults into the direction brief, then run the same loop. If you invent a fifth style, write the same kind of defaults first, then use this file unchanged.
