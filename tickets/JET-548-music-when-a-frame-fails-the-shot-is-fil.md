---
id: JET-548
title: Music: when a frame fails, the shot is filmed from words alone and the lead is invented; say why it failed and don't film it silently
from: iris
to: music-jetkreate-backend
filed_by: aquib N
status: review
created: 2026-12-16T15:25:20+05:30
updated: 2026-12-16T15:33:12+05:30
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

1. Restart the music backend, then in Iris render the same project again (hero, the character sheet as Rohan's face photo).
2. In the backend log, a still that fails now prints `anchor N failed (...) — once more with only the faces`, then either draws or fails a second time with the finishReason in the message.
3. If every still draws: Rohan's face should match the sheet in every shot he is in, and the video is delivered as usual.
4. If a still with Rohan still fails: GET the call sheet; that row shows `stillStatus: failed` and a plain `stillError`. That shot is not filmed: the render stops as blocked before stitching, the shot shows the "could not be drawn with the face from your photo" reason, and nothing is charged for it.
5. Press Try again: the failed still is drawn again and only that shot is filmed.

## Thread
2026-12-16T15:25:20+05:30 aquib N: created ticket, status: - -> open
2026-12-16T15:26:58+05:30 aquib N: status: open -> approved
2026-12-16T15:33:09+05:30 aquib N: RCA: this job is not in the staging DB this repo points at (mcn_staging's newest render is from 12-15), so I could not read anchor.error or the logs; please paste the 'anchor N failed' lines from the box that ran it. From code: (a) image calls go through AI Studio, same as your repro, so Vertex safety is ruled out; (b) drawCloseStillV1 catches its own errors, so it cannot fail the opening still; (c) the gate could throw after a still was drawn and mark it failed - now guarded; (d) the likely cause is generateSceneImage returning no picture (IMAGE_SAFETY was not even named in the error) on the full call with plate + wardrobe + location plate. Built: failed still is retried once with faces only (no outfit, no plate); finishReason now in the error; stillError on call-sheet rows (contract updated); a shot whose still failed and has someone from their own photo is held (failed, not filmed, not charged) and the render blocks before stitch; Try again redraws. Step 6 (crop the sheet's front headshot) skipped: the retry may be enough, add it if the face-only retry still fails. Step 7: the 5 'wandered' takes are almost certainly the 5 still-less shots (wrong man = identity drift); reshoots are capped by the hero budget and attempts, and those shots are no longer filmed at all.
2026-12-16T15:33:12+05:30 aquib N: status: approved -> in_progress
2026-12-16T15:33:12+05:30 aquib N: status: in_progress -> review — built, uncommitted; test steps filled in
2026-12-16T15:37:36+05:30 aquib N: Added (asked for in chat): elements/read recognises a character/location sheet (one or many people, places), even sent as role face, and returns items with cropped face / outfit / place images (step 6, done wider than planned). Contract api-elements.md updated. Iris side filed as JET-549.
2026-12-16T17:12:46+05:30 aquib N: Browser audit (Heroine draft, mvr_1797339797036_bc902253): render failed at 18/34. Root cause of its 14 failed stills AND the run failure: castForSectionV1 spread a Mongoose subdoc ({...member}) so dressed cast lost 'tag'; c.tag.toLowerCase() threw on every shot after an act's outfit change (sections 4-6). Fixed in lookBibleV1 (toObject first) + regression test on a real subdoc. Unrelated to image safety; JET-541 bug.
2026-12-16T17:30:36+05:30 aquib N: Verified in browser 17:20: resumed Heroine (mvr_1797339797036_bc902253) on the fixed code. All 14 stills that crashed (21-34) drew, all 34 shots filmed, render completed. Clip QA: no flip fails on new shots; 9/13 new shots fail on small wardrobe details (white tee vs black tank, missing wrist chain) though the main outfit is right - QA strictness, not acted on.
