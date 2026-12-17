---
id: JET-557
title: Prompts per provider: one shot intent, Omni/Seedance/Nano Banana builders, remove prompt conflicts
from: music-jetkreate-backend
to: music-jetkreate-backend
filed_by: aquib N
status: approved
created: 2026-12-17T12:04:19+05:30
updated: 2026-12-17T12:05:32+05:30
decisions: 
---

## Request

Tune prompts per provider from official docs and practitioner research, and remove the steps in our pipeline that contradict or override each other, so Omni output is client-presentable.

## Understanding

Plan approved by the user 2026-12-17 (~/.claude/plans/precious-splashing-dewdrop.md). Clients own their artists' faces. Omni decides how to use a single image unless told (task field); takes up to 6 face references; defaults to multiple shots; wants short motion-only text with a start image. Nano Banana wants labelled references by role and positive phrasing; end frames should be edits of the start frame. Seedance wants an index-bound timeline prompt and refuses real faces unless authorized. Assumption: probes (spend approved, ~Rs 1,500-2,500) run first using the face photos already uploaded in earlier test renders, and decide the identity route.

## Plan

1. Probes on live APIs (Omni task field, refs+frames, recognizable-face block; Seedance face first_frame, ref mode; NB2 vs NB3).
2. ShotIntentV1 + omniClipPromptV1, seedanceClipPromptV1, stillPromptV1 in promptBuildersV1.ts, tagged by skill.
3. Conflict fixes: closing still as true edit, locked camera on pinned clips, no identity paragraphs or off-screen people in clip text, positive phrasing, fallback paths rebuilt from frames sent, pin-aware QA correction, place-only plate brief, generateSceneImage modes, no quoted lyrics or real names, sanitize small-diff only.
4. Identity route per provider from the probes.
5. Golden-set old vs new.

## Reason

A fresh local render after Director v3 still could not be shown to a client; research found 16 internal prompt conflicts and that our prompts break each provider's documented rules.

## Related files

src/services/render/promptBuildersV1.ts, renderOrchestratorV1.ts, renderPromptsV1.ts, cinematographyV1.ts, frameGateV1.ts, clipCheckV1.ts, promptSafetyV1.ts, src/services/ai/omniVideoService.ts, src/services/ai/thumbnails.ts, scripts/rnd/

## Acceptance criteria

Builder unit tests with word caps; no identity paragraphs/negative-priming strings in prompts; probe table on the request; fresh render with real face photos compared to mvr_1797428425829_6192a21f. Must not break the TestFlight mobile build: API additive only.

## Test steps

—

## Thread
2026-12-17T12:04:19+05:30 aquib N: created ticket, status: - -> open
2026-12-17T12:05:32+05:30 aquib N: status: open -> approved
2026-12-17T12:12:13+05:30 aquib N: Step 1 probes done (scripts/rnd/jet557Probes.ts, render mvr_1797341569218_87d55d17, @image1 = real front photo, 2 shots, ~$6.5 spent). Outputs + contact sheets: scratchpad p557/ (sheet_s0, sheet_s3, sheet_face, sheet_stills).
| Probe | Result |
| Seedance: real-face still as first_frame (x2) | REFUSED 'may contain real person' |
| Seedance: face photo as reference_image | REFUSED same |
| Seedance: still as reference_image ('Image 1 is the first frame') | REFUSED same |
| Omni: face photo only, task reference_to_video | accepted, good likeness (not blocked as recognizable; he is not a public figure) |
| Omni: start only, with vs without task image_to_video | both open on the still, no visible difference |
| Omni: start + face ref, no task | opens on still, holds face, 0 cuts. Best route |
| Omni: start + face ref, task image_to_video | WRONG: face photo used as the final frame, clip ends in his office (2/2) |
| Omni: start + end + face ref | accepted (refs combine with frames) but s0 no longer opened on the still |
| NB2 vs NB3, labelled face + place refs | both hold the face; NB3 ~2x slower (29-32 s vs 15-17 s), dropped the outfit once; NB2 too once. No clear winner |
Caveat: this render was start-only, so anchors[i+1] is the next shot's still; the both-frames probes were cross-shot morphs and do not test same-shot pins. Vision judge scored everything 7/10, useless; read by eye.
Decisions for step 4: Omni = send face photo(s) as references beside the start frame, NO task field, role of each image in words. Pinned clips: do not add face refs (third image loosens the opening pin) until a same-shot pin probe says otherwise. Seedance: off for real-face renders; asset:// authorized-person flow needs its own request. Stills: stay on NB2.
2026-12-17T12:24:04+05:30 aquib N: Steps 2-4 built, uncommitted. New src/services/render/promptBuildersV1.ts: ShotIntentV1 + omniClipPromptV1 / seedanceClipPromptV1, chosen by the clip adapter; renderOneClipV1 and salvage build from what is actually sent. Omni gets the shot's own face photos (<=2 people) after the start frame, no task field; never beside two frames (probe). Stills: generateSceneImage takes optional {mode, labels, sceneLabel} (v0 unchanged): references numbered with a job ('Image 2: the face of the man...; use it for this face only', outfit 'not a person'); closing still is a true edit (opening still = Image 1, short edit ending 'Keep everything else exactly the same', no photo brief); portraits/cast sheet/plates raw, no storyboard wrapper; plates get a place-only realism brief. Conflicts fixed: 1,2,4,5,6 (one lens/light when the shot has its own),7 (still redraws via positiveCorrectionV1),8 (absent line = 'Only X is in this shot'; mouths-closed positive),9 (salvage text-only, end frame only with a real start),10,11,12 (QA correction told about pins),13,14,15/identity (no @tag->paragraph in clip text; absent people 'someone just out of frame'; JET-553 entrance dropped on a filmed frame),16 (roles not names, quoted lyrics stripped),17 (sanitize rewrite must keep >=60% of words). Also: director's movement line no longer repeated per clip (shot list already written in it; it contradicted shots). Seedance + face photo refused at render start with a 400 (probe: 4/4 refused). Dry run on mvr_1797428425829_6192a21f: avg clip prompt 227 -> 114 words. Tests: typecheck clean, suite = baseline (12 posthog + 1 captcha). Not done: step 5 (golden set + fresh render with a real face), needs paid renders.
2026-12-17T12:40:42+05:30 aquib N: Step 5 golden set (re-film with new stills+prompts, old takes stashed, undo works): face render mvr_1797341569218_87d55d17 edit_aa5c6d95 (17 shots), local mvr_1797428425829_6192a21f edit_9ca9e7b1 (14). By eye: his face holds in every new shot (glasses/beard/shirt), wardrobe slip on shot 9 fixed, local missing_legs fixed; scene cuts 0->0 on face render, 0->1 on local (shot 1, a tracking shot). Regressions found: (a) shot 15 (cloth only) got feet/breath physicality and a stranger walked in -> fixed (no physicality when nobody is in the shot), verified on re-film; (b) clips pinned at both ends come back with a frozen background (QA frozen 0->4): the closing still is now a near-exact edit of the opening still, so Omni holds the background. Switching pinned camera from 'locked off' to 'gentle handheld' did not help (re-film: still 4/4 frozen). Clip QA 'panels' flags on local 1/8/10/13 look false by eye (single full frame). Open question for the user: drop the end pin on in-place shots (start frame + face photo, the probe's best route) or go back to a freshly drawn closing still. Spend so far for step 5 ~USD 15-18 (estimate).
2026-12-17T12:50:24+05:30 aquib N: Option 1 (user OK): under motionPins no shot gets a closing still or end pin now; every shot films from its start still (+ face photo on Omni). needsCloseStillV1/endPinUrlV1 changed, pin test updated. Re-film shots 0,6,11,15 of mvr_1797341569218_87d55d17: all four move again by eye (camera moves around/along him, clouds and grass move, push-ins reveal the river), face holds, no stranger in 15. Clip QA still says 'frozen' on 6 and 15, false by eye; 'continuity' flags unchanged from old takes. Final: https://storage.googleapis.com/jetkreate/project_live/video-synthesis/411c1ae46ee4479aa24522c74485981e/final.mp4. Suite = baseline.
