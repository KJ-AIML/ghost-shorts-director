# Style pack: black-and-white manga / comic panels

The film is a comic that moves. Still, inked panels are composed first; the camera then drifts, pushes and cuts between them. Horror comes from framing, contrast, and timing, not from a colour grade.

This pack plugs default numbers into the Direction & Quality Loop in `references/direction-and-quality-loop.md`. Copy them into the direction brief first. If a pass is below the bar, raise the numbers and re-render; do not only reword the prompt.

## Look

- **Ink and paper, not a 3D render.** Heavy blacks, clear mid-tone screentone or hatch, sharp highlights. Faces and rooms are drawn, with Thai features, hair, wardrobe and places.
- **Panel thinking.** Each beat is a composed panel: a close eye, a hand on a door, a long corridor, a splash page for the scare. The 9:16 frame may hold one panel at a time, or a vertical stack. Cuts are panel-to-panel, not continuous 3D motion.
- **Slow camera moves.** A Ken Burns drift, a push into an eye, a slight shake on impact, a pull-back that reveals a second figure already in the panel. The artwork stays still; the camera does the moving. Fast motion is speed lines, impact frames, and typography, not interpolated animation.
- **Sound on the page.** Thai onomatopoeia can be drawn into the art (โครม, ฟี้บ, สั่น) at the moment of the hit, in the same ink language as the panel.
- **Almost no colour.** The film is black, white and paper grey. If you allow one accent (a red seal, a red envelope, a drop of blood), use it rarely and on purpose. Most films in this pack should stay monochrome.

## Quality bar

A still should look like a printed horror chapter, not a pencil sketch and not a filtered photograph. Line weight is controlled. Faces act. Blacks are rich. Screentone does not moiré wildly. The scare panel is a designed composition (a face filling the frame, a hand from the margin, a blank white flash then a dense black), not a blurry zoom.

If the images are AI-photoreal stills with a "comic filter", or messy grey slurries with unreadable anatomy, they are below the bar. Redraw.

## Do

- Design the key panels on paper (or as stills) before any camera move.
- Use gutters, heavy black, and empty white as pacing tools: a silent panel, then the crash.
- Put the hook in panel one, already inked, already cropped for 9:16.
- Let captions sit in boxes or as typography under the panel, in a face that works for Thai.
- Hold a panel long enough to read it; then move or cut for a reason.

## Don't

- Don't fully animate every limb like a Saturday-morning cartoon; this pack is panels plus a camera.
- Don't introduce full colour mid-film "for the scare", unless a single planned accent was already in the look bible.
- Don't use anime-Japan street default if the story is Thai; draw the actual place.
- Don't hide bad anatomy under speed lines or grain.
- Don't open on a typographic title page with no drawing.

## Style-prompt block

Copy this into a production prompt or an image/video prompt:

```text
Look: black-and-white Thai horror manga / comic, vertical 9:16. Inked panels
with heavy blacks, controlled line weight, screentone or hatch, and composed
close-ups — not a 3D render, not a photographed actor with a comic filter.
The artwork is still; a slow camera drifts, pushes, or punch-ins across each
panel, then cuts panel-to-panel. Speed lines, impact frames, and drawn Thai
sound words (โครม, ฟี้บ) carry the hits. Almost no colour; at most one rare
accent if the story earns it. Thai faces, hair, wardrobe and places. Captions
in boxes or under the panel, readable in Thai. The scare is a designed splash
panel with a synced sound hit, not a blurry zoom and not a photoreal insert.
```


## Defaults for the direction brief

Copy this block into the template in `references/direction-and-quality-loop.md`, then adjust.

```text
Feel: a printed Thai horror chapter that moves only because the camera does.
Ink, heavy blacks, screentone, slow pushes. Sound: voice, paper-quiet rooms,
drawn impact words, one hard โครม on the scare panel.

Quality bar: a still looks like a printed horror page, not a pencil sketch and
not a photographed actor with a comic filter. Line weight is controlled. Faces act.

Detail levels (defaults):
- Frame rate: 30 fps for camera moves; the artwork itself is still
- Average panel hold: 4.0 s or more (panels need reading time); scare panel may snap
- Line weight at 1080 width: silhouettes 3-5 px, interiors 1-2 px, consistent
- Shading layers: paper white, at least 2 screentone or hatch densities, full black;
  no muddy mid-grey slurry
- Palette: black, white, paper grey; at most one planned accent (a red seal or
  envelope), used rarely or not at all
- Panel build: key panels designed as stills first; then a slow drift, push, or
  punch-in; cuts are panel-to-panel
- Caption / box lettering: Thai-capable, cap-height about 42-56 px, clear of faces
- Audio: about −16 LUFS, true peak ≤ −1 dBTP; impact words and the scare hit land
  on the frame change

Good: one cropped panel, printed, would already work as a thumbnail.
Below the bar: filtered photographs, unreadable anatomy hidden under speed lines,
full-colour scare mid-film, a typographic title page with no drawing, fully
limb-animated cartoon motion (that is a different pack).
```
