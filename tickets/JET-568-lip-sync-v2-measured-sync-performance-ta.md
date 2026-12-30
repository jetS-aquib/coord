---
id: JET-568
title: Lip sync v2: measured sync, performance takes, hard cuts, lipSync engine step (Seedance today)
from: music-jetkreate-backend
to: music-jetkreate-backend
filed_by: aquib N
status: open
created: 2026-12-18T02:50:43+05:30
updated: 2026-12-25T02:53:04+05:30
decisions: D-139, D-141, D-156, D-157
---

## Request

Bring lip sync back on Seedance 2.5 with the method our December tests proved, and leave a place for Kling or TBDub so models like Omni can have it later.

## Understanding

Rewritten 2026-12-25; replaces the audio-file and long-take plan. The tests: voice hidden in a black-screen video sent as reference_video, clip asked for with sound off, our song laid on top (20 of 20 shots returned, 18 within 0.08 s). Only the front singer mouths words; echoes, backing and other singers are silenced. Singing shots about 7 s, a new shot when the singer changes, a feeling per line and the exact seconds lips stay closed. One model films the whole video: a refused shot is rewritten or becomes a story shot, never an Omni one. Opt-in through the existing lipSync field; Omni stays the default and mobile sends nothing, so current builds are unchanged. No ffmpeg here: slices and black-screen videos come from JET-604. Assumptions: two songs tested so far, mostly one take per shot; the mouth check comes from JET-566 on silent clips, and until it is trusted a person watches.

## Plan

1. Clip request gains reference video and sound off; Seedance adapter sends them. The same reference slot can carry a movement clip for dance later; it stays empty and needs proof of permission.
2. Voice slice per singing shot from the saved cut, other voices silenced, from JET-604.
3. Prompt: a feeling per line, closed-lip seconds, face at least three-quarters to camera, no wide grin.
4. Shots split at a singer change; singing shots capped near 7 s.
5. After filming: steady lateness is fixed by sliding the clip; drift means a retake or a story shot.
6. A lip-sync step after filming with an engine setting: none for Seedance today; Kling or TBDub later, chosen on the server.
7. GET /models: optional lipSync: true on clip models that support it (api-models.md), so apps never hardcode a model.
8. Every paid take logged with its reason (JET-602). One full song, then JET-606 shows the switch.

## Reason

JET-560 render mv_1797536590266_bd6bo3: words missed even where Gemini passed the shot. The 5 s probe scored 9/10, so the model can do it; our timing chain loses it. Extends JET-560, which stays paused until this passes.

## Related files

src/providers/byteplus/seedanceClipV1.ts, src/pipeline/generation/clipTypesV1.ts, src/pipeline/generation/clipsV1.ts, src/pipeline/performance/lipSyncV1.ts, src/pipeline/planning/cutPlanV1.ts, src/pipeline/qa/verifyV1.ts, src/services/models/stepsV1.ts, src/services/models/userModelsV1.ts

## Acceptance criteria

A full song on Seedance with lip sync: at least 9 of 10 singing shots within 0.08 s, nobody else mouths, and a person watching agrees. With lip sync off, the plan is the same as before. GET /models without the new field still parses in both apps.

## Test steps

—

## Thread
2026-12-18T02:50:43+05:30 aquib N: created ticket, status: - -> open
2026-12-18T02:50:57+05:30 aquib N: linked decision D-139 (Lip sync is measured, not judged: av-offset gates sync, sung blocks are filmed as long takes, and the engine is a resolver step (Seedance now, Kling later))
2026-12-18T13:00:45+05:30 aquib N: Revised plan after JET-566 measurement (0672057). Facts: Seedance re-sings our vocal and its timing wanders inside 8 s (steady offsets of 150-250 ms, jumps of 400 ms to 1 s); on Bhojpuri it re-ordered words, on a sparse English vocal it did not sing; in sync as filmed: 37% GmjHindi, 0% Heroine, 0% Rhythm, 25% Lutt Putt. So long 10-15 s takes would drift more, not less; hard cuts and the 0.2 s crossfade were not the cause (EDIT_V2 already cuts hard). New plan: 1. After each singing take, run syncCheckV1. 2. Shift the clip in-point by the take's measured steady offset (clip late = start later; 0.5 s pre-roll on the slice lets early clips shift too). 3. The edit uses only in-sync seconds of a take; the rest becomes cutaway (Omni) or one retake. 4. clip.sync {engine, offsetMs, usableSeconds} stored, additive. 5. Bake-off first (batch 15): Seedance vs a dedicated lip-sync model that redraws the mouth on our own audio (Kling lip-sync, Sync), on the same 4 songs, as one adapter behind the resolver step; needs a visual sync check for that engine. Dropped: performance takes of 10-15 s, JET-567 hint. Steps 1-4 are about 1 day; step 5 needs your OK for spend.
2026-12-18T13:04:16+05:30 aquib N: linked decision D-141 (Lip sync parked until we have a dedicated lip-sync model; code and requests kept)
2026-12-18T13:04:17+05:30 aquib N: Parked 2026-12-18 by the dev: lip sync waits for access to a dedicated lip-sync model (Seedance in sync 0-37% across 4 songs, see JET-566). Code stays (lipSync is opt-in, off by default); revisit then.
2026-12-25T02:53:04+05:30 aquib N: Request, understanding, plan, files and acceptance rewritten on 2026-12-25 after the lip-sync report: black-screen reference video, sound off, one model per film, engine step for Kling or TBDub later. Not approved yet.
2026-12-25T02:53:04+05:30 aquib N: linked decision D-156 (Lip sync returns on Seedance 2.5: voice in a black-screen reference video, sound off; Kling or TBDub added after filming for other models later)
2026-12-25T02:53:04+05:30 aquib N: linked decision D-157 (One video model films a whole music video; models are never mixed)
2026-12-29T17:13:48+05:30 aquib N: Checked 2026-12-29 against batches 4 to 6. Still needed. Changed since: the vocal track is no longer 25 ms late (JET-639); given lyrics have a time for every word and mark unsure lines (JET-629), which must not be lip-synced; singing shots now carry outfit and place pictures (JET-622); a jumping clip is refilmed with a still camera (JET-650), so singing shots should start with one. The line saying echoes are silenced is replaced once the dev settles the echo rules; until then no echo gets lips. Backing under the lead cannot be removed, because the voice split is parked (D-161).
2026-12-30T12:33:41+05:30 aquib N: Checked 2026-12-30: the feeling per line in step 3 should come from JET-569's map, not a second listen. JET-657 now keeps a singing shot from filling another shot's place. Step 7 (the lipSync field) is what JET-606 and 608 wait for.
2026-12-30T13:46:59+05:30 aquib N: From iris (JET-606), the dev asked on 2026-12-30 that lip sync per model be changeable from the server, so web and mobile need no release. Step 7 in detail: keep it in the live model catalogue, not PostHog. The catalogue is already published from admin and picked up in about 10 s, and model-<id> flags already control who gets a model. Suggest a capability 'video.lip_sync' on the clip model row; GET /models sends lipSync: true on that option; lipSyncVoicesV1 checks the same capability instead of clipCapsV1(adapter).referenceAudio, so the switch and the render can never disagree. Also: 1) the live catalogue is a saved version (5 today), so changing only the code seed will not show it; a new version must be published. 2) validateCatalogV1 should refuse the capability on a model with no lip-sync engine in this build, or someone could switch on Omni before Kling or TBDub exists. 3) the 400 text names Seedance 2.5; build it from the catalogue. 4) add lipSync?: boolean to api-models.md. Iris already reads the field and shows the switch as soon as it arrives. Step 7 could ship before the rest if the dev wants the switch on today's lip sync.
