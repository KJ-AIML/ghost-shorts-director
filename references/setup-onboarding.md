# Setup / onboarding

On a **first-time build** (a new series, a new channel look, the first film in a new format, or the first film with this skill), run this wizard **first**, before the direction brief and before any production.

Ask the user, and **wait for each answer**. Do not skip a question because a default feels obvious. Do not let a lane, a subagent, or a "helpful" default pick a style, a render tool, a voice source, or a layout on its own.

This file is direction only. It names concrete options so the user can choose. It does not tell you how to implement them, and it does not contain code.

If setup is already locked for this series, reuse it and skip the wizard. If the user wants a remake or a new look, reopen the questions that changed (usually style, render tool, and image source) and keep the rest. If they name some answers in words, still show the mocks and confirm the blanks.

The typography and length step uses `references/layout-picker.md` and format **(E)** in `references/engagement.md`. If the user chooses a 5-agent team, also read `references/five-agent-team.md` once setup is locked.

## How to run it

Ask **one cluster at a time**, wait, write the answer down, then ask the next. Do not dump every question as a wall of text and keep working. Show the visual mocks this file asks for; a description of a style is not a substitute for a frame.

Suggested order:

1. Team mode
2. Style (one mock frame per pack)
3. Render tool
4. Voice source, and a voice cast per character
5. Image source
6. Layout and length
7. Budget and usage mode
8. Posting targets

Then paste the answers into a **Setup** block at the top of the direction brief (see the template in `references/direction-and-quality-loop.md`). Only then write the rest of the brief and start the film.

Good when: the user has seen the style frames, has answered every cluster, and those picks are written at the top of the brief.

## 1. Team mode

Ask how this film should be staffed:

- **Solo.** One model or chat runs the whole workflow in `SKILL.md`.
- **A 5-agent team.** Five specialist lanes (Research, Script, Edit, Audio, QA) with an orchestrator who only throws a topic and approves picks. Follow `references/five-agent-team.md`.
- **Custom lanes.** The user names how many lanes and who plays them. Write that down and still keep an orchestrator, a written brief, and a real QA pass.

Wait for a pick. If they are unsure, recommend solo for a first experiment, and the 5-agent team when they want to throw in a topic and receive a finished cut.

## 2. Style

Show **one mock frame per style pack**, all of the **same story moment** (the same characters, the same hook, the same sample line). These are quick mocks, not a quality-bar final. Spend minutes, not a production cycle.

Label each frame with the pack name, a natural render tool, a short quality note, and a rough time estimate for one 45-59 second Short. The times below are starting estimates and **do not include** QA reject loops.

| Pack | Natural tool | Quality note | Rough time |
|---|---|---|---|
| **Low-poly 3D** | Three.js, or another real-time 3D tool | Strong atmosphere and presence. Hands and faces look toy-like if the mesh budget is low. | 1.5–2 days |
| **Pixel art (8-bit craft)** | Remotion, with generated or drawn sprites locked to one grid | Closest to the 8bitEngineering / 8bitScience craft bar when the grid, outline and palette stay locked. | 5–8 hours |
| **2D Thai ghost cartoon** | Remotion or HTML/canvas, puppets or drawn art | Clean when line weight and tone count stay consistent. Looks flat if the characters do not act. | 1.5–2 days |
| **Manga / comic, black and white** | Remotion, as inked panels with slow camera moves | Reads like a printed ghost comic when the ink and screentone are sharp. | 4–6 hours |
| **stick3d (2.5D bean stickman)** | KJ's stick3d repo: Blender EEVEE world + code-drawn cast + word-cued camera | Very lively: the camera never rests and faces never drift. Looks cute, so horror needs dark light presets and staged holds. | Not measured yet; a 360x640 draft renders in minutes |
| **AI image plus motion** | Remotion for stills and typography, or an AI video model (Veo or Google Flow) for some shots | Often the most filmic stills. Motion can look soft, or like a slideshow, if the tool only pushes in on a still. | 3–5 hours |

The first five packs (including stick3d) have defaults in `references/style-*.md`. **AI image plus motion** is a production path, not a pack file: still write the same kind of craft numbers (how stills are sourced, how motion is done, how type sits on the picture) before you shoot.

A custom look is allowed if the user names it. Write its numbers the same way.

Then **stop and wait** for a pick.

## 3. Render tool

Ask which tool will make the pictures. Name the options; do not silently pick one that is "close enough."

- **Remotion** — typography, panel timing, pixel grids, 2D puppets, and stills cut to voice.
- **HTML / canvas** — drawn or programmatic 2D, including SVG puppets in a page or a canvas.
- **Three.js** — low-poly or other real-time 3D, especially first-person POV.
- **An AI video model** — Veo, Google Flow, or another named model, for shots that should be generated as motion, not as stills.
- **The user's own tool** — they name it. Write that name into the brief.

Guidance, not a hidden default:

- Low-poly 3D usually wants **Three.js** (or a similar 3D tool).
- Pixel art and manga panels usually want **Remotion**, so type, grid and camera moves stay exact.
- 2D Thai ghost cartoons usually want **Remotion** or **HTML/canvas**.
- AI image plus motion can use **Remotion** on generated stills, or **Veo / Google Flow** for selected shots. Say which shots are which.
- A hybrid is allowed only if the user approves it (for example Flow for the scare, Remotion for captions and the rest).

If the style already points at a natural tool, still **name that tool and wait**. Never let a lane choose the method in the background.

## 4. Voice source

Ask where the voices will come from:

- **Gemini TTS through a Google AI Studio API key**
- **A CLI proxy for Gemini** (same models, a different way to call them)
- **ElevenLabs**
- **Another TTS**, which the user names
- **The user's own recording**

Then do **voice casting per character**: one voice per role, kept for the whole film or series. Write a short table (role → voice name or "user recording", plus one line of direction). See `references/audio-and-voices.md`. If the source is Gemini TTS, a proven starting point is narrator **Enceladus**, with other named voices held consistent; that table is an example, not a requirement.

Authentic local or elder voices build attachment. A generic "ghost narrator" will not.

**Do not write API keys, tokens, account emails or passwords into the brief, the job folder, or any other file.** Note only the *source* and the *cast*. The user keeps the credentials.

Loudness targets stay as in the skill: about **−16 LUFS**, true peak at or below **−1 dBTP**, SFX under the voice.

## 5. Image source

Ask how still artwork is made, when the film needs it:

- **Gemini / Nano Banana** (or the current Gemini image model)
- **Another image model**, which the user names
- **None** — the artwork is drawn in the render tool itself (SVG, a pixel canvas, 3D meshes, code-drawn sprites)

"None" is a real option, not a fallback. It usually takes longer. Wait for the pick.

## 6. Layout and length

Run the picker in `references/layout-picker.md`. Show 3-4 typography mocks of the **same hook still**, plus format **(E)** a long vertical episode of 8-16 minutes when the story needs room or the goal is comments and saves.

Default typography options: **(A)** full-bleed captions, **(B)** 16:9 letterbox, **(C)** comic stack, **(D)** POV with minimal text. The current lean, when they have not chosen, is **(A)**, and **(A) + (E)** when the story needs room. A 45-59 second Short is still right when the idea is already a sting.

Stop and wait. Write the layout letter and the locked length into the setup block and the brief.

## 7. Budget and usage mode

Ask which mode this job should run in:

- **Lean.** Fewer loops, cheaper calls, a shorter setup. The film must still pass the written quality bar. Do not lower craft numbers to save time.
- **Max quality.** As many improvement or QA loops as it takes, higher craft numbers when a pass is below the bar, slower and more expensive.

If they set a spend cap or a deadline, write that down next to the mode. Wait for a pick.

## 8. Posting targets

Ask where a finished film might go: YouTube Shorts, Facebook Reels, both, a long vertical upload (not a Short), or nowhere yet. Write the channel or page names only if the user gives them.

**Never post, upload, or schedule without the user's yes on that film.** Naming a target in setup is not permission. A saved habit from an earlier episode is not permission either. Deliver the cut, then wait.

## Setup block (paste at the top of the direction brief)

```text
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
```

Keep this block with the brief for the whole job. In a 5-agent team, copy it into the job `BRIEF.md` so every lane sees the same picks.

## Lesson learned

The first five-agent run of *ห้ามกดกริ่ง* skipped this step. A lane chose its own method — still images, animated in Python — without asking. The user rejected that method: this skill is tool-agnostic, but the tool is a **human pick**, not a silent default. The film also went to a typography layout and a 2D look the user had not been shown as options.

Setup exists so that does not happen again. If you catch a lane choosing a tool, a style, a voice, or a layout on its own, stop, show the choices, and wait.

## If the user does not finish

Do not start production, and do not fill blanks "for now." Remind them which answers are still open. You may recommend a lean default for a single blank (for example typography **A**, or solo team mode), but you still wait for a yes.
