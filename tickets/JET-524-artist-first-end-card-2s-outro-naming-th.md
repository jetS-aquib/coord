---
id: JET-524
title: Artist-first end card: 2s outro naming the artist and jetkreate.app, in the existing finish/burn pass
from: music-jetkreate-backend
to: video-processing-backend
filed_by: aquib N
status: open
created: 2026-12-08T11:48:18+05:30
updated: 2026-12-08T11:48:18+05:30
decisions: 
---

## Request

Add an optional 2s end card to the final video: song title, '@artist' (or the artist's name) and 'video: jetkreate.app'. Optionally add a small corner mark for Free. It must be drawn in the existing finish or caption-burn encode, not a new encode. The music backend passes the text and a free/paid flag. docs/strategic-audit/15 §3 #4.

## Understanding

Assumptions: (1) the segment-concat request can take an optional end_card {title, artist, url, corner_mark} field; this is a contract addition, owned by video-processing-backend. (2) The card is appended after the last segment, with the master audio's tail faded or held. (3) No extra lossy generation: it goes into the burn pass's filter graph. (4) The music backend sends it behind a flag, under its own follow-up request.

## Plan

1. Contract: optional end_card on segment-concat (v2). 2. Render the card as a 2s colour source with drawtext, concat it in the burn filter graph, with audio fade-out. 3. Corner mark via overlay when corner_mark=true. 4. Golden test: duration +2s, audio length matches, no extra encode step. 5. Update the contract doc.

## Reason

Every export should carry us along, and artists share more when the card promotes them first. Today exports carry no branding at all.

## Related files

app/pipeline/stitch_pipeline.py, app/processors/ffmpeg/ffmpeg_engine.py, app/api/v2/routes/segments.py, .coord/contracts (video-processing-backend)

## Acceptance criteria

A render with end_card ends with a 2s card showing the artist first; without it, output is unchanged; the encode count is unchanged.

## Test steps

—

## Thread
2026-12-08T11:48:18+05:30 aquib N: created ticket, status: - -> open
