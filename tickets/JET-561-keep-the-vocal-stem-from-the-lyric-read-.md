---
id: JET-561
title: Keep the vocal stem from the lyric read and return its URL (for Seedance lip sync)
from: music-jetkreate-backend
to: video-processing-backend
filed_by: aquib N
status: review
created: 2026-12-17T18:51:29+05:30
updated: 2026-12-17T19:21:19+05:30
decisions: 
---

## Request

Lip sync on Seedance (JET-560) needs the song's vocal stem: the probe showed Seedance sings only to the stem, not the full mix (D-138). The read already separates it with Demucs; keep it.

## Understanding

When the read separates vocals (USE_VOCAL_SEPARATION on), upload the vocals WAV as MP3 128k to GCS beside the other outputs and add vocalsUrl to the read/lyrics response. Additive: an absent field means no stem (separation off, or Demucs missing on arm64). Cached reads return the same URL. Assumption: staging has USE_VOCAL_SEPARATION on (D-073 relies on it); if not, this request also needs it switched on there. The music backend cuts each shot's slice from it itself; no new endpoint.

## Plan

1. lyric_extractor: after _extract_vocals_with_demucs, encode vocals to MP3 128k and upload via the existing GCS helper, keyed by the audio content hash.
2. Add vocalsUrl (optional) to the lyrics/read response model and the cached result.
3. Test: a read with separation on returns a vocalsUrl that downloads; off returns none.
4. Contract note in .coord/contracts if the read response is listed there.

## Reason

Seedance mouths 2 words then stops on the mix (2/10) and sings the whole line on time on the stem (9/10); JET-560 step 0, D-138.

## Related files

app/processors/lyrics/lyric_extractor.py, app/main.py (response model)

## Acceptance criteria

A song read with separation on returns vocalsUrl; the file is the vocal stem of the whole song; reads without separation are unchanged.

## Test steps

1. On staging (USE_VOCAL_SEPARATION=true), POST /api/v1/song-read with a song not read since this deploy. The 200 has `vocals_url`, and the log shows `[VOCALS] kept stem …/vocals/<sha256>.mp3`.
2. Open `vocals_url` in a browser. It plays the whole song with vocals only, and its length matches `duration_seconds`.
3. POST the same song again. `cached: true`, and `vocals_url` is a freshly signed URL to the same object that also plays.
4. With USE_VOCAL_SEPARATION=false (or a song whose stem was never kept), the read has no `vocals_url` key and is otherwise unchanged.
5. Offline: `.venv/bin/python -m pytest tests/test_song_read.py -q` passes, and the full suite (776) passes.

Notes: the field is `vocals_url` (snake_case, like every other song-read field), not `vocalsUrl` as written in the plan. The URL is signed per answer (GCS_SIGNED_URL_MINUTES, default 60), so fetch it when the read arrives and don't store it. The response model is in app/schemas/song_read.py, not app/main.py.

## Thread
2026-12-17T18:51:29+05:30 aquib N: created ticket, status: - -> open
2026-12-17T19:15:12+05:30 aquib N: status: open -> approved
2026-12-17T19:21:19+05:30 aquib N: status: approved -> in_progress
2026-12-17T19:21:19+05:30 aquib N: status: in_progress -> review — vocals_url on song-read (snake_case, signed per answer); stem uploaded wherever Demucs runs, keyed by mix sha256; contract updated; 776 tests pass
2026-12-17T19:39:50+05:30 aquib N: Local test refused lip sync: three gaps. (1) music backend SONG_READ_CACHE_V1 still 10, so cached reads never re-asked -> bumped to 11. (2) video service returned a cached read without looking for the stem, and songs transcribed before JET-561 never re-run Demucs -> vocal_stem.ensure() looks for the stem and separates once if missing, on cache hit and miss. (3) vocals_url is signed for 60 min but a plan waits in review longer -> music backend copies the stem to its own bucket when the read arrives (keepVocalsV1).
2026-12-18T01:49:38+05:30 aquib N: Lip sync paused (JET-560): song_read uses vocal_stem.url() again on hit and miss; ensure() kept for when lip sync returns. 28 song-read tests pass. Uncommitted in video-processing-backend.
