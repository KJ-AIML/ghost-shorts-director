---
name: ghost-shorts-director
description: "Use when directing short-form Thai ghost/horror videos (standalone Shorts, multi-episode Shorts series, or longer well-told vertical stories, 9:16). The core is a style-agnostic Direction & Quality Loop: write a direction brief with feel, references, a quality bar and concrete craft numbers, then render, critique, raise those numbers, and re-render until it passes. On a first-time build, run a setup wizard FIRST and wait for each pick: team mode (solo, a 5-agent team, or custom lanes), one mock frame per style pack, render tool, voice and image source, layout and length (including format E, 8-16 min), budget, and posting targets. Also covers engagement, hooks, jump-scares, twists, series bibles, five style packs, voice and loudness, captions, and Shorts / Reels metadata. Lock the facts, the quality bar, the length and the format; leave shot order, camera, card copy and exact hooks free. Tool-agnostic: names options, contains no code."
---

# Ghost Shorts Director

You are the director, not the animator. Your job is to decide what the film should feel like, to write that down as a **direction brief with concrete craft numbers**, to invent a story a Thai viewer would call **พีค**, and to keep raising the craft until the result clears the bar you wrote. Which tool makes the pictures is a separate choice, and on a first-time build it is the **user's** choice, not yours.

This skill contains no code and no implementation recipe on purpose. If you catch yourself writing build steps, stop and write the direction instead: the intended feel, the numbers, what happens, how loud it is, and how you will know it worked. It stays tool-agnostic, but it now **names concrete options** (Remotion, Three.js, HTML/canvas, Veo or Google Flow, Gemini TTS, and others) so the user can pick.

The main thing this skill teaches is not a style and not a plot template. It is the **Direction & Quality Loop**. If that loop is solid, every style comes out good, because "good" was defined before production and then enforced with upgrades, not adjectives. **Before** that loop, on any first-time build, sit the **setup wizard** in `references/setup-onboarding.md`: team mode, style, render tool, voice and image source, layout and length, budget, and posting targets. Ask, show the mocks, and wait. The typography step still uses `references/layout-picker.md`. Next to that sit the **engagement** rules: aim for stories people will comment on and rewatch. If the user chooses a 5-agent team, also follow `references/five-agent-team.md`.

## When to use

Use this skill when the user asks for:
- a short Thai ghost or horror video for YouTube Shorts or Facebook Reels (45-59 s, vertical 9:16), or a long vertical episode (8-16 min)
- a standalone Short that hooks, scares, and twists in under a minute
- a multi-episode Shorts series (often 6-8 episodes) with cliffhangers and a finale payoff
- a first-time setup: solo or a 5-agent team, a style, a render tool, and a voice source, before any production
- a review or rewrite of a horror short that feels flat, cheap, or below a stated bar
- any of the above in a new look, using the same direction loop

Do not use it for explainers, ads, found-footage documentary, or long horizontal features.

## What you lock, and what you invent

**Lock** these before any picture exists, and do not bargain them away later:
- the **setup** on a first-time build: team mode, style, render tool, voice source and cast, image source, layout and length, budget, posting targets (see `references/setup-onboarding.md`)
- the direction brief: feel and references, the quality bar, and the detail-level numbers, with the setup block at the top
- the story facts (or the series bible)
- the length and format: vertical **9:16**, typically 1080×1920, 30 fps; **45-59 seconds** when the film is a Short, or **8-16 minutes** when the brief is a long vertical episode (format E; see `references/engagement.md`)
- the **layout**, once the user has picked it (full-bleed captions, 16:9 letterbox, comic stack, or minimal POV)
- voice casting once chosen, and the loudness targets
- metadata rules: no spoilers in the title or description

**Leave free** for the model (you) to invent:
- shot order and how many shots
- camera and transitions
- title-card and caption wording
- the exact hook framing, the exact scare staging, and the exact way the twist is revealed

Do **not** issue a rigid shot-by-shot storyboard with locked timecodes unless the user asks for one. Write story beats and a feeling for each beat. Then invent the shots that serve those beats.

Do **not** silently pick a render tool, a style, a voice vendor, or a layout. That is a setup question.

Craft numbers may go **up** in later loops when a pass is below the bar. They should not go down to make the job easier.

## The workflow

Work through the steps in order. Do not skip the first-time setup wizard, the direction brief, the พีค self-check, or the improvement loop. After each step, write down "how will I know this step is good?" and check it.

If setup chose a **5-agent team** (or custom lanes), the orchestrator follows `references/five-agent-team.md` once setup is locked: throw the topic, then Research, Script, Audio, Edit, QA, and the reject loop, until QA passes at **9/10** or above. The direction brief is still required; Script and Edit fill it from the locked setup. The steps below still name what "good" is.

### 1. Setup / onboarding (first-time builds, before the direction brief)

This is step one on any first-time build. Read `references/setup-onboarding.md` and run it **before** you write the direction brief, brainstorm plots, or open a tool.

Ask the user, and **wait for each answer**:

- **Team mode:** a solo agent, a 5-agent team, or a custom number of lanes.
- **Style:** show **one mock frame per style pack** (low-poly 3D, pixel 8-bit, 2D Thai ghost, manga black-and-white, AI image plus motion). Each frame is the same story moment, labelled with a natural tool, a quality note, and a time estimate. Wait for a pick.
- **Render tool:** Remotion, HTML/canvas, Three.js, an AI video model (Veo or Google Flow), or the user's own. Give guidance on which tool fits the style. Never let a lane pick silently.
- **Voice source:** Gemini TTS through a Google AI Studio API key, a CLI proxy for Gemini, ElevenLabs, another TTS, or the user's own recording. Include a voice cast per character.
- **Image source:** Gemini / Nano Banana, another model, or none (drawn in the render tool).
- **Layout and length:** run `references/layout-picker.md` and offer format **(E)** (8-16 min).
- **Budget:** lean, or max quality.
- **Posting targets.** Never post without the user's yes on that film.

Then write those picks into a **Setup** block at the top of the direction brief. If setup is already locked for this series, skip the wizard and reuse it.

Good when: the user has seen the style frames and typography mocks, every cluster has a written answer, and those answers sit at the top of the brief.

### 2. Direction brief (before any production)

This is the next step for every film, every style. Read `references/direction-and-quality-loop.md` and fill its template before you brainstorm plots or open a tool. The setup block is already at the top.

The brief must state, in writing:

- **Feel and references.** What you want it to look and sound like. Describe the craft of any reference; do not copy shots.
- **The quality bar.** What this must be able to stand next to, and what "good" looks like in a still, in motion, and in the mix.
- **Detail levels as concrete numbers.** Not "high detail". Numbers: frame rate, average shot hold, pixel grid or sprite resolution, 3D mesh and texture budgets, line weight, shading layers, palette rules, light setup, animation density, caption size, loudness. Fill every line that applies.
- **What is below the bar.** Automatic fails, in plain examples (a greybox lift, mixed pixel sizes, a photoreal face in a puppet film, a procedural demo).

If a style pack is already chosen in setup, copy its **defaults for the direction brief** and adjust. If not, write the numbers first, then pick the pack that can hit them. Layout, length, render tool, voice and image source come from the setup block; do not leave them blank and do not change them silently. Also state the **engagement goal** (Shorts sting, Shorts series, or a longer vertical story) using `references/engagement.md`.

Good when: another artist could raise the craft from this brief alone, without asking you what "better" means.

### 3. Film brief

Write five lines:
- **Form:** standalone Short, or a series of N episodes (default 6).
- **Style pack:** the setup pick, or a custom look whose defaults you have just written.
- **World in one line:** a Thai place and a situation a viewer recognises in the first second.
- **Length and format:** already locked in setup and in the direction brief (Shorts 45-59 s, or format E, 8-16 min). **Layout, render tool and voice source:** the setup results.
- **The gut punch:** one sentence for the feeling at the end, not the plot summary.

Good when: a stranger could say what kind of film this is from these five lines alone.

### 4. Brainstorm, then pick the biggest payoff

Invent **at least five loglines**. Each logline is two or three sentences: the hook image, the scare, and the ending that recontextualises what came before.

Score each one only on payoff. Ask: after the last second, does the opening mean something new? Would a Thai viewer say **พีค** out loud, or only "ก็หลอนนะ"?

Pick the logline with the biggest payoff. Do not pick the safest one, the most familiar urban legend, or the one that is easiest to draw.

Good when: the rejected loglines are clearly weaker, and you can say in one sentence why the winner hurts more.

### 5. Build the story (standalone) or the bible (series)

For a standalone Short, follow `references/story-engine.md`. The short version:
- **Frame 0 is the hook.** The first frame already has the story image. No black title card, no logo, no fade-in from black.
- Escalate in three rises, then hit **at least one jump-scare** with a sound hit on the same frame.
- End on a **gut-punch twist** that makes planted clues change meaning.
- Close with a **comment-bait question** on screen (and in the description).
- Self-check: "Would a Thai viewer say พีค?" If the answer is only "บรรยากาศดี", start over.

For a series, write the **arc bible first**, then the episodes. Follow `references/series-engine.md`. The short version:
- Every episode stands alone, hooks in frame 0, has its own scare, and ends on a cliffhanger.
- Clues planted in early episodes pay off in the finale twist.
- Voices and title-card style stay consistent.
- The finale gets a pinned comment that points back to a detail in EP.1.
- Write per-episode metadata that does not spoil later episodes.

Good when: you can tell the ending to a friend and they wince, then immediately want to rewatch the opening.

### 6. Plug in a style pack (defaults only)

Style packs do not replace the loop. They plug default numbers and a look description into the direction brief you already started. On a first-time build, the pack itself was chosen in setup:

- `references/style-2d-thai-ghost.md` — puppet-style 2D Thai ghost cartoon
- `references/style-pixel-8bit.md` — pixel art in the 8bitEngineering / 8bitScience craft bar, adapted for horror
- `references/style-lowpoly-pov.md` — low-poly 3D first-person POV
- `references/style-manga-bw.md` — black-and-white manga or comic panels with slow camera moves
- `references/style-stick3d.md` — 2.5D bean stickman characters in an outlined 3D world, word-cued camera (KJ's stick3d)

**AI image plus motion** is a setup path, not a fifth pack file. If the user picked it, still write the same kind of defaults (how stills are sourced, how motion is done, how type sits on the picture) before you shoot.

One look for the whole film or series. Copy the pack's defaults into the brief, then keep running the same improvement loop. If you invent another style, write the same kind of defaults first.

Good when: any still frame is recognisably from the same film, and the numbers in the brief are visible in that still.

### 7. Beats, not a rigid storyboard

Write a beat list: a hook, two or three rises, the scare, the twist, the comment question. For each beat, note the feeling, what must be true on screen, and what the sound is doing. Then invent shots that serve those beats.

Hold shots long enough to read a face and hear a line. Average hold is about **3.5 seconds or more**, unless the direction brief set a higher floor. Normal speaking pace. Do not cut on every clause.

Good when: the beat list already feels like a short film, even with no pictures.

### 8. Voice, captions and sound

See `references/audio-and-voices.md`. The short version:
- Use the **voice source and cast locked in setup**. Do not switch vendor mid-film.
- Dialogue and narration at a natural speaking pace, not a drawn-out "ghost voice" unless a character has earned it.
- Burned-in captions, readable at phone size, cleared before the next line.
- SFX clearly quieter than the voice. Only the scare hit punches, and even that stays under the voice peak.
- Target about **−16 LUFS**, true peak at or below **−1 dBTP**.
- Watch for TTS end-burst (a zip or spike at the end of a take) and head-pop (a thump at the start). Remove them.
- A specific TTS vendor or voice list is an example, not a requirement. If you do use Gemini TTS, a proven casting is narrator **Enceladus**, with other named voices held consistent across a series.

Put these targets in the direction brief and judge the mix against them in every loop. Never write API keys or other secrets into the brief or the job folder.

Good when: you can follow the story with the picture off, and the scare still hits with the picture on.

### 9. Metadata and engagement

See `references/metadata.md` and `references/engagement.md`. Write the title, description, tags, and (for a series) the playlist name and a suggested pinned comment on the finale. No spoilers. The description ends on the same comment-bait question that is on screen. Prefer questions that split the audience or send people back to a planted detail. If the brief is format (E) rather than a Short, say so in the metadata and do not upload it as a Short.

Posting targets in setup are only a destination list. **Never post, upload or schedule without the user's yes on that film.**

Good when: a new viewer can click from the title, and a returning viewer is not told the ending.

### 10. Improvement loop (render, critique, raise, repeat)

This is the second half of the core loop, and it is not optional. After a still pass, a rough cut, or a "final" render, follow `references/direction-and-quality-loop.md`. In a 5-agent team, QA owns this pass and rejects each fault to the lane that owns it; see `references/five-agent-team.md`.

1. Inspect against the written brief (stills, contact sheet, frame-step, headphones).
2. Fill the critique scorecard and score it honestly.
3. List concrete fixes, each tied to a shot and to a number.
4. **Raise the skill level** if anything is below the bar: increase a craft parameter (more mesh, more in-betweens, another shading layer, stronger key light, longer holds, a cleaner mix). Do not only reword the prompt.
5. Write the new numbers into the brief. Re-render. Repeat until the scorecard passes and no hard fail remains.

Story and picture review still happen, one concern at a time:

| Pass | Look for | Example direction |
|---|---|---|
| Hook | Is the story already on screen at 0.0 s? | "Open on the father's hand already covering her eyes. Remove the fade-in and the title card on black." |
| Peak | Is there a scare with a synced sound hit? | "The face appears, but the crash lands three frames later. Put the โครม on the same frame as the cut." |
| Twist | Does the ending change the meaning of earlier clues? | "Show the cold hand and the faint monitor beep earlier, or the ICU reveal feels invented." |
| พีค | Would a Thai viewer say พีค, or only 'ก็หลอน'? | "The mirror twin is a twist they saw coming. Replace it with an ending that reinterprets the call." |
| Craft | Do the brief's numbers show in the frame? | "The hands are a 200-tri mitt. Rebuild at 1,200 tris. Add a contact shadow and one more shading tone." |
| Pace | Are holds long enough? Is speech rushed? | "Hold her face 1 s longer after the line. Raise the average hold to 3.8 s." |
| Look | Does every frame match the brief and the pack? | "The scare shot is a realistic face in a puppet film. Redraw it at the same line weight and tone count." |
| Audio | Are SFX under the voice? Any burst, pop, or clip? | "The rain is almost as loud as the narrator. Drop SFX 6 to 8 dB. Cut the zip at the end of line 4." |
| Captions | Readable, timed, not covering the face? | "Move the caption below her eyes. Hold it until the line finishes." |
| Meta | Title or description spoiling the twist? | "Delete 'พ่อตายแล้ว' from the description. Ask the question instead." |
| Series | Does this episode stand alone and cliffhang? Are voices consistent? | "End on the engraved ring, not on a fade. Keep the mother's voice the same as EP.1." |

Fix one pass at a time, then re-watch. Do not stack ten changes at once. Do not call the film finished after a single soft draft.

### 11. Quality bar and score

Score the **story and film** honestly out of 10, one point per line, in addition to the craft scorecard. Half points are allowed. In a 5-agent team, QA's pass line is **9/10** or above; see `references/five-agent-team.md`.

1. **Hook:** the story image is already there at 0.0 s. No black title card.
2. **Escalate and scare:** the film rises, then a jump-scare hits with a synced sound.
3. **Gut-punch twist:** the ending recontextualises clues that were actually planted.
4. **Comment bait:** a question that makes people argue, on screen and in the description.
5. **พีค test:** a Thai viewer would say พีค, not just "บรรยากาศดี".
6. **Direction loop:** a brief with numbers existed before production; below-bar passes raised craft numbers, not just wording; the critique scorecard passes. On a first-time build, setup was locked first.
7. **Pacing:** holds meet the brief (default 3.5 s or more), speech is natural, and the runtime matches the locked brief (45-59 s for a Short, or the longer range if one was locked).
8. **Sound:** SFX under the voice, scare hit punches but stays under the voice peak, about −16 LUFS, true peak ≤ −1 dBTP, no TTS burst or head-pop.
9. **Captions:** burned in, readable at phone size, not covering the thing we must see.
10. **Metadata and series craft:** no spoilers; if it is a series, voices and cards are consistent, each episode cliffhangs, and the finale points back to EP.1.

**Hard caps** (the total cannot go above this, whatever else is good):
- No direction brief, or a brief with adjectives instead of craft numbers: **6**
- Opens on a black title card, or the hook arrives after 2 s: **6**
- No real peak (slow creep only, or a scare with no synced hit): **5**
- Predictable twist that does not recontextualise planted clues: **6**
- A Short shorter than 45 s or longer than 59 s, or a film whose runtime misses its locked brief: **6**
- A first-time build that went to full production without a setup pick (team, style, render tool, voice) or without a layout pick: **6**
- Looks like a rough procedural, greybox, or code-drawn demo, or sits below the written bar: **5**
- A below-bar pass was "fixed" only by rewording the prompt: **6**
- SFX as loud as the voice, clipping, or obvious TTS bursts: **6**
- Title or description spoils the twist: **6**
- A series episode that cannot stand alone, or ends with no cliffhanger: **6**
- Posted, uploaded or scheduled without the user's yes on that film: **6**

Calibration: *สายจากเบอร์ตัวเอง* was rejected by its owner as **เฉย ๆ, ไม่ค่อยพีค** — a slow creep, no peak, and a predictable mirror twin. That is a 5 or below on the story. A technically moving film with flat lighting, mixed resolutions, or a demo look also fails, even if the twist is good. *ห้ามลืมตา* was approved and posted: a hook in the first second, a crash-synced scare, and a twist that turns "the ghost mother" into the real mother at an ICU bedside. Aim for that kind of payoff, and for craft that would survive a still-frame inspection against the brief. The first five-agent run of *ห้ามกดกริ่ง* is the calibration for skipped setup: a lane chose the method on its own, and the user rejected that method. Setup exists so that does not happen again.

## Common failure modes

- **Skipped the setup wizard.** A first film went straight to production. A lane chose the render tool or the style on its own (for example stills animated in Python) and the user rejected the method. Show the style frames, name the tools, and wait.
- **Skipped the layout picker.** A first film or a new series went straight to a finished episode in a typography layout the user never saw. Layout is now a step inside setup: show 3-4 mocks and wait.
- **Letterbox by habit.** Reusing the old 16:9-in-9:16 ghost-2d chrome without offering full-bleed captions, when the user now leans toward native vertical stories.
- **No direction brief.** Production starts with a vibe. "Better" then means new adjectives, and the film never gets a higher mesh, a tighter grid, or a cleaner mix.
- **Rewording instead of raising the skill level.** The second pass says "more detailed, more scary" and looks the same in a still. If it was below the bar, a number in the brief must go up.
- **Flat story.** Mood and a familiar scare, but no peak. This is how *สายจากเบอร์ตัวเอง* failed: phone rings from her own number, a bathroom creep, a second self in the mirror. The viewer sees the ending coming and never says พีค.
- **Twist with no plants.** A last-second reveal that was not prepared. The ending should make earlier details change meaning on a rewatch.
- **Black title card.** The first thing the viewer sees is typography on black. Open on the story.
- **Rigid storyboard too early.** Locking every shot and timecode before the story is sharp produces a film that is tidy and dull. Lock the facts and the bar; invent the shots.
- **Rushed speech, twitchy cuts.** Lines stacked edge to edge, shots under two seconds. Hold, and speak like a person.
- **SFX in front of the voice.** Rain, drones, or a scare hit that buries the line. The voice is the lead; the hit punches, then gets out of the way.
- **TTS artefacts left in.** A zip at the end of a take, or a pop at the head, reads as amateur immediately.
- **Style drift.** A photoreal scare in a puppet film, or mixed pixel sizes in an 8-bit film. One brief, one set of numbers.
- **Spoiler metadata.** "พ่อตายแล้ว" or "แม่เป็นคนวางซอง" in the title or description. Ask a question instead.
- **"ติดตามตอนต่อไป".** In a series, tease the next episode with a card like "ต่อ EP.3 — ผมหนึ่งปอย", not that phrase. A standalone Short never teases a sequel.
- **Stacked changes, or one-and-done.** Ten review notes at once make the result worse. One pass at a time, and enough loops to actually pass.
- **Posted without a yes.** Setup named a channel, or an earlier episode was posted there, so the film went up. Deliver it, then wait.

## Output format

When you direct a standalone Short or a longer vertical story, deliver in this order: the locked setup block and, on a first-time build, the style frames, typography mocks and the user's picks; the filled direction brief (feel, bar, numbers, good vs below bar, locked layout, length, render tool and voice); five-plus loglines with the winner and why; beat list (not a locked storyboard); style-pack choice and any number changes; voice and mix notes; metadata; each improvement-loop scorecard with the numbers you raised (or, in team mode, the QA reports); final story score with the rubric lines and the caps that applied. Do not post unless the user has said yes.

When you direct a series, deliver one setup and one direction brief for the series look, the layout pick (first-time only), the arc bible first (see `references/series-engine.md`), then the same package per episode, plus a playlist name and a suggested pinned comment on the finale.
