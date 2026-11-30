# Starter prompts

Each prompt is direction only. Paste it with the `ghost-shorts-director` skill, or paste `SKILL.md`, `references/setup-onboarding.md`, `references/direction-and-quality-loop.md`, `references/layout-picker.md`, `references/engagement.md`, and (if you want a team) `references/five-agent-team.md` at the top of a new chat, plus a style pack once one is chosen.

On a **first-time build**, start with the setup-first prompt below. Do not write the full brief or start production until every setup pick is locked. The four style-pack starters are for after setup is locked, or for a remake in a named look. All of them: invent five-plus loglines and keep the biggest payoff, then produce the film and run the improvement loop. Do not issue a rigid shot-by-shot storyboard. When a pass is below the bar, raise a craft number and re-render; do not only reword. Never post unless the user says yes.

The current lean, if you have not chosen a layout: **(A) full-bleed vertical with on-screen story text**. Offer (B) 16:9 letterbox, (C) comic stack and (D) POV minimal text as well, and format **(E)** a long vertical episode of 8-16 minutes (usually with A) when the story needs room or the goal is Facebook / Reels engagement. Prefer a comment-bait question, a rewatch hook, and a length you can defend (a 45-59 s Short, a Shorts series, or E).

---

## 0. Setup first (first-time build, any style, solo or team)

Use this when the film, the series look, or the tools are not locked yet. The model must stop after each cluster and wait.

```text
Use the ghost-shorts-director skill if you have it.

This is a first-time build. Run the setup wizard in
references/setup-onboarding.md FIRST, before any direction brief and
before any production. Ask me, and WAIT for each answer:

1. Team mode: a solo agent, a 5-agent team (references/five-agent-team.md),
   or a custom number of lanes I will name.
2. Style: show ONE mock frame per style pack of the SAME story moment —
   low-poly 3D, pixel 8-bit, 2D Thai ghost cartoon, manga black-and-white,
   and AI image plus motion. Label each frame with a natural render tool,
   a short quality note, and a rough time estimate. Then wait for my pick.
3. Render tool: Remotion, HTML/canvas, Three.js, an AI video model (Veo
   or Google Flow), or a tool I name. Guide me on which tool fits the
   style I picked. Do not let a lane choose the tool silently.
4. Voice source: Gemini TTS through a Google AI Studio API key, a CLI
   proxy for Gemini, ElevenLabs, another TTS I name, or my own recording.
   Then propose a voice cast per character and wait. Do not write API keys
   or other secrets into any file.
5. Image source: Gemini / Nano Banana, another model I name, or none
   (artwork drawn in the render tool).
6. Layout and length: show 3-4 typography mocks of the same hook still
   (references/layout-picker.md): (A) full-bleed captions, (B) 16:9
   letterbox, (C) comic stack, (D) POV minimal text, plus format (E)
   a long vertical episode of 8-16 minutes. Lean is (A), or (A)+(E) if
   the story needs room. Wait for my pick.
7. Budget: lean, or max quality.
8. Posting targets. Never post, upload or schedule unless I say yes to
   this film.

Then write my picks into a Setup block at the top of the direction brief
(feel, quality bar, concrete craft numbers) and only then invent at least
five original Thai ghost loglines. Pick the biggest พีค payoff. Do not
reuse ห้ามลืมตา, ห้ามเก็บซองแดง, สายจากเบอร์ตัวเอง, or ห้ามกดกริ่ง.
Frame 0 is the hook. Escalate, scare, twist, end on a comment-bait
question. Leave shot order, camera and exact card wording free.
If I chose the 5-agent team, you are the orchestrator: throw the topic,
run Research, Script, Audio, Edit, QA, and route rejects until QA
passes at 9/10 or above. If I chose solo, run the improvement loop
yourself until the scorecard passes. If a pass is below the bar, raise
a craft number and re-render.
Deliver: setup picks and mocks, direction brief, loglines, beat list,
film, scorecards or QA reports, metadata, final score. Do not post.
```

---

## 1. 2D Thai ghost cartoon (standalone Short)

If setup is not locked yet, use starter 0 instead. If you paste this one on a first-time build, the model should still stop and run the wizard first.

```text
Use the ghost-shorts-director skill if you have it.

If setup is not locked, stop and run references/setup-onboarding.md first.
Otherwise start with the Direction & Quality Loop. Write a direction brief
BEFORE any picture: feel and references, quality bar, and concrete craft
numbers. Copy the defaults from references/style-2d-thai-ghost.md
(puppet-style 2D, dark-night Thai settings, 3-4 shading tones, 30 fps,
holds 3.5 s or more, about −16 LUFS and true peak ≤ −1 dBTP) and adjust.

This is a first-time build. After the draft brief, show me 3-4 quick typography
mocks of the same hook still (references/layout-picker.md): (A) full-bleed 9:16
with burned-in captions over the art, (B) a 16:9 scene letterboxed in a
vertical frame with a title on top and a caption/subscribe bar below, (C) a
comic-panel stack, (D) POV full-screen with minimal text. Also offer format
(E): a long vertical episode of 8-16 minutes, usually with (A), including a
series chip and speaker tags on the mock. Label safe zones, font, title,
episode tag and CTA on each mock. The current lean is (A), or (A)+(E) if the
story needs room. STOP and wait for my pick. Then lock the layout and length
into the brief.

Invent at least five original Thai ghost loglines and pick the one with the
biggest gut-punch twist (a rewatch must change the opening). Do not reuse
ห้ามลืมตา, ห้ามเก็บซองแดง, or สายจากเบอร์ตัวเอง. Frame 0 is the hook, no black
title card. Escalate, then a jump-scare with a synced sound hit. End on a
comment-bait question on screen and in the description.

Format unless I change it after the picker: a 45-59 s YouTube Short, 9:16,
1080×1920, 30 fps, burned-in Thai captions. If I pick (E), lock 8-16 minutes
and do not upload it as a Short.
Leave shot order, camera and exact card wording free.
Run the improvement loop until the critique scorecard passes. If you are
below the bar, raise a craft number (more puppet poses, another shading
tone, a stronger key, longer holds, a cleaner mix) and re-render.
Deliver: direction brief, mocks and pick, loglines, beat list, film,
scorecard, metadata, final score.
```

---

## 2. Pixel art (8bitEngineering / 8bitScience craft, horror)

If setup is not locked yet, use starter 0 instead.

```text
Use the ghost-shorts-director skill if you have it.

If setup is not locked, stop and run references/setup-onboarding.md first.
Otherwise start with the Direction & Quality Loop. Write a direction brief BEFORE any
picture, copying defaults from references/style-pixel-8bit.md: one 270×480
grid nearest-neighbour ×4 to 1080×1920, 1-pixel outlines, 2-4 shading tones
plus dither, in-scene pixel-font labels, planned cutaways, 30 fps smooth
motion, hits synced to the frame. A rough procedural or code-drawn demo is
below the bar. Describe 8-bit craft, do not copy shots from any channel.

First-time build: show 3-4 typography/layout mocks of the same hook
(A full-bleed captions, B 16:9 letterbox, C comic stack, D POV minimal),
with safe zones, font, title, episode tag and CTA labelled. Lean is (A).
STOP and wait for my pick, then lock it.

Invent five-plus original Thai ghost loglines; pick the biggest พีค payoff.
Do not reuse ห้ามลืมตา, ห้ามเก็บซองแดง, or a mirror-double phone story.
45-59 s Short, 9:16, unless I pick format (E) 8-16 min or a 6-episode
series (if series, write the bible first). Leave shots and camera free.
Loop: score, raise grid/sprite/shading/mix numbers if below the bar,
re-render until it passes. Deliver the usual package, including metadata
with a comment-bait question and a rewatch hook.
```

---

## 3. Low-poly 3D first-person POV

If setup is not locked yet, use starter 0 instead.

```text
Use the ghost-shorts-director skill if you have it.

If setup is not locked, stop and run references/setup-onboarding.md first.
Otherwise start with the Direction & Quality Loop. Write a direction brief BEFORE any
picture, copying defaults from references/style-lowpoly-pov.md: first-person
only, breathing bob, hands and a phone or flashlight in frame, mesh floors
(hands 1,200-3,000 tris, bevelled hero props), 128-512 px textures, one
practical light in a dark Thai night location (lift, last bus, corridor).
Greybox and photoreal face-paste are below the bar.

First-time build: show 3-4 typography/layout mocks of the same POV hook.
(D) minimal text is a natural fit for POV, but still offer (A) full-bleed
captions, (B) letterbox and (C) comic stack. Label safe zones, title, tag
and CTA. STOP and wait for my pick.

Invent five-plus original loglines in the feeling of "you are the last
person in this Thai place at night." Pick the biggest payoff, with a scare
that enters the field of view or a reflection, and a twist that reinterprets
the first seconds. Do not remake ลิฟต์ตัวสุดท้าย or รถเมล์เที่ยวสุดท้าย beat
for beat. 45-59 s Short unless I pick format (E), 8-16 min.
Leave shots and camera free (but stay in first person).
Loop until it passes; if it looks toy-like, raise the mesh and lighting
numbers, do not only reword. Deliver the usual package plus a comment
question people can argue about.
```

---

## 4. Black-and-white manga / comic panels

If setup is not locked yet, use starter 0 instead.

```text
Use the ghost-shorts-director skill if you have it.

If setup is not locked, stop and run references/setup-onboarding.md first.
Otherwise start with the Direction & Quality Loop. Write a direction brief BEFORE any
picture, copying defaults from references/style-manga-bw.md: inked still
panels, heavy blacks, 2+ screentone densities, silhouette lines 3-5 px at
1080 width, slow camera drifts and punch-ins, almost no colour, Thai faces
and places. Filtered photographs and messy anatomy are below the bar.

First-time build: show 3-4 typography/layout mocks of the same hook panel.
(C) comic-panel stack is a natural fit, but still offer (A) full-bleed
single-panel with captions over the art, (B) letterbox and (D) minimal text.
Label safe zones, font, title, episode tag and CTA. Lean is (A) if I want
Reels-native engagement, (C) if I want a page. STOP and wait for my pick.

Invent five-plus original Thai ghost loglines; pick the biggest พีค twist
and plant a frame-0 clue worth a rewatch. 45-59 s Short unless I pick
format (E), 8-16 min, or a 6-episode series (bible first if so).
Leave panel count, camera moves and exact wording free.
Loop until it passes; if the line work is weak, raise line weight and
tone-count numbers and redraw, do not only reword. Deliver the usual
package, with the comment question on the last panel and in the description.
```
