---
id: JET-539
title: Render reports Frames while it is filming: phase write race; fix server-side only, RCA + feasibility first
from: iris
to: music-jetkreate-backend
filed_by: aquib N
status: review
created: 2026-12-15T12:27:07+05:30
updated: 2026-12-15T12:43:18+05:30
decisions: D-133
---

## Request

Seen in iris on 2026-12-15 (render mv_1797314557492_pbweny, one of three renders started at once on three accounts): the render was clearly filming (footer 66% done, about 21 of 34 shots finished, clips playing), but the poll kept reporting the Frames phase, so iris showed "Drawing the frames · 35 of 35" with Frames current on the stage rail and a Pause button. music-jetkreate-mobile reads the same fields and would have shown "Setting the look. 35 of 35 key frames." on Frames.

Ask: make the state payload never report a phase behind the work the plan shows, so every client (iris, mobile, web, and mobile builds already installed) shows the right step WITHOUT any client change.

Suspected cause (verify it, do not take it on trust), src/services/render/renderOrchestratorV1.ts:
- ~2713 Promise.all runs renderAnchorsV1 and renderClipsV1 at the same time (JET-296).
- ~2870 renderAnchorsV1 starts with setPhase(plan, 'anchoring').
- ~3458 renderClipsV1 calls setPhase(plan, 'rendering') once, memoised (filming ??=), so it is never written again.
- ~5516 moveStatusV1 does a plain $set guarded only by the lease and stopped state, not by phase order: the last write wins.
- ~5481 anchorReadinessV1 treats a still that is already drawn as ready immediately, so on a resume / lease takeover / restart with some stills drawn, a shot can start at once and the two setPhase writes race. If 'anchoring' lands last, status stays anchoring and stage stays drawing_frames until 'verifying'.
- renderStageV1.ts stageSummaryV1 passes the stored stage through even when plan.clips show shots generating or done.
- ~5551 setStageV1 is an unguarded $set (no lease, no status filter).

Candidate fixes (only after the RCA confirms them; see Plan):
1. Phases only move forward: moveStatusV1/setPhase must not move a render to an earlier phase. A write skipped BECAUSE the run is already further along must return success (true), not false: today false means "stopped", and returning it would make renderAnchorsV1 quit drawing stills.
2. Correct the values when building the response: in the state payload (~2506) and the project-list progress (~722), if any clip is generating/regenerating/done/refused and status is 'anchoring' or 'previewing', send status 'rendering' and stage 'filming' with the filming counts. It must be STATUS AS WELL AS STAGE: iris keys off stage, but mobile's status line switches on status (music-jetkreate-mobile src/lib/generation.ts ~1557). This also fixes renders already stuck in this state.
3. Optional: route setStageV1 through the same lease/status guard.

## Understanding

Both apps only display what the poll sends: status and stage (plus stageCount/stageTotal, clipsDone/clipsTotal, clips[]). The bug is the server reporting an earlier phase than the plan's own clips show, after two concurrent setPhase writes land out of order. If the server always reports the furthest phase the work has reached, every client is right with no change.

Assumptions, all to be CHECKED in the RCA, not assumed:
- A1. The race is the cause. I could only read code, not logs or the database. The trigger I suspect (a resume or lease takeover with stills already drawn) is unconfirmed; a fresh run looks safe on paper because the 'anchoring' write is awaited before any still is drawn.
- A2. No client treats 'anchoring' vs 'rendering' differently in a way that breaks if the server reports 'rendering' earlier than it does today (pause/resume/stop gates, poll stop rules, the call sheet, edits/rerender 409 rules, credits).
- A3. Every value the fix sends is already one clients know: 'rendering' and 'filming' exist today. No new field, no removed field, no new enum value, no shape change.
- A4. Server-side action gates (pause/resume/stop/edit/rerender) that read status still behave when the wire status is corrected but the stored one briefly lags, or the corrected status must be what those gates read too.

Hard constraint from the requester: if ANY of this needs a change in iris, music-jetkreate-mobile, music-jetkreate-web or music-jetkreate-frontend, or could change behaviour for a live app consuming these APIs (including old installed mobile builds), do NOT implement. Report and stop.

## Plan

PHASE 0: READ-ONLY RCA AND FEASIBILITY. NO CODE CHANGES IN THIS PHASE. This phase is mandatory and gates everything after it.
1. Confirm the cause: in logs and the stored RenderPlanV1 for mv_1797314557492_pbweny (and its jobId), find the status/stage history, any lease takeover / reclaim / resume, and the order of the 'anchoring' and 'rendering' writes. Write down CONFIRMED / NOT CONFIRMED / OTHER CAUSE, with evidence.
2. Reproduce it in a unit test against moveStatusV1/setPhase (two concurrent writes, anchoring landing last). The test must fail on today's code.
3. Consumer audit: grep every live consumer of the state payload and project-list progress (iris apps/iris, music-jetkreate-mobile, music-jetkreate-web, music-jetkreate-frontend; contract .coord/contracts/api-music-videos.md) for every read of status, stage, stageCount, stageTotal. For each, say whether reporting 'rendering'/'filming' while stills are still being drawn changes its behaviour. Include server-side gates that read status (pause/resume/stop/edits/rerender/STUCK_STATUSES/alerts/clock timings).
4. Post the findings with coord note on this request: cause verdict, consumer table, and a GO / NO-GO.
5. STOP if: the cause is not confirmed; any consumer needs a change; any field, enum value or response shape would change; or old mobile builds would behave differently in any way other than showing the correct step. Then say why in a note and wait for the requester. Do not proceed "with a small client tweak".

PHASE 1: ONLY IF PHASE 0 IS GO, AND ONLY WITH NOTHING BUT music-jetkreate-backend CHANGED
6. Fix 1: phases only move forward in moveStatusV1/setPhase; a skip because the run is already further along returns true.
7. Fix 2: correct status+stage (and counts) at read time in the state payload and the project-list progress.
8. Fix 3 (optional): setStageV1 through the same guard.
9. Tests: the race test from step 2 passes; stageSummaryV1/read-time tests for anchoring+clips -> rendering/filming; existing render and stage tests unchanged and green.
10. Contract: update api-music-videos.md only to add the guarantee (reported phase never trails the work); no shape change. Add a decision record.

## Reason

Users saw 'Drawing the frames' with clips playing at 66%; the same stale fields hit mobile. A server-only fix also covers mobile builds already installed, which no client change can reach.

## Related files

src/services/render/renderOrchestratorV1.ts, src/services/render/renderStageV1.ts, src/services/render/renderStageV1.test.ts, .coord/contracts/api-music-videos.md

## Acceptance criteria

- Phase 0 findings are posted as a coord note with a clear GO/NO-GO before any code changes.
- No file changed outside music-jetkreate-backend. No new, renamed or removed field or enum value in any response.
- While any clip is generating or done, the state payload never reports status anchoring/previewing or stage drawing_frames.
- A late 'anchoring' write can no longer overwrite 'rendering'; a skipped backwards write does not stop the run.
- Existing iris and mobile builds show Film (not Frames) during an overlapped run, with no client release.
- Pause/resume/stop/edit behaviour unchanged for live clients.

## Test steps

1. Automated: `MONGO_TEST_URI=mongodb://localhost:27017 npx vitest run src/services/render/renderPhaseRaceV1 src/services/render/renderStageV1`. All pass (the two race tests fail on the code before this change).
2. Stuck render, read-time fix: on a local plan, `db.renderplanv1.updateOne({jobId:'<id>'},{$set:{status:'anchoring',stage:'drawing_frames'}})` while at least one clip is `done`. Then GET `/api/v1/music-videos/render/<id>`: `status` is `rendering` and `stage` is `filming`, with `stageCount` = shots done. Open it in iris: the rail shows Film, and the Pause button is still there.
3. Same plan, project list: GET `/api/music-videos`. The item's `renderStatus` is `rendering`, `progress.stage` is `filming`, and the iris home card says Filming.
4. Not touched: set `status:'previewing'` on a plan with done clips. The payload still says `previewing` / `drawing_frames`, with no Pause button. A fresh render still shows Frames until its first shot starts, then Film.
5. Pause, resume and stop on a running render behave as before (iris and an installed mobile build).

## Thread
2026-12-15T12:27:07+05:30 aquib N: created ticket, status: - -> open
2026-12-15T12:27:23+05:30 aquib N: status: open -> approved
2026-12-15T12:31:09+05:30 aquib N: PHASE 0 RCA (read-only, no code changed). VERDICT: NO-GO for now — the mechanism is confirmed in code, but the trigger for this render is NOT confirmed, and the request says stop in that case.

CAUSE
- Mechanism CONFIRMED (code): moveStatusV1 (renderOrchestratorV1.ts:5516) is a $set filtered only by lease + not paused/cancelled, so the last write wins. setPhase('anchoring') (2870) and the memoised setPhase('rendering') (3458) can both be in flight inside the Promise.all at 2713. If anchoring lands or resolves last, the stored status stays anchoring and the stored stage stays drawing_frames. Nothing else writes status/stage until 'checking' (3473, once every shot is in) or verifying. That matches 21/34 shots done showing Frames 35/35.
- When both writes can happen: only when some stills are already drawn and renderAnchorsV1 still has work to do. anchorReadinessV1 releases drawn stills at once. Two ways this happens: (a) resume / restart / lease takeover with some stills drawn; (b) every opening still drawn but closing stills still owed under shotPins/motionPins (owesClose, 2868). On a fresh run it is safe: the anchoring write is awaited before any still settles.
- Ordering: anchoring is sent first, and rendering is sent at least one findOne round trip later (stoppedSince). So anchoring landing last needs an out-of-order Mongo completion. That is possible (pool, write-conflict retry under load: three renders at once) but uncommon. This is why I won't call it confirmed without the data.
- NOT CONFIRMED for mv_1797314557492_pbweny: it is not in local Mongo (I checked every local DB), and I have no access to the DB/logs of the backend iris was using.
- How to confirm: on that DB, db.renderplanv1.findOne({musicVideoId:'mv_1797314557492_pbweny'},{status:1,stage:1,'timings.resumed':1,'timings.phases':1,'anchors.status':1,'clips.status':1,'clips.closeAnchor.imageUrl':1}). Plus the server log for its jobId: 'is leased by', 'lease lost', 'timing:'. CONFIRMED if status=anchoring while clips are done/generating AND (timings.resumed=true OR closing stills were owed).
- Side finding (not verified, not in scope): in case (b), a shot's lane waits only for its OPENING still (shotPins skips stillReady(index+1)), so a shot can start before its own closing still is drawn.

CONSUMER AUDIT (reporting rendering/filming instead of anchoring/drawing_frames)
- iris render-phase.ts: renderStep checks stage first, so filming gives step 3 (Film). PAUSABLE has both anchoring and rendering, so the Pause button is unchanged. The home card label (renderStatusLabel) reads renderStatus: Drawing frames becomes Filming. Display only.
- mobile generation.ts: canPause has both, so unchanged. The ~1557 status line: 'rendering' already narrates key frames still being drawn (JET-296/297), so it was built for this overlap. Home index.tsx ~314: FRAMES becomes FILMING n/m. Display only, and old builds behave the same way.
- music-jetkreate-web, music-jetkreate-frontend: no reference to anchoring/drawing_frames/previewing.
- Server: PAUSABLE/WORKER/STUCK_STATUSES all list both statuses. No route compares status to 'rendering' vs 'anchoring'. Gates are unaffected.
- No field, enum value or shape change is needed. NO client change is needed.

TWO CORRECTIONS TO THE PLANNED FIX (for whenever Phase 1 goes)
1. Fix 2 must NOT rewrite 'previewing'. A preview run never films, and previewing is not pausable while rendering is. On a re-preview of a render with done clips, iris/mobile would show Pause, and the server would reject the pause. So rewrite only 'anchoring', and only while a clip is generating, regenerating, done or refused.
2. The project list must correct renderStatus as well as progress.stage. iris's home card label reads renderStatus (latestRenderStatesV1 ~713).
Also: setPhase must skip markPhaseV1 on a backwards move, so timings stay right.

Step 2 (failing race test) is not written: it needs moveStatusV1 exported plus a Mongo test DB, which is a production change. I'll write it first thing in Phase 1.

NEXT: send me the plan doc/log lines above (or tell me to treat the code mechanism as enough), and I'll proceed with Phase 1 including the two corrections.
2026-12-15T12:39:23+05:30 aquib N: Requester (aquib N): no access to staging DB or logs, so the trigger cannot be confirmed. Proceed with backend-only changes that are safe for installed mobile builds. Scope: (1) a late 'anchoring' write can no longer overwrite a later phase, and the skip does not stop the run; (2) at read time, anchoring with any shot started/done reports status rendering + stage filming on the state payload and the list's renderStatus/progress. 'previewing' is untouched. setStageV1 guard skipped (optional).
2026-12-15T12:42:55+05:30 aquib N: linked decision D-133 (Reported render phase never trails the shots; fixed server-side only)
2026-12-15T12:43:18+05:30 aquib N: status: approved -> in_progress
2026-12-15T12:43:18+05:30 aquib N: status: in_progress -> review — Implemented backend-only (D-133): forward-only anchoring write + read-time status/stage correction. previewing untouched, no new fields/values, no client change. Race test fails on old code, passes now. Uncommitted.
