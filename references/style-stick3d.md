# Style pack: stick3d (2.5D bean stickman in a real 3D world)

Flat, code-drawn bean-head characters acting inside an outlined 3D world, with a camera that never rests. Proven render path: KJ's private repo `KJ-AIML/stick3d` (Blender EEVEE world + code-drawn cast + word-cued camera + Thai captions). Reference short: `examples/win-vest` ("ทำไมวินมอเตอร์ไซค์ต้องใส่เสื้อกั๊กมีเบอร์"). Like every pack, this only supplies default numbers to the Direction & Quality Loop; the user still picks the render tool in setup.

## Look (default numbers)

- **Cast:** flat white bean heads, heavy ink outline, drawn per frame so faces never drift. Faces stay pure white under any light. 17 poses / 16 expressions as the floor; micro-expression change every 0.3–0.8 s; mouths move on quoted lines.
- **World:** real 3D sets with the same ink outline (inverted hull). Build the actual place the story happens: soi, shophouses, power poles with sagging wires, Thai signage, carts, motorbikes, a specific room. Generic grey boxes are below bar.
- **Costume carries character:** one readable item per role (numbered vest, uniform, school shirt, sarong, helmet with visor up so eyes still act).
- **Frame:** full-bleed 9:16, 1080x1920 final (draft 360x640, stills first).

## Horror adaptation

- Default light for ghost stories: `dusk`, `night`, `night-fog` or `interior-dim`, with one motivated practical (street lamp, fridge light, phone screen). Keep faces white: the horror comes from the world and the staging, not tinted faces.
- The ghost breaks the house rules on purpose: wrong facing (always `away` until the reveal), a face that does not micro-change, a held "creepy smile", or a figure that is in the set but never in the cast list until the scare.
- Scare shot: a static hold of 1.5–3 s (the only time the camera rests), then a crash-zoom or whip on the trigger word, with the hit synced to the sound. Before that, slow pushes, not fast orbits.
- Keep the story engine rules from `story-engine.md`: immediate hook, clear mid-clip jump-scare peaks, strong twist ending.

## Direction rulebook

- The camera never rests except on deliberate holds: every shot has a move (push, pull, orbit, crane, truck, tilt) plus one or two word-cued reframes.
- Cut or crash-zoom **on the word**. Inserts for every important noun (the bell, the amulet, the number, the photo).
- Vary angles: high establishing, low close-ups, over-the-shoulder, back views.
- Roughly 8 SFX per 10 s for comedy; for horror drop to 3–5 per 10 s and let silence build before peaks. SFX always clearly under the voice.
- Captions 1–2 words at a time, Thai segmented, white with black stroke, around 70% of frame height.
- Pace: 14–18 shots for 45–60 s; scale for longer formats. Narration at a normal storytelling pace for horror (the reference's fast cheeky read is for comedy).

## Quality bar and checks

- Always `stills` contact sheet first (one frame per shot: faces in frame, sets readable), then a low-res draft with voice and captions, then the final.
- Below bar: faces cut by frame edges, characters floating off the ground, empty undressed sets, a camera move with no motivation, a caption that misses its word, a scare whose hit is off-sync.
- Voice audio is cached so revisions cost nothing extra; re-mux captions/audio without re-rendering when only the mix changes.
