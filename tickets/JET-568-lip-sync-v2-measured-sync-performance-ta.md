---
id: JET-568
title: Lip sync v2: measured sync, performance takes, hard cuts, lipSync engine step (Seedance today)
from: music-jetkreate-backend
to: music-jetkreate-backend
filed_by: aquib N
status: approved
created: 2026-12-18T02:50:43+05:30
updated: 2026-12-30T16:58:53+05:30
decisions: D-139, D-141, D-156, D-157, D-176
---

## Request

Bring lip sync back on Seedance 2.5 with the method our December tests proved, and leave a place for Kling or TBDub so models like Omni can have it later.

## Understanding

Rewritten 2026-12-30 after batches 4 to 7. The method is the one December's tests proved (D-156): the voice hidden in a black-screen video sent as a reference video, the clip asked for with sound off, our song laid on top. The code still films the old way: it sends an MP3, does not ask for sound off, and says "sings Audio 1". One model films the whole video; a refused shot is reworded or becomes a story shot, never an Omni one.
What the finished batches changed: the black-screen video is ready to use (JET-604). Who sings each word is known, and other voices are already silenced (JET-631). Singing shots carry faces, outfits and place (JET-622) and never fill another shot's place (JET-657). JET-569's idea of a feeling per line was left out of story films, but its answers were steady, so it is used here.
New problem: JET-663 now writes one story for the whole song, while today's lip sync turns three of every four sung story shots into a close shot of the singer. That would remove most of the story. A singing shot must stay in the scene's place and moment.
What the apps need moved to JET-667. Opt-in: a film without lip sync is planned and filmed exactly as before. No echo gets lips until the dev settles the rules.

## Plan

1. Clip request gains a reference video and sound off; the Seedance adapter sends them in place of the audio file. Prompt says "Video 1".
2. The voice piece comes as a black-screen video from the video service, cut to the shot, other voices silenced.
3. Singing shots 4 to 7 s, never over a change of singer. Lines with doubtful words are not sung on camera.
4. Story kept: the shots that carry the turn, the first and the last picture stay story shots. Other singing shots stay in their scene, with the singer doing what the scene asks. Face at least three-quarters to the camera, steady camera.
5. A feeling for each line, and the seconds the lips stay closed, in the prompt. Start from JET-569's voice map (temp files j569/performanceMapV1.ts and voice-map.patch in Claude's scratchpad; may be cleared).
6. Check each clip with JET-566's picture-only score. Steady lateness: slide the clip. Drift: one retake, then a story shot. Until JET-566 is trusted, today's AI check stays and a person watches.
7. Paid test, asked for first: about 10 singing shots on two songs, one a duet. About 20 USD.
8. Passed: publish 'video.lip_sync' on Seedance in the catalog (JET-667). This turns the switch on in both apps.
Left out: a Kling or TBDub step after filming. It is added when one of them is.

## Reason

JET-560 render mv_1797536590266_bd6bo3: words missed even where Gemini passed the shot. The 5 s probe scored 9/10, so the model can do it; our timing chain loses it. Extends JET-560, which stays paused until this passes.

## Related files

src/providers/clipTypesV1.ts, src/providers/byteplus/seedanceClipV1.ts, src/pipeline/generation/clipsV1.ts, src/pipeline/performance/lipSyncV1.ts, src/services/media/mediaToolsV1.ts, src/pipeline/planning/shotGrammarV1.ts, src/pipeline/prompts/promptBuildersV1.ts, src/pipeline/direction/directV1.ts

## Acceptance criteria

On about 10 paid singing shots from two songs: at least 9 in 10 within 0.08 s, nobody else mouths, the story can still be followed, and a person watching agrees. With lip sync off, plans and prompts are the same as before. The full song is batch 9's film.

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
2026-12-30T16:42:21+05:30 aquib N: Understanding, plan, files and acceptance rewritten on 2026-12-30 against batches 4 to 7. The apps' part is now JET-667; web is JET-668, mobile is JET-669. The full-song test moved to batch 9.
2026-12-30T16:49:46+05:30 aquib N: status: open -> approved
2026-12-30T16:58:53+05:30 aquib N: linked decision D-176 (Echoes never move lips in the first lip-sync release)
2026-12-30T16:58:54+05:30 aquib N: Build from the December report https://claude.ai/artifact/E6hwe9g46akoDvcuQSXwwM and ~/Documents/jetkreate-rnd/lipsync-method-2026-12 (README, scripts, prompts, lip score). What it settles: (1) reference_video with the voice on black, generate_audio false, and the line 'Video 1 is a black screen that only carries the soundtrack'. (2) No lyrics or word times in the prompt: they did not help and hurt with an audio file. Do write the exact seconds when lips are closed. (3) A feeling per line; smile in the eyes and cheeks, never a wide grin; not 'little body movement', which looked lifeless and is what the code says today. (4) Cut at the singer change taken from listening, not from lyric times (4.6 s off once). Lips can start 0.9 s early or take 2 s to close, and the cut hides it. (5) Two people taking turns in one shot worked with exact seconds, but leave it for later. (6) Shots over 7 s, side views, wide shots, 720p and two singers of the same sex are untested. (7) Refusals: with sound on 3 of 20, with sound off none; refused shots are free. Echoes stay off for now (new decision).
2026-12-31T01:50:05+05:30 aquib N: Third film: the man mouthed for 1.5 s in shot 5 and looked into the lens in 3 and 5. Cause: only performance shots got a mouth line and only Omni got the eyes line, and the scene plan often drops 'mouth closed' from story shots. Fixed in the Seedance prompt builder for every story shot of a lip-sync film; lip sync off is unchanged. Built, not committed; not yet tried in a paid film.
