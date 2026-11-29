# Style pack: 2D Thai ghost cartoon

The look of *ห้ามลืมตา* and *ห้ามเก็บซองแดง*: a puppet-style 2D cartoon that still feels like a Thai night, not a children's show and not a realistic rotoscope.

This pack plugs default numbers into the Direction & Quality Loop in `references/direction-and-quality-loop.md`. Copy them into the direction brief first. If a pass is below the bar, raise the numbers and re-render; do not only reword the prompt.

## Look

- **Puppet-style 2D characters.** Cut-out parts: head, blinkable eyes, a mouth that opens with the voice, a small set of arm and body poses, idle breathing. They read as designed puppets, not as traced video and not as 3D.
- **Thai settings, specifically drawn.** Wooden shophouses, a Chinese-Thai ancestor shelf, a provincial market, a Bangkok condo bathroom, a hospital ICU, a wet soi under orange street light, a cemetery wall across the road. Wardrobes, shoes, signage, offerings and food should look Thai (or Thai-Chinese, if the story is).
- **Dark-night palette.** Most of the frame is night blue, brown-black, and warm practical lamps. Skin is lit by those lamps, not by a bright generic key.
- **Green underlight on scares.** When the scare hits, a sick fluorescent or ghost-green lift comes from below or from a phone, a monitor, or a doorway. It is an event, not the default grade.
- **Atmosphere that is drawn, not pasted.** Film grain, a vignette, dust in a lamp beam, a slow camera drift or push on a held shot, lights that flicker for a reason.
- **Typography in Thai.** A clean, bold, Thai-capable face for titles, captions and the final question. The title sits on the picture, not on a black card.

## Quality bar

A still frame should look like a directed short, not a sticker collage. Faces have a designed silhouette and a readable expression. Backgrounds have depth (foreground, room, a window or street beyond). The scare frame is still in the same drawing language — a puppet under green light, not a photoreal face dropped in.

If a still looks like clip art on a flat rectangle, it is below the bar.

## Do

- Design a small, reusable cast and a few specific rooms, then light them carefully.
- Give every character a silhouette you could recognise in one-colour (a pink taped slipper, a grey hoodie, a red qipao).
- Hold medium and close shots long enough to act: a blink, a breath, a hand tightening.
- Use the green underlight and a hard cut only at the scare, with the sound hit.
- Keep typography off faces and hook objects.

## Don't

- Don't switch to realistic or anime faces for the scare, "so it is scarier". Stay in the pack.
- Don't use generic Western suburban rooms unless the story is set there.
- Don't fill the night with neon cyberpunk colours, or with a bright daytime palette.
- Don't flap mouths on every frame with no head or body motion; it reads as a demo.
- Don't cover a character's hair or eyes with the title (a common cover mistake).

## Style-prompt block

Copy this into a production prompt or an image/video prompt:

```text
Look: puppet-style 2D Thai ghost cartoon, original characters, vertical 9:16.
Cut-out puppets with a designed silhouette, idle breathing, blinks, and a mouth
that opens with the voice. Thai places and wardrobe, specifically drawn (not a
generic cartoon house). Dark-night palette: brown-black and night blue, warm
practical lamps, deep shadow. Scare moments get a sudden sick green underlight
from below or from a phone or monitor, then it is gone. Slow camera drift or
push on held shots, soft film grain, vignette, dust in lamp light. Thai typography
burned in on the picture, never a title on black. The scare frame stays in the
same 2D puppet language — no photoreal insert, no clip-art collage, no cute
sticker look.
```


## Defaults for the direction brief

Copy this block into the template in `references/direction-and-quality-loop.md`, then adjust.

```text
Feel: a directed Thai 2D ghost puppet film at night, warm lamps, sudden sick-green
scare light. Sound: natural-pace Thai voice first, quiet rooms, one hard synced hit.

Quality bar: a still should look like a designed short, not clip art on a rectangle
and not a children's cartoon. Faces have a silhouette and an expression. Rooms have
depth. The scare frame stays in the same puppet language.

Detail levels (defaults):
- Frame rate: 30 fps
- Average shot hold: 3.5 s or more
- Puppet construction: 6+ named parts (head, eyes, mouth, body, two arms at least);
  3 or more arm/body poses; idle breath; blinks; mouth opens with the voice
- Line / edge: clean, even silhouette edge; no sketchy mixed weights
- Shading layers: 3-4 tones on a form (lit, mid, core shadow, optional rim)
- Palette: about 60% night blue / brown-black; warm practical lamps; sick green
  underlight only on the scare, then it is gone
- Light: 1 key (practical lamp or window), contact shadow, vignette, light grain
- Caption cap-height: about 42-56 px at 1080 width; safe margins 80 px top and 140 px bottom
- Audio: about −16 LUFS, true peak ≤ −1 dBTP, SFX clearly under the voice

Good: a close-up still reads as a designed Thai character in a real room.
Below the bar: sticker collage, mouth-flap-only, photoreal scare insert, title on black,
title covering the hair or eyes, bright daytime grade, generic Western rooms.
```
