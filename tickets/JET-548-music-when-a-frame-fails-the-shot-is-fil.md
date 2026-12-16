---
id: JET-548
title: Music: when a frame fails, the shot is filmed from words alone and the lead is invented; say why it failed and don't film it silently
from: iris
to: music-jetkreate-backend
filed_by: aquib N
status: approved
created: 2026-12-16T15:25:20+05:30
updated: 2026-12-16T15:26:58+05:30
decisions: 
---

## Request

Render mvr_1797409539408_9874e8cd (mv_1797409539408_m5cs6c, hero, Rohan): the person gave a character sheet (1024x1024 PNG, multi-view, Chinese labels, 'Made with jetkreate' badge) as a face photo. 5 of 7 opening stills failed (shots 0,1,3,4,6) - exactly every shot with @image1, the photo-cast man; both @image2-only shots drew. Those shots were filmed with no start frame, so each one invented a different man (one is European-looking). Crew log also says 'Watched the middle of 7 takes, 5 of them wandered', yet only 1 was reshot and the video was delivered.

## Understanding

1) anchor.error is stored (renderOrchestratorV1 ~L3156) but no endpoint returns it, so the real failure is only in your logs/DB for this job. 2) My standalone repro (same reference text, sheet + Ananya portrait, gemini-3.1-flash-image on AI Studio) drew the right man fine, so the sheet alone is not the cause; suspects are the extra wardrobe/plate images in the real call, Vertex safety on a real-looking person, durableUrl, or drawCloseStillV1 throwing inside the same try and marking an already-drawn anchor failed. Guessing - please confirm from logs. 3) Assumes clip filming falls back to text-only when anchors on both sides fail (L4114 comment) - this is what produced the invented faces.

## Plan

1. RCA from logs for anchors 0,1,3,4,6 of mvr_1797409539408_9874e8cd; note the cause in the thread.
2. Fix that cause (if it is the close still, keep the opening still as done when only the close fails).
3. Add stillError (short, human-readable) to call-sheet rows next to stillStatus.
4. Before filming, retry a failed still once (e.g. without plate/wardrobe, or with the cast portrait instead of the raw photo).
5. A shot whose still still failed and that has a photo-cast person: hold it (needs-you) instead of filming it from words; never charge it silently.
6. Optional: when elements/read sees a multi-view character sheet as a face, use its front headshot crop as the face photo.
7. Look at why 5 'wandered' takes produced only 1 reshoot.

## Reason

The person's own face is the point of the feature; a failed still today degrades silently into a random actor and is charged as a normal shot.

## Related files

src/services/render/renderOrchestratorV1.ts, src/services/render/callSheetV1.ts, src/services/render/referencesV1.ts

## Acceptance criteria

Re-run with the same sheet: no failed stills, or each failed row shows stillError and its shot is not filmed without a still; the lead's face matches the sheet in every shot he is in.

## Test steps

—

## Thread
2026-12-16T15:25:20+05:30 aquib N: created ticket, status: - -> open
2026-12-16T15:26:58+05:30 aquib N: status: open -> approved
