# Style pack: low-poly 3D first-person POV

The camera is the character's eyes. The feeling is the one in first-person Thai shorts such as *ลิฟต์ตัวสุดท้าย* and *รถเมล์เที่ยวสุดท้าย*: you are the last person in the lift, or the last passenger on the night bus, and you cannot look away from what enters the frame.

This pack plugs default numbers into the Direction & Quality Loop in `references/direction-and-quality-loop.md`. Copy them into the direction brief first. If a pass is below the bar, raise the numbers and re-render; do not only reword the prompt.

## Look

- **First person, held.** We see hands, a phone, a rail, a flashlight beam, the edge of glasses or a helmet if it is motivated. We do not cut to a third-person puppet unless a brief cutaway is earned (a security monitor, a reflection).
- **Low-poly 3D.** Visible facets, low triangle counts, small textures or flat colours, hard edges. The style is a designed limitation, not an unfinished model.
- **Thai locations at night, in depth.** An old condo lift and its corridor, the last songthaew or public bus, a wet market shuttered after close, a hospital hallway, a walk-up stairwell. Signage, buttons, posters and ads should be readable as Thai.
- **Light as the subject.** A single overhead tube, a flickering lift lamp, headlights through rain, the phone torch. Most of the frame is dark. The scare is often a face or a figure entering the lit area, or appearing in a brushed-metal door and a black window.
- **Head-motion, not a film crane.** A slight breathing bob, a look down at the hands, a hesitation before a door, a snap turn. Big cinematic orbits break the POV contract.

## Quality bar

A still should feel like a designed low-poly game cinematic, not a greybox level and not a high-end photoreal render. Materials are few and consistent. The hands match the world (same poly level, same light). Thai text on buttons and signs is drawn, not smeared. The scare is a modelled or staged figure in the same style, not a photographic face pasted onto the lens.

If the scene is untextured primitives in a default viewport, it is below the bar.

## Do

- Keep something familiar in the foreground (hands, a fare box, a lift panel) so the viewer always knows where they are standing.
- Use reflections, door gaps, security glass and phone screens as scare surfaces.
- Let sound place what the camera cannot yet see (footsteps above, a bell, a stop requested).
- Hold still for a breath before the scare, then let the thing enter the field of view.
- Keep typography either diegetic (in the world) or a thin caption under the view, never a huge title in the centre of a POV shot.

## Don't

- Don't switch to third-person coverage for convenience, except a motivated monitor or mirror cut.
- Don't use high-poly cinematic characters in a low-poly lift; one look.
- Don't fly the camera through walls, or orbit the hero from outside their body.
- Don't light the whole corridor evenly. Darkness is part of the pack.
- Don't make the scare a jump-cut to a stock horror still.

## Style-prompt block

Copy this into a production prompt or an image/video prompt:

```text
Look: low-poly 3D first-person horror, vertical 9:16. The camera is the
character's eyes: hands and a phone or flashlight in the foreground, a slight
breathing bob, looks down and hesitant turns, no third-person orbit. Low
triangle counts, visible facets, small textures or flat shading, consistent
materials. Thai night locations with readable Thai signage (old condo lift,
last bus, shut market, hospital corridor). One practical light in a mostly
dark space. Scares enter the field of view or appear in a reflection, modelled
in the same low-poly language — no photoreal face paste, no greybox demo, no
cut to an outside cinematic camera unless it is a motivated monitor or mirror.
```


## Defaults for the direction brief

Copy this block into the template in `references/direction-and-quality-loop.md`, then adjust.

```text
Feel: you are the last person in a Thai lift or on the last night bus. Low-poly
3D, first person, one practical light in a dark space. Sound: room tone, your
hands on metal, something approaching, one synced hit when it enters the frame.

Quality bar: a designed low-poly cinematic, not a greybox and not a photoreal
render. Hands match the world. Thai signage is drawn. The scare is modelled in
the same language.

Detail levels (defaults):
- Frame rate: 30 fps
- Average shot hold: 3.5 s or more, with a breath hold before the scare
- Mesh budget (floors, raise if a pass looks toy-like):
  hands / phone in foreground: 1,200-3,000 tris, with knuckles and a palm crease
  hero prop (fare box, lift panel, door): 800-2,000 tris, bevelled edges
  room shell: readable architecture, not 12-tri boxes; repeating props instanced
- Texture size: 128-256 px for small props, 256-512 px for walls; mostly
  nearest or very light filtering; Thai text on signs is sharp
- Shading: flat or 2-tone materials plus real light and shadow, not unlit viewport
- Palette: mostly dark; 1 practical (tube, headlight, torch); optional sick green
  or red LED as an event
- Camera: first person only; breathing bob; no third-person orbit
- Audio: about −16 LUFS, true peak ≤ −1 dBTP, SFX under the voice

Good: a still of the hands and a lift panel already feels authored and Thai.
Below the bar: untextured greybox, photoreal face paste, high-poly cinematic
character in a toy lift, even office lighting, camera flying through a wall.
```
