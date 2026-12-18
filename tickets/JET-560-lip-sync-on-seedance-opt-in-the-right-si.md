---
id: JET-560
title: Lip sync on Seedance (opt-in): the right singer on every sung line
from: music-jetkreate-backend
to: music-jetkreate-backend
filed_by: aquib N
status: approved
created: 2026-12-17T18:38:05+05:30
updated: 2026-12-18T13:04:16+05:30
decisions: D-138, D-141
---

## Request

Plan lip sync with Seedance properly: only when the person asks for it, and with which lyric is sung by which cast member worked out correctly, not just lip sync everything.

## Understanding

A render opts in with lipSync (Seedance 2.5 only; off = today exactly, mobile never sends it). Singers are detected from the song by Gemini (voice per line: lead/backing/group, gender), mapped to cast (own-face lead = main voice, then gender; extra voices off screen; backing never mouthed), and shown in the Iris call sheet where the person can fix them before filming. Sung sections are cut where the singer changes so a shot never has two singers. Only performance shots with sung words lip-sync; story shots stay mouths-closed. Seedance gets the song slice for the shot as reference_audio. Assumption: Seedance 2.5 reference_audio works in Hindi and beside an asset:// face; never tried live, so step 0 is a paid probe that can stop the whole thing.

## Plan

0. Probe (~$4): asset face + full-mix slice; + vocal-only slice; start frame + slice; duo with only one singer. Go/no-go; fail = decision record and the dubbing fallback on JET-294.
1. voicesV1.ts: Gemini voice per line, cached per song on SongReadV1; manual lyrics refused.
2. singersForCastV1: voices to cast, stored on plan.singers, clip.singer, clip.lipSync.
3. cutPlanV1: cut at the singer change in sung sections; clips still spanning two voices do not lip-sync.
4. Shot list: performance share 0.55 with lip sync; SINGS: @imageN rows; singer in frame, MS or closer.
5. lip-sync@1 prompt skill replaces mouths-closed on those shots; song slice cut and sent as reference_audio; in-point 0 kept at stitch.
6. Clip QA: one Gemini sync check, one retake, else a note (never refilm an own face from words).
7. API: lipSync?: boolean on render and create-and-render (400 if not Seedance or instrumental); PATCH /render/:jobId/singers while in review.
8. Iris (separate request): Lip sync toggle when Seedance is picked, Who sings panel in the call sheet.

## Reason

Lip sync is the last Director v3 phase (JET-294); Seedance is the only model we have that takes the real song as audio.

## Related files

src/services/render/voicesV1.ts, cutPlanV1.ts, shotListV1.ts, promptBuildersV1.ts, skillsV1.ts, renderOrchestratorV1.ts, src/services/ai/omniVideoService.ts, graphicLayerV1.ts, src/models/RenderPlanV1.ts, src/modules/musicVideo/musicVideoV1.routes.ts, scripts/rnd/lipsync/seedanceProbe.ts

## Acceptance criteria

A 30 s duet section on Seedance with lip sync on: the call sheet shows who sings, a fix there is honoured, and the right person sings on the words. The same render with it off is unchanged.

## Test steps

—

## Thread
2026-12-17T18:38:05+05:30 aquib N: created ticket, status: - -> open
2026-12-17T18:38:56+05:30 aquib N: status: open -> approved
2026-12-17T18:51:09+05:30 aquib N: Step 0 probe done (4 x 5 s, song 40-45 s of GmjHindi-Song3, male lead; ~$3.50 spent, p3 refused at submit so free). p1 asset face + FULL MIX: sync 2/10, mouths the first words then stops. p2 asset face + VOCAL STEM: sync 9/10, on time, likeness held (glasses, beard, shirt). p3 drawn start frame + audio: REFUSED by the API, 'first/last frame content cannot be mixed with reference media content' -- audio counts as reference media. p4 duo, both as assets, vocal stem: sync 7/10 (~0.1 s early), woman's mouth stays closed, but the man lost his hair (judge missed it; seen on frames). Framing came out wider than the MCU asked for in p2/p4. Verdict: GO, with three changes to the plan: (a) the vocal stem is required, not the mix -- the video service separates it during the read but does not keep it, so it must return it (needs a video-processing-backend request); (b) lip-sync shots never open on a start frame: every face goes as a reference (own face and AI co-stars as portrait assets, cap 4); (c) the lip-sync QA must also check likeness/hair, not only the mouth. Files: scratchpad jet560/ (p*_ours.mp4 have our song laid over).
2026-12-17T18:51:09+05:30 aquib N: linked decision D-138 (Lip sync on Seedance sends the vocal stem as reference_audio and films lip-sync shots from portrait-asset references, never a start frame)
2026-12-17T19:00:36+05:30 aquib N: Steps 1-4 built, uncommitted, inert until step 7 adds lipSync to the routes. New voicesV1.ts: one Gemini listen labels each line with a voice (lead/backing/group), cached on SongReadV1.voices and cleared on a re-read; singersForCastV1 matches voices to cast (fits gender, own face then lead first, one voice each, extra voices off screen); singerAtV1 (one singer per span, never group/backing/unknown/two voices; 0.3 s overlap minimum); singerChangesV1. cutPlanV1 splitAtV1 cuts at the singer change on the nearest downbeat (no sliver under 1.5 s). Shot grammar: grammarV1 raises performance to max(director, 0.55), withSingersV1 puts a singer on sung performance shots and tightens them to MCU or closer; writer rows get SINGS: @imageN and the no-singing rule is lifted only for them; continuity keeps the singer in a one-person shot; applyShotListV1 sets clip.singer/lipSync only if the writer put the singer in. startRenderV1 input.lipSync: 400 unless Seedance, a song with heard (not typed) words, and voices told apart. Plan fields lipSync (default false), voices, singers; clip singer, lipSync. New model step render.voices (falls back to the seed on older catalogs). Tests: voicesV1.test.ts (10). Suite at baseline. Mobile grep: none of the names used.
2026-12-17T19:13:30+05:30 aquib N: Steps 5-7 built, uncommitted. 5: lip-sync shots (clip.lipSync, Seedance, plan.vocalsUrl) open on no still; every face goes as a portrait asset; the singer is named by image number (skill lip-sync@1 replaces no-mouthing on them); the shot's slice of the vocal stem [startSeconds, +durationSeconds) is cut to MP3, stored on GCS (clip.lipSyncAudioUrl) and sent as reference_audio. EDIT_V2: singing shots play from frame 0, take no cut-in partner, never lend their tail; graphic layer skips them for split pairs. 6: Gemini watches each singing shot with its slice laid over (singer sings, sync >= 6, nobody else mouthing, same face/hair as photo); a fail is a lip_sync clip failure, so it gets the same one retake and keep-the-better-take; runs even where clip QA is off. 7: lipSync?: boolean on render + create-and-render (400: not Seedance, no asset keys, no heard words, typed lyrics, no vocal stem, voices not told apart); PATCH /render/:jobId/singers while in review; plan GET adds lipSync + singers (with lines) and clip lipSync/singer only on lip-sync renders. Song read gains optional vocals_url (stored as SongReadV1.vocalsUrl): needs JET-561; when it lands, bump SONG_READ_CACHE_V1 so cached reads pick up the stem. Iris side filed as JET-562.
2026-12-18T00:13:36+05:30 aquib N: First live lip-sync render (mvr_1797516753300_068dc8ce, GmjHindi-Song3): 2/5 shots sang, words off. Measured: the edit lays clips back to back from the audio window start, but clip 0 starts on the first downbeat (0.447 s), so every clip plays ~0.45 s before its startSeconds; the vocal slice was cut at startSeconds -> mouth 0.5 s early (clip 2 lands at 26.2 s, slice from 26.74 s). Fixes: slice cut at editStartV1 (window start + played seconds of earlier clips); Seedance sung prompt = one beat, steady camera, face to lens (was two beats + orbit + wind filler + 'beard and glasses' on a woman); writer told SINGS rows are simple; lip-sync renders cap shots at 8 s (probe only proved 5 s; these were 11 s); every sung shot sings except every 4th sung story shot (was only performance-lane shots, ~0.55). Pre-existing, not fixed: on every render the cuts land ~0.45 s ahead of the downbeats for the same reason.
2026-12-18T01:49:38+05:30 aquib N: Paused 2026-12-18 by the person: full render mv_1797536590266_bd6bo3 (20/23 singing shots, 18 passed the Gemini sync check) still did not land the lips on the words. Code committed (b2394fe, 4db58f0) and kept: dormant unless lipSync: true is sent; Iris hides the switch (JET-565). Video service: ensure() no longer called (no Demucs run just for the stem); stems still kept when the lyric read separates. Next time: measure per-shot offset (align.py) before more prompt work; dubbing fallback (JET-294) if Seedance cannot hold sync.
2026-12-18T13:04:16+05:30 aquib N: linked decision D-141 (Lip sync parked until we have a dedicated lip-sync model; code and requests kept)
2026-12-18T13:04:17+05:30 aquib N: Parked 2026-12-18 by the dev: lip sync waits for access to a dedicated lip-sync model (Seedance in sync 0-37% across 4 songs, see JET-566). Code stays (lipSync is opt-in, off by default); revisit then.
