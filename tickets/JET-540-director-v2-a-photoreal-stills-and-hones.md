---
id: JET-540
title: Director v2 A: photoreal stills and honest casting (one consistent person per character, no stereotypes)
from: music-jetkreate-backend
to: music-jetkreate-backend
filed_by: aquib N
status: approved
created: 2026-12-15T13:21:00+05:30
updated: 2026-12-15T16:11:36+05:30
decisions: D-134, D-136, D-137
---

## Request

Frames look unrealistic and casts are stereotyped or mix ethnicities (East Asian + Black features in one person). Fix at the root, no flags (no real users yet).

## Understanding

Prompt and model fixes only; API shape unchanged except an optional identity object on each plan.cast member (additive). No feature flags: per the dev's rule, flags are only for user-facing availability, and with no real users we change behaviour directly and compare old commit vs new. ASSUMPTION (dev did not answer yet): standard and hero stills move to gemini-3.1-flash-image (Nano Banana 2, image output ~2x lite); demo stays on lite. That is a catalog publish and easy to revert. 'De-stereotype' means: each character is one specific individual with a reason in the story; regional directors describe a range (modern to traditional), never mandatory props; region still decides who is cast unless the artist says otherwise.

## Plan

1. generateSceneImage: 'artistic' branch only for real art styles (reuse the isArtStyle check stillBriefV1 uses); everything else gets realismBriefV1.
2. Portraits, cast sheet and closing-still edits go through stillBriefV1.
3. Model catalog: render.still = gemini-3.1-flash-image for standard/hero; update D-023 with a superseding decision.
4. Cast identity: autoGenerateCast returns identity {ancestry, skinTone, age, face, hair, build}; castBlockV1 and the cast sheet write one labelled line per person, verbatim in every still and clip prompt; only the shot's own cast photos are sent.
5. songContextV1: castLook rewritten as one specific person; English + no locale gets an explicit choice from the story, recorded in the treatment as a casting reason; extras line carries the region.
6. directorsV1: rewrite punjabi-pop, bhojpuri, devotional voice/craft as ranges without mandated props; neutral example names.
7. Re-probe Omni 1.2 on 10 shots (scripts/rnd/omni12.ts) and record.
8. Tests: directorsV1.test.ts, prompt snapshot tests for the identity lines and the absence of 'Do NOT generate photorealistic' on photo styles.

## Reason

Audit (artifact 'Director v2 plan'): generateSceneImage adds 'Do NOT generate photorealistic' whenever style is not literally realistic/cinematic (thumbnails.ts:273); plan style is look-bible text so cast portraits (renderOrchestratorV1.ts:3241), the cast sheet every still copies (:3299) and closing stills (:3024) are told to be non-photoreal (since eed581f). Stills use gemini-3.1-flash-lite-image (aiModels.ts:28, D-023). songContextV1.castLook asks 'how people from here usually look'; director voices mandate turbans/pagri/thumkas/village; cast example names Maya/Kael/Elena; castBlockV1 joins all people in one sentence; extras name no region; every user photo goes into every still.

## Related files

src/services/ai/thumbnails.ts, src/services/render/renderPromptsV1.ts, src/services/render/renderOrchestratorV1.ts, src/services/render/songContextV1.ts, src/services/render/directorsV1.ts, src/services/ai/videoService.ts, src/config/aiModels.ts / model catalog

## Acceptance criteria

Same 3 songs (Hindi romance, Bhojpuri, English with US locale) on old commit vs new: portraits, cast sheet and 5 stills read as photographs; each person keeps one ethnicity and face across all shots; no turbans/village unless the song or request asks; vitest render suite passes.

## Test steps

—

## Thread
2026-12-15T13:21:00+05:30 aquib N: created ticket, status: - -> open
2026-12-15T13:22:00+05:30 aquib N: linked decision D-134 (Feature flags only gate user-facing availability; quality and prompt fixes ship directly)
2026-12-15T13:26:46+05:30 aquib N: status: open -> approved
2026-12-15T13:37:46+05:30 aquib N: linked decision D-136 (Standard and hero stills draw on Nano Banana 2; demo stays on lite)
2026-12-15T13:38:37+05:30 aquib N: Built in the tree (uncommitted). Files: thumbnails.ts, videoService.ts, renderPromptsV1.ts, renderOrchestratorV1.ts, songContextV1.ts, directorsV1.ts, aiModels.ts, catalogSeedV1.ts, renderCostV1.ts, RenderPlanV1.ts (+ tests). D-136 supersedes D-023. Wire: only optional cast fields identity/photoUrl; no iris or mobile change needed. Steps 7 (Omni re-probe) and the 3-song comparison wait on an OK to spend.
2026-12-15T14:13:41+05:30 aquib N: Dev's review of render mvr_1797322264491_0a4b3460: faces drift between shots, people oversized vs walls. Causes: (1) my shotPhotosV1 returned the plan's own array, the painter pushed the cast sheet onto it — characterImageUrls ended with the sheet 40x, every still drew against piles of six-panel sheets; (2) stills never saw the call-sheet portraits, only the sheet's tiny faces; (3) no scale rule outside wide shots; (4) location plates named no region (European alley). Fixed: copy, portraits (or the person's photo) of the shot's own cast as face refs on every render, sheet dropped as people ref when faces exist, scale rule in the photo brief and on character refs, region in location plates. Redraw of anchors 3/20 (scripts/rnd/jet540Redraw.ts) matches the portrait and sits at crowd scale. Still open: face drift inside an Omni clip (refs mode is batch 4, b4-07).
2026-12-15T16:11:36+05:30 aquib N: linked decision D-137 (Camera and light are chosen per shot from its action and place, within the director's own vocabulary)
2026-12-15T16:11:41+05:30 aquib N: Review of mvr_1797328277043 (D-137). (1) 'Same man twice' = clip 0 named nobody so all 5 cast were drawn, Rohan and Vikas both in red: shot-list shots naming nobody now draw no cast; cast prompt requires a different main colour/silhouette per person. (2) Walk-and-turn-back: clip 3 had no direction ('down the main lane'); clip 28 'dances backward' was classed in-place and end-pinned. Travel now covers 'dances down/along X', 'dances backward', and start-only prompts state direction from the move. (3) Moves kept unless they contradict the shot. (4) Stills get camera height/distance and a light plan; clips get a physicality line. Bhojpuri lens 28mm near stage -> 35mm at eye level. Redraw of anchors 0/3/7 and re-film of clip 3 confirm: no duplicate, true scale, side light with shadows, one-way travel.
