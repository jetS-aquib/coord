---
id: JET-561
title: Keep the vocal stem from the lyric read and return its URL (for Seedance lip sync)
from: music-jetkreate-backend
to: video-processing-backend
filed_by: aquib N
status: approved
created: 2026-12-17T18:51:29+05:30
updated: 2026-12-17T19:15:12+05:30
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

—

## Thread
2026-12-17T18:51:29+05:30 aquib N: created ticket, status: - -> open
2026-12-17T19:15:12+05:30 aquib N: status: open -> approved
