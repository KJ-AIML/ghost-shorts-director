# ghost-shorts-director

An agent skill that teaches an AI model to **direct** short-form Thai ghost and horror videos for YouTube Shorts and Facebook Reels: a standalone Short, a multi-episode Shorts series, or a long vertical episode (8-16 minutes), all 9:16.

The main thing it teaches is a style-agnostic **Direction & Quality Loop**. Before any production, the model writes a direction brief: the intended feel and references, a quality bar, and **concrete craft numbers** (mesh budget, pixel grid, line weight, shading layers, frame rate, shot holds, palette, loudness). After every draft or render, it scores the result against that brief, lists fixes, **raises those numbers**, and re-renders until the film passes. Style packs only plug in their default numbers. If the loop is solid, every style comes out good.

On a first-time build (a new series or channel look), the model runs a **setup wizard first**, before the direction brief: team mode (solo, a 5-agent team, or custom lanes), **one mock frame per style pack**, a render tool, a voice source and a voice cast, an image source, typography and length, budget, and posting targets. It asks, shows the frames, and waits for each pick. The typography step is still the **layout picker**: (A) full-bleed 9:16 with captions over the art, (B) a 16:9 scene letterboxed in a vertical frame with a title on top and a subscribe / caption bar below (the earlier ghost-2d look), (C) a comic-panel stack, and (D) POV full-screen with minimal text. Format **(E)** is a long vertical episode of 8-16 minutes, usually paired with (A). The current lean, when you have not chosen, is **(A)**, and **(A) + (E)** when the story needs room and the goal is comments and saves, plus **engagement** rules for comment-bait, rewatch hooks, length versus retention, and pinned comments. A 45-59 second Short still works when the payoff is sharp. A lane must never pick the tool or the style on its own.

Around that loop, the skill is **direction knowledge only**: how to invent a story that feels พีค, what to lock, what to leave free, how to judge a hook, a jump-scare, a twist, the sound, and the metadata. There is no code, no scene graph, and no implementation recipe in this repo. It stays tool-agnostic, but it names concrete options so you can choose: Remotion, HTML/canvas, Three.js, an AI video model such as Veo or Google Flow, or your own tool; Gemini TTS, a CLI proxy, ElevenLabs, another TTS, or your own recording.

It was written after real productions of this kind. A first standalone, *สายจากเบอร์ตัวเอง*, was rejected as flat: a slow creep, no peak, a predictable mirror twist. The next one, *ห้ามลืมตา*, was approved and posted: a hook in the first second, a crash-synced scare, and a twist that reinterprets everything you just watched. A six-episode series, *ห้ามเก็บซองแดง*, used a bible, per-episode cliffhangers, planted clues, and a finale that sends people back to EP.1. The skill is the distilled list of what separated those results, plus the direction loop that should sit in front of every style.

The directing rule is simple:

- **Lock** the setup (team, style, render tool, voice, layout, length), the facts, the quality bar, and the craft numbers.
- **Leave free** the shot order, the camera, the card copy, and the exact hooks.
- Do not issue a rigid shot-by-shot storyboard.
- Do not let a lane silently pick the tool or the style.
- When a pass is below the bar, **raise a craft number and re-render**. Do not only reword the prompt.
- Never post without a yes on that film.

## What is inside

```
SKILL.md                              The skill: setup first, then direction loop, story, styles, rubric
references/
  setup-onboarding.md                 FIRST on a first-time build: team, style frames, tools, voice, layout
  five-agent-team.md                  Optional 5-agent team (Research, Script, Audio, Edit, QA)
  direction-and-quality-loop.md       THE CORE: direction-brief template, raise-the-skill-level, scorecard
  layout-picker.md                    Typography/layout mocks (a step inside setup), then stop
  engagement.md                       Comment-bait, rewatch hooks, length vs retention, pinned comments
  story-engine.md                     Standalone Short: brainstorm, hook, scare, twist, พีค test
  series-engine.md                    Multi-episode bible, cliffhangers, planted clues, finale
  audio-and-voices.md                 Pace, captions, SFX under voice, loudness, TTS artefacts
  metadata.md                         YouTube Shorts and Facebook Reels titles, tags, playlists
  style-2d-thai-ghost.md              Style pack: puppet-style 2D Thai ghost cartoon
  style-pixel-8bit.md                 Style pack: 8bitEngineering / 8bitScience pixel art, for horror
  style-lowpoly-pov.md                Style pack: low-poly 3D first-person POV
  style-manga-bw.md                   Style pack: black-and-white manga or comic panels
  style-stick3d.md                    Style pack: 2.5D bean stickman in a 3D world (stick3d)
examples/
  dont-open-your-eyes-prompt.md       Worked prompt: ห้ามลืมตา (standalone)
  red-envelope-series-bible.md        Worked series bible (summary) and a bible-writing prompt
  starter-prompts.md                  Setup-first starter, plus one starter per style pack
LICENSE                               MIT
```

## The workflow in one glance

1. **Setup / onboarding** on a first-time build (team mode, one mock frame per style, render tool, voice and image source, layout and length including format E, budget, posting targets — then stop for each pick)  2. **Direction brief** (setup block at the top, then feel, references, quality bar, concrete craft numbers)  3. Film brief, including length and engagement goal  4. At least five loglines, pick the biggest payoff  5. Story engine or series bible  6. Plug in one style pack's default numbers  7. Beats, not a rigid storyboard  8. Voice, captions and sound  9. Metadata and engagement (comment-bait, rewatch hook, pinned comment)  10. **Improvement loop:** render, score, raise the craft numbers, re-render until it passes (in a 5-agent team: Research, Script, Audio, Edit, then QA until 9/10)  11. Quality bar with a score out of 10 and hard caps.

## Style packs

Pick one. Each pack only supplies defaults for the same Direction & Quality Loop:

1. **2D Thai ghost cartoon** — dark-night palette, Thai settings, puppet-style 2D characters, green underlight on scares. This is the look of *ห้ามลืมตา* and *ห้ามเก็บซองแดง*.
2. **Pixel art (8bitEngineering / 8bitScience craft)** — outlined, shaded sprites on one fine pixel grid, smooth motion around 30 fps, in-scene pixel-font labels, planned cutaways, audio synced to on-screen hits. Adapted for horror. A rough procedural or code-drawn demo is below the bar.
3. **Low-poly 3D first-person POV** — like being the last person in the lift (*ลิฟต์ตัวสุดท้าย*) or on the last bus (*รถเมล์เที่ยวสุดท้าย*): you see your hands, the corridor, the door, and whatever enters the frame.
4. **Black-and-white manga / comic** — inked panels, screentone, slow camera moves across still artwork, typography as part of the picture.

## Install

The skill is a folder with a `SKILL.md` that has `name` and `description` in its frontmatter. Copy the whole folder (keep `references/` and `examples/` next to `SKILL.md`).

**Claude Code**
```bash
# for all your projects
git clone https://github.com/KJ-AIML/ghost-shorts-director ~/.claude/skills/ghost-shorts-director
# or for one project
git clone https://github.com/KJ-AIML/ghost-shorts-director .claude/skills/ghost-shorts-director
```

**Codex**
```bash
git clone https://github.com/KJ-AIML/ghost-shorts-director ~/.codex/skills/ghost-shorts-director
# or inside a repository: .codex/skills/ghost-shorts-director
```
(Or put the folder wherever your Codex setup reads skills from, or reference `SKILL.md` from `AGENTS.md`.)

**Cursor**
```bash
git clone https://github.com/KJ-AIML/ghost-shorts-director .cursor/skills/ghost-shorts-director
```
If your Cursor version does not load skills from a folder, add a rule that says: "For Thai ghost Shorts, read and follow `ghost-shorts-director/SKILL.md`", or paste `SKILL.md` into a project rule.

**Gemini, GPT, Grok, or any other model or chat app:** paste `SKILL.md`, `references/setup-onboarding.md`, `references/direction-and-quality-loop.md`, `references/layout-picker.md` and `references/engagement.md` first (then, if you want a team, `references/five-agent-team.md`, plus the style pack and either `story-engine.md` or `series-engine.md`) at the start of the conversation, then paste a prompt from `examples/`.

Skill folder locations differ between tools and versions. If yours differs, check its documentation; the folder contents stay the same.

## Use it

Ask in plain words, for example:

> Use the ghost-shorts-director skill. This is a first-time build, so run the setup wizard first and wait for every pick: team mode (solo or a 5-agent team), one mock frame per style pack, render tool, voice source, image source, layout and length, budget, and posting targets. Then write the direction brief with those picks at the top, invent a new standalone Thai ghost Short, and run the improvement loop until it passes. Do not post unless I say yes.

Or, once setup is locked:

> Use the ghost-shorts-director skill. Setup is already locked. Write the direction brief first, then a 6-episode Shorts series bible, then a production prompt for EP.1. Lock facts, quality and craft numbers; leave shots and camera free. If a pass is below the bar, raise the numbers and re-render.

Or paste a prompt from `examples/`:
- `examples/starter-prompts.md`: start with the **setup-first** starter on a new film, or one starter per style pack once setup is locked
- `examples/dont-open-your-eyes-prompt.md`: the worked standalone, *ห้ามลืมตา*
- `examples/red-envelope-series-bible.md`: how to write a series bible, modelled on *ห้ามเก็บซองแดง*

## A/B test models with it

The goal is to find out which model directs the better Short from the **same** brief — including the same craft numbers.

1. Pick a starter from `examples/starter-prompts.md`, or the *ห้ามลืมตา* prompt if you want a known story. Do not edit it between models.
2. Run it in each model under the same conditions: same skill installed (or none, for a control), same prompt, no extra hints, one retry at most. Require a written direction brief before production.
3. Ask every model for the same deliverables: direction brief, loglines, beat list, the film, loop scorecards, metadata, and its own rubric score.
4. Score each result yourself with the rubric in `SKILL.md` and the craft scorecard in `references/direction-and-quality-loop.md`. Score blind if you can.
5. Record the scores per line, not just the total. The พีค line and the direction-loop line are the ones that matter most. Check whether a below-bar pass actually raised a number.
6. For a series, also check that EP.1 stands alone, cliffhangs, and does not spoil the finale in its metadata.
7. Optionally run each model both with the skill and without it, to measure how much the skill itself helps.

A simple score sheet:

| Line | Model A | Model B | Model C |
|---|---|---|---|
| Direction brief (numbers, bar) | | | |
| 1 Hook | | | |
| 2 Escalate and scare | | | |
| 3 Gut-punch twist | | | |
| 4 Comment bait | | | |
| 5 พีค test | | | |
| 6 Direction loop | | | |
| 7 Pacing | | | |
| 8 Sound | | | |
| 9 Captions | | | |
| 10 Metadata / series craft | | | |
| Caps applied | | | |
| **Total /10** | | | |

## Inspiration and credits

The pixel style pack describes a **craft bar** distilled from watching public short videos by **8bitEngineering** and **8bitScience** (and related 8-bit explainer channels). Thank you for the inspiration. This repository contains **no frames, clips, audio or other material** from their videos, only original written direction. It is not affiliated with or endorsed by them. If you are one of the creators and want a credit changed or removed, please open an issue.

The story, series, audio and metadata rules were distilled from original Thai ghost Shorts directed with this method, including *ห้ามลืมตา*, *ห้ามเก็บซองแดง*, and the rejected first attempt *สายจากเบอร์ตัวเอง*. The low-poly POV pack refers to the first-person feel of earlier original shorts such as *ลิฟต์ตัวสุดท้าย* and *รถเมล์เที่ยวสุดท้าย*. The five-agent team workflow is adapted from **time.thiti's "Meepo Editing System"** concept (specialist agents, with the human assigning and handing off work). Thank you for the idea. This repository contains an original write-up for this skill, not a quote or a copy of that post. The worked example in that file is the first team run of *ห้ามกดกริ่ง*.

## License

MIT. See [LICENSE](LICENSE).
