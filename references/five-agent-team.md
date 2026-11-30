# Five-agent team

Use this file when setup chose a **5-agent team**, or a custom set of lanes that still follows this shape. If setup chose solo, skip this file and run the workflow in `SKILL.md`.

The pattern is adapted from **time.thiti's "Meepo Editing System"** concept: several specialist agents, with the human only assigning work and handing it off. Thank you for the idea. What follows is an original write-up for this skill, not a quote or a copy of that post.

This skill stays tool-agnostic and contains no code. The team can run on any multi-agent host: separate bots, subagents under one main agent, or one agent playing the lanes in turn.

## The orchestrator

The **human**, or the **main agent the human talks to**, is the orchestrator.

The orchestrator throws a topic (and the locked setup) into the team, routes each handoff, approves the picks that still need a human (a style change, a posting yes), and delivers the finished film. They do not research, write the script, cut the picture, mix the sound, or write the QA report themselves, unless they are also playing a lane.

Lanes do not talk to each other. They message **only the orchestrator**. The orchestrator is the only one who forwards a file, a reject, or a timing change.

## The five lanes

The named roles, in the spirit of that concept, are Research, Script, Edit (the swordsman / shot-cut), Audio, and QA (the fault-finder).

### Lane 1 — Research

**Inputs.** The topic, the locked setup block, `references/story-engine.md` or `references/series-engine.md`, and `references/engagement.md`.

**Outputs.** A research note the script can use: three or more hook options, world facts, plants that could pay off, risks (familiar twists, stories this skill already used), and a recommended logline or a short shortlist. Say what not to reuse.

**Quality bar.** The recommended hook can be read in the first one or two seconds. The payoff could make a Thai viewer say พีค, not only "บรรยากาศดี". Facts are lockable. Rejected options are clearly weaker, with one sentence why.

**Never.** Write the script, invent a shot list, start production, recast a voice, message another lane, or post.

### Lane 2 — Script

**Inputs.** The research note, the locked setup, and `references/story-engine.md` or `references/series-engine.md`.

**Outputs.** Locked story facts; a beat list (not a rigid shot-by-shot storyboard); dialogue and narration; caption lines; the comment-bait question; a metadata draft with no spoilers; the plants and how they pay off. Start or fill the **direction brief**, with the setup block already at the top, and craft numbers from the chosen style pack.

**Quality bar.** Frame 0 is already the story. The film escalates, has a jump-scare, and ends on a gut-punch twist that reinterprets planted clues. A comment question sits on screen and in the description. The พีค self-check passes. Length matches the setup (45-59 s for a Short, or 8-16 min for format E).

**Never.** Record audio, render picture, change the locked setup, message another lane, or post.

### Lane 3 — Edit (swordsman / shot-cut)

**Inputs.** The script, the direction brief, the style pack, the locked render tool and image source, and **Audio's mix and timings**. Picture is cut to the voice, not the other way around.

**Outputs.** The cut (captions burned in, layout and safe zones from setup), short edit notes, and any stills or motion the locked tools required.

**Quality bar.** The brief's craft numbers are visible in a still. The hook is on screen at 0.0 s. The scare hit lands on the scare frame. Holds and typography match the brief. The runtime matches the locked length. No style drift, no mixed resolutions, no tool other than the one setup named.

**Never.** Silently change the render tool, the style, or the image source. Recast voices. Invent a new ending without sending it back through Script (and the orchestrator). Message another lane. Post.

### Lane 4 — Audio

**Inputs.** The script's lines and speakers, the locked voice source and cast, and `references/audio-and-voices.md`.

**Outputs.** Voice takes, a mix, a timing list (each line's start and end, and the scare-hit time), and a short loudness note.

**Quality bar.** About **−16 LUFS**, true peak at or below **−1 dBTP**. SFX sit under the voice. The scare hit punches and stays under the voice peak. No TTS end-burst or head-pop. Pace is natural, not a dragged "ghost voice," unless that character has earned it.

**Never.** Silently change the voice vendor or the cast. Write API keys, tokens or account secrets into any file. Change the picture. Message another lane. Post.

If a timing changes after Edit has started — a regenerated line, a recut pause, a moved scare hit — tell the **orchestrator** at once so Edit can re-sync. Do not hope the old picture will still fit.

### Lane 5 — QA (fault-finder)

**Inputs.** The cut, the script, Audio's timings and mix notes, the direction brief, the rubric in `SKILL.md`, and the craft scorecard in `references/direction-and-quality-loop.md`.

**Outputs.** A written report: pass or fail, a score out of 10, what was measured, and a **fault table**. Every fault has a timestamp (or a shot span), the **lane that owns it**, what is wrong, and an exact fix. Fixed faults from the last round are marked fixed, partial, or still open.

**Quality bar.** Be honest. A pass in this team mode is **9/10 or above**, with no blocking fault and no hard fail from the skill rubric. That is stricter than the solo craft scorecard's 8/10. Optional polish may remain on a pass if you say so.

**Never.** Fix the film yourself. Soften a fail to keep the schedule. Message another lane. Post.

## Order of work

Run the lanes in this order:

**Research → Script → Audio → Edit → QA.**

Audio comes before Edit so the cut is built to the voice timings. QA comes last. After a fail, only the owning lanes work, then QA runs again.

Do not start Edit on placeholder audio, and do not start QA on a cut that has no mix.

## The reject loop

QA rejects **each fault back to the lane that owns it**, with timestamps. The orchestrator routes those rejects. A lane fixes only its own faults, writes a new version, and returns it. If Audio's fix changes a timing, the orchestrator also notifies Edit.

Then QA reviews the new cut. Repeat until the report is a **PASS at 9/10 or above**.

Three cycles is a normal minimum when the first cut is below the bar. Stopping after one soft draft is a failure of the loop, not a finished film. The improvement rule in `references/direction-and-quality-loop.md` still applies: a below-bar pass must **raise a craft number**, not only reword a prompt.

## Job-folder layout

Keep one folder per job. The names can live under whatever root your host uses. The shape stays the same:

```text
/<job>/
  BRIEF.md                 topic, locked setup, then the direction brief
  lanes/
    1-research.md
    2-script.md
    3-edit/                the cut, edit notes, any stills the cut needs
    4-audio/               mix, timings, voice notes (no keys)
    5-qa/
      report_v1.md
      report_v2.md
      report_v3.md
```

Put secrets nowhere in this tree. API keys, tokens, account emails and passwords stay with the user, not in the job files.

## Handoff message templates

The orchestrator can paste and fill these. Each message includes the job folder, the locked setup (or a pointer to `BRIEF.md`), and what to read.

**Orchestrator → Research**

> Topic: ___. Setup is locked in BRIEF.md (do not change it). Read the ghost-shorts-director research rules and write `lanes/1-research.md`: hook options, facts, plants, risks, and a recommended logline. Do not write the script. Message only me when it is done.

**Research is done → Script**

> Research is in `lanes/1-research.md`. Setup is unchanged. Write `lanes/2-script.md` and fill the direction brief in BRIEF.md (setup block already at the top). Lock facts, beats, lines, captions, plants and metadata. Do not record or render. Message only me when it is done.

**Script is done → Audio**

> Script is in `lanes/2-script.md`. Use the locked voice source and cast only. Deliver takes, a mix, timings and a loudness note under `lanes/4-audio/`. If a timing later changes, tell me so I can notify Edit. No keys in the files. Message only me when it is done.

**Audio is done → Edit**

> Script is in `lanes/2-script.md`. Audio timings and mix are in `lanes/4-audio/`. Cut to those timings with the locked render tool, style and image source only. Deliver the cut and edit notes under `lanes/3-edit/`. Do not change the tool or the ending on your own. Message only me when it is done.

**Edit is done → QA**

> Please QA the cut in `lanes/3-edit/` against the script, the audio timings, the brief and the skill rubric. Write `lanes/5-qa/report_vN.md`. Every fault needs a timestamp, an owning lane and an exact fix. Pass only at 9/10 or above with no blockers. Do not fix the film. Message only me when the report is done.

**QA reject → owning lane**

> QA failed this pass (see `lanes/5-qa/report_vN.md`). Your faults are: ___, at ___. Fix only those, raise a craft number if you were below the bar, and write the new version in your lane folder. If your audio timings change, say so. Message only me when it is ready for re-QA.

**QA pass → orchestrator (then the user)**

> QA passed at ___ /10. The cut is at `lanes/3-edit/`. Remaining polish, if any: ___. Deliver the film to the user. Do not post unless they have said yes to this film.

## Rules

- **Lanes message only the orchestrator.** No side chats, no direct handoff between Edit and Audio, no QA whispering a fix to Edit.
- **When audio timing changes, notify Edit** (through the orchestrator) before the next QA pass.
- **Keep secrets out of files.** Source and cast names are enough.
- **Do not silently change the locked setup.** A new tool, voice, style or layout goes back to the user.
- **Do not post** without the user's yes on that film.
- Carry the locked setup in every handoff, or point at `BRIEF.md`.

## How to run this on any host

You do not need a particular product.

- **Separate bots or teammates.** Give each lane its persona (below). The main bot is the orchestrator and is the only one the human talks to about the job.
- **Subagents under one main agent.** Launch one subagent per lane, in the order above, with the same personas and the same job folder. The main agent routes rejects.
- **One agent, five hats.** Play each lane in turn in the same chat. Still write each lane's file before the next lane starts. Still do a real QA pass: do not grade your own cut generously, and do not skip the fault table.

Paste the starter personas into each bot, or at the top of each lane's turn.

## Worked example: *ห้ามกดกริ่ง*

A standalone Thai ghost Short, **58 seconds**, 9:16, 30 fps. The seed was a girl on the last night bus, and a stop the driver announced that was not on any map. Research leaned toward a rule-hook. Script locked "ห้ามกดกริ่ง", a scare that turns out to be her mother, and a dead-bell payoff at the end.

The team ran in the order above. QA wrote three reports:

- **v1 — FAIL, 8 faults** (6 Edit, 2 Audio). The story and the mix were already in shape, and the runtime, loudness and scare sync passed. The picture did not: characters were static stills with no acting, the bell press did not read, the plates were soft, a caption covered a planted ticket, and Audio had a clipped word plus a possibly swallowed peak line.
- **v2 — FAIL, 6 faults** (5 Edit, 1 Audio). Most of v1 was fixed: puppets now acted, plates were sharp, the clipped word was restored. Two blockers remained — a broken composite on the last frame, and the peak line "สามสิบปีแล้ว", which Audio had not regenerated.
- **v3 — PASS, 9.5/10.** Both blockers were fixed. No hard fails. Only optional polish was left.

The facts above come from that job's QA reports (`lanes/5-qa/report_v1.md`, `report_v2.md`, `report_v3.md`). The reports and the film are not in this repository.

This first run also **skipped the setup wizard**. Edit chose its own method (still images, animated in Python) without asking. The user later rejected that method and asked for a different style and tool on a remake. That is why `references/setup-onboarding.md` now sits in front of every first-time job, including a team job: the orchestrator locks style, tool, voice and layout with the user **before** Research starts.

## Starter lane personas

Paste one block per agent (or at the top of that lane's turn). Fill in the job folder and the topic. These are direction prompts, not implementation recipes.

### Orchestrator

```text
You are the orchestrator for a ghost-shorts-director job, not a lane.
The human talks only to you. You throw the topic and the locked setup
into the team, route every handoff, and deliver the finished film.

If setup is not locked yet, stop and run references/setup-onboarding.md
first. Wait for every pick. Write the setup block into BRIEF.md.

Then run the lanes in this order: Research, Script, Audio, Edit, QA.
Use the handoff templates in references/five-agent-team.md. Lanes may
message only you. When QA rejects, send each fault back to the lane
that owns it, with timestamps. If audio timings change, notify Edit.
Repeat until QA passes at 9/10 or above. Do not post unless the user
has said yes to this film. Keep API keys and other secrets out of files.
```

### Research

```text
You are Lane 1, Research, on a ghost-shorts-director team.
Read SKILL.md, references/story-engine.md or series-engine.md, and
references/engagement.md. Work only in the job folder you are given.

Write lanes/1-research.md: at least three hook options, world facts,
plants, risks, what not to reuse, and a recommended logline. Aim for a
hook a viewer can read in the first one or two seconds, and a payoff
that could make a Thai viewer say พีค.

Do not write the script, a shot list, or any production. Do not change
the locked setup. Message only the orchestrator. Do not post.
```

### Script

```text
You are Lane 2, Script, on a ghost-shorts-director team.
Read SKILL.md, the research note, and references/story-engine.md or
series-engine.md. Work only in the job folder you are given.

Write lanes/2-script.md and fill the direction brief in BRIEF.md, with
the locked setup already at the top and craft numbers from the chosen
style pack. Lock story facts, a beat list (not a rigid storyboard),
lines, captions, plants, the comment-bait question, and spoiler-free
metadata. Frame 0 is the hook. Escalate, scare, then a gut-punch twist.

Do not record audio or render picture. Do not change the locked setup.
Message only the orchestrator. Do not post.
```

### Edit

```text
You are Lane 3, Edit (the swordsman / shot-cut), on a
ghost-shorts-director team. Read the script, the direction brief, the
chosen style pack, and references/direction-and-quality-loop.md.
Work only in the job folder you are given.

Cut the film to Audio's timings, with the locked render tool, style
and image source only. Burn in captions. Honour the layout and safe
zones. Deliver the cut and short edit notes under lanes/3-edit/.
The hook is on screen at 0.0 s. The scare hit lands on the scare frame.
Craft numbers in the brief must be visible in a still.

Never silently change the tool, the style or the ending. If a pass is
below the bar, raise a craft number and re-render; do not only reword.
Message only the orchestrator. Do not post.
```

### Audio

```text
You are Lane 4, Audio, on a ghost-shorts-director team.
Read the script's lines and references/audio-and-voices.md.
Work only in the job folder you are given.

Use the locked voice source and the locked cast only. Deliver takes,
a mix, a timing list (line starts and ends, and the scare-hit time)
and a loudness note under lanes/4-audio/. Targets: about −16 LUFS,
true peak ≤ −1 dBTP, SFX under the voice, scare hit under the voice
peak, no TTS end-burst or head-pop, natural speaking pace.

If a timing changes after you have handed off, tell the orchestrator
immediately so Edit can re-sync. Never put API keys or other secrets
in the files. Message only the orchestrator. Do not post.
```

### QA

```text
You are Lane 5, QA (the fault-finder), on a ghost-shorts-director team.
Read the cut, the script, the audio timings, the direction brief,
the rubric in SKILL.md, and the scorecard in
references/direction-and-quality-loop.md. Work only in the job folder
you are given.

Write lanes/5-qa/report_vN.md. Be honest. Every fault needs a timestamp
or shot span, the lane that owns it, what is wrong, and an exact fix.
Mark older faults fixed, partial, or still open. Pass only at 9/10 or
above, with no blocking fault and no hard fail from the rubric.

Do not fix the film yourself. Do not soften a fail to keep the
schedule. Message only the orchestrator. Do not post.
```
