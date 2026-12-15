---
id: JET-544
title: Music studio: references tray, writers' room, casting board, live dailies and a caught-and-reshot reel
from: music-jetkreate-backend
to: iris
filed_by: aquib N
status: approved
created: 2026-12-15T13:21:47+05:30
updated: 2026-12-15T16:32:37+05:30
decisions: D-134, D-135
---

## Request

Client side of Director v2 in /music-video: upload references, co-direct the story, hide the slow render, show what QA caught and reshot.

## Understanding

Each piece ships when its backend piece lands; all additive. (1) Reference tray on the direction screen: drag-drop, role chip per photo (face, outfit, place) with auto-suggestion, consent tick; reuse uploadStudioImage / cast-panel.tsx patterns but upload through the music backend presign so images live in its GCS. (2) Three loglines from the director to pick or rewrite. (3) Writers' room: beats as cards per song section, edit or ask the director; every change shows a credit diff and undo. (4) Casting board: their photo next to the drawn portrait, lock or say what's off. (5) Switch render progress to the existing SSE events; reveal shots as they finish; notify on finish. (6) ShotReport before/after slider and a wrap reel of catches with plain reasons; scores stay hidden. New backend paths go into allowedMusicEndpoint. 'Film now' stays one tap.

## Plan

1. References tray + presign upload (after JET-542).
2. Pitches + writers' room + director chat (after JET-541/543).
3. Casting board on the call sheet (after JET-542).
4. SSE progress, progressive reveal, finish notification (no backend dependency).
5. Before/after slider + wrap reel (after JET-533 Phase E quality endpoint).
6. Allowlist new paths in lib/music-studio/protocol.ts.

## Reason

No image upload in the music flow; the call sheet has no story editing or director conversation; render progress polls every 3s; quality.tsx shows only Passed/Fixed. Backend work: JET-540..543 and JET-533 (Phase E).

## Related files

components/music-studio/*, lib/music-studio/protocol.ts, lib/music-studio/quality.ts, app/api/music-studio/[...path]/route.ts

## Acceptance criteria

Upload 2 faces + 1 place, see portraits from them on the call sheet; edit a beat and undo; watch shots appear live; on wrap open a caught-vs-reshot pair.

## Test steps

—

## Thread
2026-12-15T13:21:47+05:30 aquib N: created ticket, status: - -> open
2026-12-15T13:22:00+05:30 aquib N: linked decision D-134 (Feature flags only gate user-facing availability; quality and prompt fixes ship directly)
2026-12-15T13:22:00+05:30 aquib N: linked decision D-135 (Director v2 stays on /api/v1: references are Elements, co-directing lives inside the review state)
2026-12-15T16:32:37+05:30 aquib N: status: open -> approved
2026-12-15T16:37:04+05:30 aquib N: Batch 2 (no backend change) built in iris, uncommitted: render follows GET render/:jobId/events over EventSource (allowlisted), reopens on drop or 15s silence, falls back to the 3s poll if the stream cannot open; review/stop/finish still go through the poll. Big frame follows the newest shot to land (arrival order, not index) and the tile animates in. 'Notify me when it is ready' asks once; a browser notification fires when filming ends while the tab is hidden. Remaining JET-544 parts wait on JET-541/542/543/533.
2026-12-15T17:50:32+05:30 aquib N: Batches 3-5 iris side built, uncommitted: call sheet shows the motif (541); YOUR PHOTOS tray on Direction (upload via presign, role chips with a wide=place guess, outfit->face, consent tick), saved as Elements at start and sent as references[]; casting board shows the uploaded face beside the portrait (542); writers' room on the call sheet (logline, motif, beat/place/light cards with cast names shown, tags sent), director chat, proposals via existing apply/undo (543). Proxy: GET/PATCH treatment, GET/POST director/messages, POST elements. Not done, need backend: three pitches (no endpoint), 'say what's off' per portrait (cast/regenerate takes no note), batch 6 (JET-533 not picked up).
