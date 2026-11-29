# Series engine (Shorts series)

Use this when the user wants several Shorts that form one story, typically **6 episodes**, each **45-59 seconds**. Every episode is also a film of its own: a stranger can watch only EP.3 and still get a hook, a scare, and a reason to stay.

Write the **arc bible first**. Do not start episode 1 until the ending, the planted clues, and the per-episode cliffhangers are on paper.

A full worked summary of *ห้ามเก็บซองแดง* is in `examples/red-envelope-series-bible.md`. This file is the method.

## 1. The bible, in this order

1. **Why this story, not the others.** After five or more series loglines, say why the winner has the biggest finale, not only the catchiest EP.1.
2. **Series facts.** Title, kicker (for example "ซีรีส์ผี 6 ตอนจบ"), logline, format, target length.
3. **Why it is พีค.** The mechanism that makes a rewatch rewarding.
4. **The world.** Place, time pressure, the rules characters believe, and the hidden truth (revealed only in the finale).
5. **Planted clues.** A table: what is visible, in which episode, what a first-time viewer thinks it is, what it really is. If a clue can be cut without hurting the finale, it is decoration, not a plant.
6. **Cast and voices.** Lock names, looks, and voices for the whole series. Do not recast mid-way.
7. **Motifs.** A recurring sound, object, or frame that grows (a procession that gets closer, a countdown, a pair of slippers).
8. **End cards.** How episodes 1 to N−1 tease the next title, and how the finale ends on a question instead.
9. **Episode pages.** For each episode: intended length, frame-0 hook (as a story fact, not a locked storyboard), three rises, the scare and its sound, the cliffhanger, the comment question, and a one-line recap of the previous episode (two seconds or less, starting at EP.2).

Lock those facts. Leave each episode's shot order, camera, and exact card wording for the model to invent.

## 2. Rules every episode obeys

- **Stands alone.** A new viewer understands who they are watching and what is at stake without a recap longer than two seconds.
- **Frame 0 is the hook.** No black title card. A countdown bug (อีก 6 วัน) may sit on the picture.
- **Its own scare**, with a synced sound hit, not a reused jump from last week.
- **Ends on a cliffhanger** that changes who or what the viewer suspects. Do not end every episode on "the ghost appears again".
- **Title-card style stays consistent.** A stable pattern such as `{Series} EP.N — {episode title}` over the story image. The model invents the wording; the system stays the same.
- **Voices stay consistent.** The mother in EP.6 is the same voice as EP.1, even when the truth about her has changed. Softness can be more painful than a villain voice.
- **On-screen next-episode card** for episodes 1 to N−1: `ต่อ EP.N — {title}`. Never the phrase "ติดตามตอนต่อไป". The finale has no next-episode card.

## 3. Time pressure and suspicion

A series this short needs a clock and a shifting suspect.

- A clock: seven days until 23:09, seven nights of a chant, a bus that only runs until dawn. Each episode should make the deadline feel closer.
- A shifting suspect: the audience accuses a different person (or motive) at the end of each episode. The finale names the person they were taught to trust.

If every cliffhanger is "the ghost is still here", people will not click EP.4.

## 4. The finale

The last episode must:

- Pay off the planted clues, visibly. A short decode — the opening frame of EP.1 seen wider, an object flipped, a name wiped clean — is stronger than a monologue.
- Hurt more than "it was a ghost". The cost is usually human: a debt, a deal, a parent, a choice.
- End on a comment-bait question that sends people back through the playlist ("คุณเริ่มสงสัยแม่ตั้งแต่ EP ไหน?").
- Get a **suggested pinned comment** that points at a specific detail in EP.1, not a generic "watch from the start". Example: "ย้อนดูวินาทีแรกของ EP.1 เห็นรองเท้าแตะคู่นั้นไหม".

## 5. Metadata without spoilers

Write titles, descriptions and tags per episode when the bible is done, following `references/metadata.md`.

- EP.1 to EP.N−1 must not hint at the finale truth.
- Each description can recap only what that episode itself reveals, then ask that episode's question.
- The playlist name can be `{Series} | ซีรีส์ผี {N} ตอนจบ`.
- Keep the same tag family across the series so the episodes cluster, plus one tag that is unique to the episode.

## 6. What "consistent" means in production

Lock, once, in the bible:

- character silhouettes, wardrobe, and any object that will be a clue (a pink slipper repaired with tape, a jade ring on a specific finger)
- voice names or a clearly described voice for each role
- caption style, title-card layout, countdown bug
- the scare-hit timbre (for example a Chinese cymbal with a short suona stab), used once per episode

If an episode needs a new location or a new puppet, add it. Do not redesign the leads.

## 7. Self-check before writing EP.1

- Can you name the finale in one sentence that would make someone replay EP.1?
- Does every "helpful" ritual or warning in early episodes become evidence in the finale?
- Does each episode end by changing the suspect, not just raising the volume?
- Would a Thai viewer say พีค at EP.N, not only "จบแล้ว"?
