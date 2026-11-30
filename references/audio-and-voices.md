# Voice, captions and sound

These rules apply to every style pack. Lock the loudness targets and the "voice is louder than SFX" rule. Leave the exact score, the scare timbre, and the line readings free, as long as they clear the bar.

The voice **source** (Gemini TTS through a Google AI Studio API key, a CLI proxy for Gemini, ElevenLabs, another TTS, or a user recording) is a first-time **setup** pick. See `references/setup-onboarding.md`. Do not silently change it. Do not write API keys or other secrets into the brief or the job folder.

## Pace and picture

- Speak at a **normal conversational pace**. Clear, followable, not a dragged "ผีเล่าเรื่อง" whisper unless that character has earned it.
- Hold the picture long enough for the line and the face. Average shot length is about **3.5 seconds or more**. A scare cut may be short; the shots around it should not be.
- Leave a breath after a important line. Do not butt the next sentence against the last syllable.
- About 11-14 spoken lines is a comfortable load for a 45-59 s Short. If you need 20, you are rushing. A long vertical episode (8-16 min) can carry a full scene load; do not rush, and do not pad with empty atmosphere.

## Captions

- Burn captions into the picture. Do not rely on the platform's auto captions.
- One line, or two short lines, in a Thai-capable font. Readable at phone size, high contrast, a dark plate or outline behind the letters.
- Time them to the voice: they appear when the line starts and clear before the next one.
- Keep text off the face, off the hook object, and out of the platform's top and bottom safe areas.
- The comment-bait question at the end is typography, held long enough to be read.
- In a series, the title card and the "ต่อ EP.N" card use the same typography every episode.

## Mix

- The **voice is the lead**. Ambience, footsteps, rain, music beds and drones sit clearly under it. If you are not sure, drop the SFX another 6 dB.
- Only the **scare hit** punches. It is a short, deliberate stab (a crash, a cymbal, a slam) on the same frame as the picture change.
- Even the scare hit stays **under the voice peak**. It should startle, not clip, and not bury a scream or a line that lands on the same moment.
- Target integrated loudness around **−16 LUFS**.
- True peak at or below **−1 dBTP**. Apply a limiter to the finished mix if needed, then measure again.
- No copyrighted music. An original bed is optional; many of these films are stronger with voice, room tone, and a few designed hits.

## TTS artefacts

If you use text-to-speech, listen to the head and tail of every take with headphones:

- **End-burst:** a zip, tick, or level spike after the last syllable. Trim or fade it, or regenerate the take.
- **Head-pop:** a thump, click, or breath blast at the start, before the words. Trim it.

These artefacts survived into otherwise finished films and had to be zeroed before release. Do not leave them.

A slightly shorter, clean take is better than a perfect reading with a burst on the end.

## Voice casting (example, not a requirement)

This skill does not require a particular vendor. Whatever you use, lock one voice per role and keep it for the whole film or series. When the world is regional, direct the performance that way. Authentic local or elder voices build attachment; a generic "ghost narrator" will not. Comments on well-performing regional films often praise that realism first.

If you use **Gemini TTS**, a casting that has already worked on these productions is:

| Role | Example voice | Direction |
|---|---|---|
| Narrator | Enceladus | Natural, clear, professional storyteller. Normal to fluent pace. Not slow, not theatrical-creepy. |
| Young Thai man | Iapetus | Plain spoken, then gradually more afraid. Not soap-opera. |
| Young Thai woman / girl | Aoede or Achernar | Soft, specific, human. A ghost can stay quiet and sad rather than shrill. |
| Mother, trustworthy | Sulafat | Warm, gentle, slightly held-back. Do not turn her "evil" in the finale if the pain comes from her tenderness. |
| Older woman, formal | Kore or Sulafat (if unused) | Composed, cool, not shouting. |
| Friend / supporting | Orus or Algieba | Casual, close, like a phone call. |

Other Gemini names used in related films include Iapetus, Aoede, Algieba, Sulafat, Algenib and Orus. Treat the table as a starting point, not a mandate.

Do not mix in a default system voice or a different vendor mid-series unless you are replacing a failed take of the *same* role and it still matches.

## Checklist before you call the mix done

- [ ] Voice is always easier to hear than room tone and SFX
- [ ] The scare hit is on the scare frame, punches, and does not clip
- [ ] Integrated loudness is about −16 LUFS
- [ ] True peak is ≤ −1 dBTP
- [ ] Every take has been checked for end-burst and head-pop
- [ ] Captions match the lines and do not cover the hook or the face
