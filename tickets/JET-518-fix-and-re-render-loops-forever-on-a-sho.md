---
id: JET-518
title: Fix and re-render loops forever on a shot Omni fails with no reason
from: music-jetkreate-backend
to: music-jetkreate-backend
filed_by: aquib N
status: approved
created: 2026-12-07T18:56:33+05:30
updated: 2026-12-08T15:05:04+05:30
decisions: 
---

## Request

Tapping 'Fix and re-render' on shots 21 and 34 of mvr_1796649167328_40be4d85 never works.

## Understanding

Treat Omni 'generation failed: {}' (no reason given) as no_video, the existing silent-filter cause: the app then explains it and the blocked gate asks for a reworded suggestion. In fixClipsV1, a shot whose last failure was no_video gets its opening still redrawn even when the words are unchanged. A failed: with a real error body stays 'error'. Assumption: the empty-error failure is deterministic like 'No video content'; the render shows it (two shots, every retry), and 33 other orbit shots succeeded, so it is these inputs, not the camera move.

## Plan

1. failureCauseV1: 'generation failed: {}' -> no_video.
2. fixClipsV1: restill when words changed OR last cause is no_video.
3. Tests for both causes.
4. Re-run the fix on the stuck render.

## Reason

Omni returns status failed with error {} for those two shots on every attempt. failureCauseV1 only knew 'No video content' as a silent drop, so this was labelled a plain error: the app says re-rendering usually works and suggests the original words. fixClipsV1 only redraws the still when the words change, so each tap re-sent the identical still and words and failed identically.

## Related files

src/services/render/renderOrchestratorV1.ts, src/services/render/renderV1.test.ts

## Acceptance criteria

A shot that failed with failed: {} shows the silent-filter explanation and a reworded suggestion; tapping fix without editing redraws its still; the stuck render completes or fails with a new still.

## Test steps

1. Restart the backend. 2. On the stuck render, edit one word in each of shots 21 and 34 (their stored cause is from before the fix), tap Fix and re-render. 3. Backend log shows 'redrawing 2 still(s)' and the two shots render; the video stitches. 4. If one fails again with failed: {}, the screen now says it was a silent filter and offers a reworded line; tapping fix again (even unedited) logs a redraw.

## Thread
2026-12-07T18:56:33+05:30 aquib N: created ticket, status: - -> open
2026-12-08T15:05:04+05:30 aquib N: status: open -> approved
