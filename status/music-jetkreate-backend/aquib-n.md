# music-jetkreate-backend — aquib N

- **Current task:** JET-572 director studio built, uncommitted (directorSpecs bundle, reference videos, proposals, test renders, /api/admin/directors); video measurement moved to video-processing, filed JET-577 (waiting on approve). JET-573 committed 94555f0. JET-571 committed a70aef1 (6 photos in local DB + bucket; more Bhojpuri photos and Heroine re-render pending). JET-533 committed 1c2983a + 24b7e55. JET-575 ready for QA + locations screens (own session). Next: JET-572. Before that: v3 Phase 0 committed 46bf05d (pipeline by layer, src/providers with clip capabilities, tests per layer). Filed: JET-566 av-offset, JET-567 hard cuts + finishing (both video-processing), JET-568 lip sync v2, JET-569 soul, JET-570 iris studio UX; D-139, D-140. All waiting on approve. Tracker artifact F2MVuY5VZ8Vk2yoshic23J batches 14-20. Before that: JET-560 lip sync PAUSED (code kept, dormant; Iris hides the switch, JET-565 waiting on approve). Committed: JET-563 4a78099 (first shot holds the lead-in, cuts on downbeats), JET-560 4db58f0. Next: JET-564 (cast fits the voice's gender, approved). Video service JET-561 changes uncommitted there. Before that: JET-560 (lip sync on Seedance, opt-in, right singer per line) go: step 0 probe PASSED with the vocal stem (9/10; mix 2/10; start frame + audio refused) -> D-138. Needs the stem kept by the video service: JET-561 filed, waiting on approve. Steps 1-4 committed b2394fe; steps 5-7 built, uncommitted (audio slice + reference_audio, sync QA, lipSync API + PATCH singers). Iris side filed JET-562. Waiting on you: commit, approve JET-561 (vocal stem) and JET-562 (Iris), then a live lip-sync render. JET-559 committed d7b9ade, live render passed. Before that: JET-559 (own face on Seedance via temporary BytePlus portrait asset) built, uncommitted; needs coord approve, backend env keys, then a Seedance render with a face photo. Before that: JET-557 (prompts per provider) go: steps 1-4 built, uncommitted (promptBuildersV1.ts, labelled still refs, 17 conflict fixes). Next: step 5 paid comparison render, needs your OK. Before that: JET-555 + JET-556 built, uncommitted (backend + iris): prompt parts tagged skill@version, writer prompts saved, Seedance cast references, Iris video model picker. JET-554 committed 63a6cc2. Waiting on you: commit (backend; iris JET-549 and JET-556 separately), PostHog advanced-models + model-seedance-2-5 for GMJ, then the fresh render. Lip sync (JET-294) not started. Before that: JET-554 (Director v3 phase 3) built, uncommitted: shot craft always on (flag removed), open on a hook in 3 s, hook-line shots are hero shots; script writer stays off (D-082). JET-553 committed e60a28c. Waiting on you: commit JET-554, approve JET-555. Before that: JET-553 (Director v3 phase 2) built, uncommitted: people cap per shot size, entrances, scene stills drawn from the first, wardrobe redraw, flawed shots named. JET-552 committed bf0d381. Before that: JET-552 (Director v3 phase 1) built, uncommitted: moving backgrounds, outfit-per-act fix, one plate per place, frozen-background QA. Re-film ran (21 still frozen with old stills; full test deferred to end). Waiting on you: commit JET-552, approve JET-553. Before that: Director v3 re-plan filed, waiting on approvals: JET-552 (moving backgrounds + outfit-per-act fix), JET-553 (cast cap + continuity), JET-554 (hook, arc, edit), JET-555 (skills as modules), JET-556 (iris Seedance picker); lip sync last on JET-294. JET-548/551 still uncommitted. Before that: JET-551 built, uncommitted, waiting on your approval: clip QA now watches each shot as video for a front/back body flip, confirmed by a 0.3 s frame pair (caught mv_1797417149897_0qbvhq shot 0, 0 false fails in 64 shots). Before that: JET-548 built (+ sheet uploads: elements/read returns cropped items per person/outfit/place; Iris side filed as JET-549, needs approve), uncommitted, handed back (failed still retried with faces only; own-face shot with no still held, not filmed; stillError on call-sheet rows). Waiting on you: the 'anchor N failed' log lines from the box that ran mvr_1797409539408_9874e8cd (not in mcn_staging), a re-render, commit. Before that: JET-541/542/543 committed (c689f11, not pushed) incl. reference photos read by Decisions, director casts around one face, POST /api/elements/read. Iris UI asked for in JET-545 (needs approve). Waiting on you: push; approve JET-545; a test render with one face + one place. Before that: JET-540 (batch 1, real faces) built, uncommitted: stills told to be photographs again (generateSceneImage art branch only for real art media), closing stills get the photo brief, cast has one fixed identity per person leading every description, one labelled line per person, only the shot's own photos sent, extras carry the region, regional voices as ranges, standard/hero stills on Nano Banana 2 (D-136 supersedes D-023), stills priced by the render's model. Waiting on you: commit, then OK to spend on the Omni re-probe and the 3-song old-vs-new comparison. Before that: Director v2 filed: JET-540 (A realism + honest casting, no flag), JET-541 (B director skills), JET-542 (C references upload), JET-543 (D co-direct), JET-544 (iris), notes on JET-533 (Phase E, drop its flags) and JET-534 (reference face match); D-134 (flags only for availability), D-135 (stays on /api/v1). Waiting on you: approve them; answer stills model per tier (assumed NB2 on standard/hero in JET-540) and whether the pitch artist is famous. Before that: JET-539 implemented, uncommitted, waiting on you to verify (D-133). A late 'anchoring' write can no longer overwrite rendering/verifying/stitching, and that skip does not stop the run. The wire reports rendering/filming once any shot has started (poll, SSE, list renderStatus/progress); previewing is untouched. Before that: JET-535 + JET-536 done in the tree, uncommitted. JET-536: optional ?limit/?cursor on GET /api/music-videos, no params = unchanged; plain array always, cursor in the X-Next-Cursor header (D-132); now waiting on you to verify. JET-535: RCA in thread; the fix needs video-processing to accept one clip, filed JET-537 (strictly backward compatible); meanwhile a refused join is retryable:false. Waiting on you: commit, approve JET-537. Before that: QA revamp planned and filed: JET-533 (this repo: more Decisions asks with criteria, cross-shot continuity, per-tier cuts/budgets in billing settings, QA/reshoot cost by reason, chargeQaChecks default on) and JET-534 (video-processing-backend: POST /api/v1/clip-analysis for freeze/motion/flicker/cuts/faces/head yaw). Waiting on you: approve both. Before that: JET-530 committed (6827b98, not pushed): orphaned in_production projects settle on list, detail cast falls back to a solo-shot still, crew counts pluralise, direction drops place when where is set, contract lists director/crew and hashtag form. Waiting on you: push, paste Test steps from JET-530's thread. Before that: JET-529 committed (8768769, not pushed). Feasibility audit 16 written, uncommitted: docs/strategic-audit/16-mcp-content-engine-feasibility.md. It covers a general video engine as MCP tools that users' own Claude/ChatGPT call; POSH course is the first test. The plan is a new repo (Next.js + Go worker) running on aquib's machine via Cloudflare tunnel with OAuth (better-auth + CIMD, JetSynth, allow-list) and caps; lip sync required; English first; Google TTS; Omni/Seedance. Waiting on you: commit, then say go to create and onboard the new repo and file the spike, build and local-upload/SSRF requests. Before that: Feasibility audit for 4 ideas (director tuning, QA review labels, AI composer for GMJ artists, moving our admin into Atlas) committed (3cc0131, not pushed), parked to take up later. When resumed: pick an order, and re-onboard Iris first if #4 goes ahead. Before that: JET-527 + JET-528 committed together (e55e192, not pushed). JET-528: clips generated ~1s longer than their slot behind render-clip-headroom (default off), headroom not charged; scripts/rnd/freezeCheck.ts baseline 5/37 clips freeze on screen. Waiting on you: paste both requests' Test steps from their threads, push, deploy, run seed-config, then a flag-on render of 4 Kilo. Before that: JET-527 built, uncommitted: Bhojpuri director (Suraj) ranks first for Bhojpuri songs; ranking rescored (genre 3, place/language 2, general directors ordered by tempo/energy); shot craft behind render-shot-craft (default off); qaRegistryV1 + frame gate on plate/portraits/location plates; special request refined once per project and never baked raw; D-128. Waiting on you: commit, paste the Test steps from JET-527's thread, deploy, run seed-config and the bhojpuri avatar. Before that: JET-526 committed: Decisions (gemini-decision-1) is the default still and clip QA reader in the model catalog config; shadow is off and can be set per step in the catalog; with the take pick on its own step. Switching the reader means publishing the catalog, no deploy. No mobile change. The scene-jump check was dropped: scdet doesn't separate broken from fine clips. Waiting on you: commit, paste JET-526's and JET-525's Test steps from their threads, then deploy and run one standard render. Before that: JET-512 (resend to the video service when it answers busy 503/429, up to 10 min; D-125) built, tested, uncommitted, waiting on you: commit, then deploy before setting MAX_PENDING_JOBS on the video service. Earlier: Strategic audit written to docs/strategic-audit/ (01–14 + model/), docs only, uncommitted, waiting on you: read 01, answer F-1..F-9 in 12. Before that: JET-515 + JET-516 (tiers differ again; hero = best of 2 takes per shot, strict QA, 3 attempts; D-124) built, uncommitted, waiting on you: commit, run the Test steps, set tierMultiplier.hero. Earlier: JET-502 + JET-504 (launch limits: trusted domains, credits enforced, Free 2000/week 1500/day, Team plan, per-user timezone; D-121, D-122) built, uncommitted, waiting on you: approve both, then commit. JET-505 (mobile: X-Timezone, X-Device-Id) needs approve. JET-491/492 committed (37f89ea). JET-500 still needs `coord done`.
- **Status:** waiting on human
- **Blockers:** JET-262 is waiting on you: `coord done` once a flag-on vs flag-off render of the same song has been compared (its Test steps). D-075 was recorded empty by mistake and is superseded by D-076. JET-250 needs `coord done` after a blocked render is fixed through …/clips/fix end to end. JET-251 (mobile fix screen) needs `coord approve`, and is now unblocked. JET-249 needs `coord done` once a pause-then-instant-resume has been watched end to end. THE BOARD IS NOT SYNCING FROM THIS MACHINE — `.coord` push fails with `remote: error: inflate: data stream error (invalid distance too far back)`, 4 times since 23:10 on 2026-11-03. Nothing filed here reaches anyone until it is fixed, and that includes JET-242's review and D-067. `coord sync --resolve`, or the manual push in `coord fix`; it looks like a corrupt object on the remote, so do not force it. JET-242 needs `coord done` once a render is paused and resumed end to end. JET-243 needs `coord done` once demo, standard and hero have each rendered the same song — and read its thread first: the tiers do NOT differ in model, which half of its "done when" asked for. JET-244 stays OPEN after today — attestation is still unbuilt and the flag must be deleted, not just unset, before public launch (D-065). JET-246 needs `coord approve` — it is theirs to fix and the render that found it is still stitching. JET-245 needs `coord approve` — it is the seam threshold, and it should not start until two or three more 16:9 renders exist. JET-241 is mine to report and yours to close — `coord no 241`, the provider refuses 1:1 (D-064). JET-240 needs `coord done` once a gemini render is watched end to end. JET-232 is only now testable end to end: re-check a short portrait render before closing it. Two commits unpushed. JET-241/242/243 from mobile need `coord approve`. JET-232/233 need `coord done` (their halves landed; ours is now built too). JET-234 is mobile's to start — one line unblocks every render. 9.2 is the next real gap: generation still draws 16:9 clips whatever the frame says, so a portrait master is padded rather than composed. JET-225/226/227/231 need `coord done`. JET-228/229 need `coord approve`. Git hooks still not installed — `coord devsetup --hooks`.
- **Last updated:** 2026-12-18T17:20:00+05:30

## Handoff notes

### 2026-12-18T17:20:00+05:30
JET-573 committed 94555f0. JET-572 built, uncommitted: directorsV1.ts gets withDirectorSpecsV1 + setLiveDirectorSpecsV1 (catalogue = TS with the live or pinned overrides); directorSpecsV1.ts (schema, distinctness check, 10s refresh called at render start and on GET /directors); videoAnalysisV1.ts (analyze moved from scripts/rnd + one grammar call with place kinds, story beats, place changes); directorStudioV1.ts (references, proposals, pinned test renders, scoring); models ReferenceVideo, DirectorTest; /api/admin/directors. Contract api-admin updated. Not run end to end: needs a reference upload and a paid test render. Next: commit; then a live pass of the studio; JET-575 directors screen can start.

### 2026-12-18T16:40:00+05:30
JET-571 committed a70aef1. JET-573 built, uncommitted: keepRejectedTakeV1 / qualityCatchesV1 / PLAIN_REASON_V1 in qaRegistryV1.ts; recorded in verifyV1 (seam + drift retakes) and stillsV1 recheckV1; flag render.qaShowcase; route in musicVideoV1.routes.ts. Contracts api-music-videos and api-admin updated. JET-575 can start in its own session for QA + locations screens (backend not pushed yet). Next: JET-572 director studio.

### 2026-12-18T16:05:00+05:30
JET-533 committed (24b7e55). JET-571 steps 1-5 built, uncommitted: library places are Elements (source 'library', userId 'library', tags director:/place:/region:/time:, licence, credit); matcher in src/pipeline/casting/libraryV1.ts runs once per render inside renderLocationPlatesV1 and stores plan.libraryPlaces; admin API /api/admin/library/places; scripts/import-location-library.ts <folder>. 6 photos imported into LOCAL Mongo (bucket shared); staging needs the script run with the staging MONGO_URI. Next: commit, more Bhojpuri photos (orchestra stage, courtyard, market, wedding), then the Heroine re-render (paid, ask first). Then JET-573, JET-572.

### 2026-12-18T15:10:00+05:30
JET-533 steps 2-5 built, uncommitted: QaCase/QaRun models, qaRules server-only bundle (asks wording/criteria/cut + acts per asset, seed v1 in seedV1), live rules pinned in runPlanV1, qaLabV1 (copy to qa-cases/, background runs, scoring), /api/admin/qa/* with qa.* permissions (activate = C2). tsc clean, 877 pass / 13 pre-existing. Next: commit, then JET-571 location library.

### 2026-12-18T13:45:00+05:30
JET-533 scope confirmed by the dev; Understanding/Plan rewritten in place. Step 1 built, uncommitted: src/models/QaVerdict.ts (TTL 90d), recordQaVerdictV1 in qaRegistryV1 (fire-and-forget, jobId from aiContext, skips feature 'qa-run'), written by checkFrameV1 (target still/plate/castPortrait/...), checkClipV1, seamScoreV1 (scene breaks never fail). tsc clean, 873 pass / 13 pre-existing. Next after commit: QaCase, qaRules bundle, POST qa/runs, then JET-571.

### 2026-12-18T17:30:00+05:30
Dev approved JET-571/572/573/575. Next session: JET-533 QA lab step 1 (QaVerdict on every check) first so labelled data accumulates, then QaCase/rules bundle/runs, then JET-571 location library. Screens JET-575 after APIs; JET-572 after the QA lab. JET-574 to be dropped (replaced by 575). JET-533 new scope is in its thread, not yet rewritten.

### 2026-12-18T17:00:00+05:30
Lip sync parked (D-141). Planned admin tuning (plan: before-we-turn-off-swift-starfish.md): QA lab = JET-533 revised (note, waiting dev's confirm), JET-571 location library, JET-572 director studio, JET-573 rejected takes + quality (split from 533), JET-574 Atlas Music screens (iris); D-142. All waiting on approve. Order: 533 + 571 together, then 574 screens, 572 last.

### 2026-12-18T16:05:00+05:30
Committed 0672057 (JET-566 sync check). Found JET-567 already built (hard cuts JET-344/345, film finish JET-362 behind filmFinish=false): noted, suggested drop. Revised JET-568 by note (shift by offset, in-sync seconds only, bake-off; long takes dropped). Tracker + decide box updated. Next: JET-569 soul once approved; bake-off needs spend OK.

### 2026-12-18T15:40:00+05:30
JET-566 built backend-side, uncommitted: src/pipeline/performance/syncCheckV1.ts (+tests), scripts/rnd/lipsync/syncReport.ts, syncProbe.ts. bd6bo3 37% of sung seconds in sync; paid probe ($11, 3 songs): Heroine 0%, Rhythm 0% (Seedance re-orders words / doesn't sing sparse English), Lutt Putt one take +200 ms steady. Check agrees with Whisper transcripts. Next: commit on the dev's say; then shift in-point by measured offset + lip-sync engine bake-off (batch 15). Not wired into renders (JET-568 waiting).

### 2026-12-18T12:30:00+05:30
Batch 15 direction check (free) on bd6bo3's 20 lip-sync clips: Seedance returns its own re-sung audio that drifts from our slice inside a clip (up to ~170 ms, some ~1 s jumps); MediaPipe mouth-vs-loudness is too weak on singing (r 0.1-0.4). Proposed: measure Seedance audio vs our slice in the backend (no endpoint, no MediaPipe) and drop JET-566; validate on 3 songs (~$11 Seedance). Waiting on the dev's call. Findings in JET-566 thread; files in scratchpad avcheck/.


### 2026-12-18T03:35:00+05:30
Committed 46bf05d (reorg, no behaviour change). Filed JET-566..570 and decisions D-139 (lip sync measured, takes, engine step) and D-140 (providers + capabilities). Tracker artifact recompiled: batches 14-20 (clean, measure, lip sync, soul, studio UX, prove it, waiting on you); old open items moved in, b13 retired. Next: after approval of JET-566, build av-offset in video-processing, run it on mv_1797536590266_bd6bo3.

### 2026-12-18T03:15:00+05:30
Tests moved into a tests/ folder in each src/pipeline/<layer>/ and src/providers/ (50 files, imports and vi.mock paths rewritten). Same 869 pass / 13 pre-existing fails. Still uncommitted, staged. Next: commit, then Phase 1a.

### 2026-12-18T03:05:00+05:30
Provider layer split (uncommitted, staged with Phase 0). New src/providers/: clipTypesV1 (ClipFrameV1 was OmniFrame, ClipCapsV1), clipAdaptersV1 (registry + clipCapsV1), google/interactionsClipV1, byteplus/seedanceClipV1, plus moved byteplusService, byteplusAssetsV1, omniVideo, v0 providers, magicroll, circuitBreaker. generation/omniVideoService -> generation/clipGenerationV1 (provider-neutral). The 9 adapter==='byteplus' branches in pipeline now ask clipCapsV1 (ownFaceAsAsset, referenceAudio, castAsReferenceImages, promptDialect); same answers for every adapter. A Kling adapter = one file + one registry line. Next: commit, then Phase 1a.

### 2026-12-18T02:45:00+05:30
v3 plan (~/.claude/plans/before-we-turn-off-swift-starfish.md) Phase 0 done, uncommitted, staged. 95 files moved from services/render, services/music, ai/omniVideoService, ai/byteplusAssetsV1 into src/pipeline/<layer>/; renderOrchestratorV1 (6271 -> 2131 lines) split into run/renderStateV1, run/resumeV1, run/failuresV1, run/telemetryV1, direction/directV1, casting/stillsV1, qa/verifyV1, generation/clipsV1, song/songReadV1, assembly/stitchV1; orchestrator re-exports everything it exported, so routes/admin/scripts are unchanged. Bodies verified identical to HEAD; compiled build loads with all 89 exports defined. Deleted dead: shared/middleware/validate, shared/utils/pagination, models/QuotaLog, video.repository, root check_sdk.*, debug_omni.js. Next: commit, then file Phase 1a (av-offset) request.

### 2026-12-17T18:42:25+05:30

Session ended while on JET-551. Touched: scripts/rnd/lipsync/seedanceProbe.ts. Nothing committed. (written automatically — no one said what is next)

### 2026-12-17T18:30:00+05:30
JET-559 built: byteplusAssetsV1.ts + faceAssetsV1.ts, Seedance shots with an own face use asset:// refs and no start frame; assets released at run end + hourly sweep. Probe passed. Also uncommitted: startError now carries ValidationError text (musicVideoV1.routes.ts). Next: user adds BytePlus asset keys to backend .env, renders on Seedance, commits.

### 2026-12-17T17:15:00+05:30
JET-557 option 1 done: no closing stills/end pins under motionPins; re-filmed 0,6,11,15 — backgrounds move again, face holds. Next: user commits.

### 2026-12-17T16:45:00+05:30
JET-557 step 5: re-filmed mvr_1797341569218_87d55d17 (edit_aa5c6d95 + a 5-shot follow-up) and mvr_1797428425829_6192a21f (edit_9ca9e7b1) with new stills and prompts; results on JET-557 thread; sheets in scratchpad golden/. Fixed: no physicality on empty shots; pinned camera never locked off. Open: frozen backgrounds on clips pinned at both ends (closing still is a near-exact edit). Next: user picks fix, then re-film shots 0,6,11,15 of the face render.

### 2026-12-17T15:30:00+05:30
JET-557 steps 2-4 built, uncommitted: src/services/render/promptBuildersV1.ts (Omni/Seedance builders from one ShotIntentV1), renderOneClipV1 + salvage use them, Omni face refs beside the start frame, generateSceneImage opts (labels, edit, raw), closing still true edit, positive redraws, place-only plate brief, Seedance+face photo -> 400. Details on the request thread. Suite = baseline. Next: step 5 (golden set old vs new + fresh render with a real face photo), paid; waiting on the user.

### 2026-12-17T13:45:00+05:30
JET-557 step 1 probes run (scripts/rnd/jet557Probes.ts, ~$6.5). Results on the request thread. Omni: send face refs beside the start frame with NO task field (task image_to_video turns the face photo into the end frame); refs beside both frames loosen the opening pin. Seedance refuses any real-face image, generated stills included. NB2 vs NB3 no clear winner, stay NB2. Next: step 2 (ShotIntentV1 + builders), then conflict fixes. Nothing committed.

### 2026-12-17T12:30:00+05:30
JET-557 filed (waiting on `coord approve JET-557`). Plan: ~/.claude/plans/precious-splashing-dewdrop.md (approved in chat). Research done: code map (16 prompt conflicts), Google Omni/NB2 docs, Seedance docs (extracts in scratchpad/bp/). Next: step 1 probes in scripts/rnd/ (spend approved, ~Rs 1,500-2,500; use the face photos already uploaded in earlier renders), then builders + conflict fixes after approval. Still uncommitted: JET-555/556 backend, JET-549 + JET-556 iris (JET-549 diff saved at scratchpad/jet549-iris.patch). Nothing pushed since bf0d381..63a6cc2.

### 2026-12-16T20:30:00+05:30
JET-554 committed (63a6cc2). JET-555 (skillsV1.ts, promptParts, writerPrompts, version-pin test) and JET-556 (Seedance reference photos; Iris VIDEO MODEL row behind Advanced, models.clip on estimate and render) built, uncommitted. Iris also holds uncommitted JET-549; its diff is saved at /private/tmp/claude-504/s/411647457810/scratchpad/jet549-iris.patch. Next: commits, PostHog flags, fresh end-to-end render, then lip sync (JET-294) needs its decision record first.

### 2026-12-16T19:45:00+05:30
JET-553 committed (e60a28c). JET-554 built, uncommitted: shotCraft flag removed (always on), treatment + shot list open on a hook in 3 s, HOOK LINE rows are hero shots (hookV1.test.ts). Not built, with reasons on JET-554: script writer (D-082), chorus relabel, edit rhythm (EDIT_V2 has it), crossfade/loudnorm (video-processing). Next: commit 554, then JET-555 once approved. Whole end-to-end test after all batches land.

### 2026-12-16T18:24:38+05:30

Session ended while on JET-551. Touched: src/services/render/lookBibleV1.ts, src/services/render/directorSkillsV1.test.ts, src/services/render/cinematographyV1.ts. Nothing committed. (written automatically — no one said what is next)

### 2026-12-16T18:09:01+05:30
Resumed Heroine on fixed code: 34/34 filmed. Audit: frozen backgrounds (no environment motion in clip prompts, closing stills pin "same background", one plate for all places); outfit-per-act broken by JET-540 "; Wears" format. Filed JET-552..556 per approved plan ~/.claude/plans/precious-splashing-dewdrop.md. Next: approvals, commit 548/551, then JET-552.

### 2026-12-16T18:08:54+05:30
Resumed Heroine render on the fixed code: all 34 filmed. Audit found frozen backgrounds (no environment motion in prompts, closing stills pin "same background", one plate for all places) and the outfit-per-act swap broken by the JET-540 "; Wears" format. Filed JET-552..556 per the approved plan (~/.claude/plans/precious-splashing-dewdrop.md). Next: approvals, commit 548/551, then JET-552.

### 2026-12-16T16:30:00+05:30
JET-551: clip QA missed a front/back body flip (shot 0 of mvr_1797417149897_7d551bec). Added bodyFlipV1 (video watch at 8 fps + frame-pair confirm), kind 'flip', reshot via CLIP_QA_ON_V1; generateV1 parts take fps. Measured on 4 renders. Next: approve, commit, watch the reshoot rate on the next renders.

### 2026-12-16T15:40:00+05:30
JET-548: RCA from code only (job not in mcn_staging). Built: bare retry of a failed still (faces only, no outfit/plate), gate throw keeps a drawn still, finishReason in image errors, stillError on call-sheet rows + contract, own-face shot whose still failed is held (clip failed, cause error, STILL_HELD_MESSAGE_V1) so the render blocks before stitch. Next: user re-renders, pastes logs; maybe crop the front headshot from multi-view sheets (step 6, skipped).

### 2026-12-15 18:30
Committed c689f11 (JET-541/542/543 + fixes from the first reference render: faces/places read from the photo, Decisions for faces and photo type, brought places always used, cast filled around one face, POST /api/elements/read). Filed JET-545 (iris: simpler Your photos tray). Next: push when asked, re-render with one face + one place.

### 2026-12-15T18:16:28+05:30

Session ended while on JET-539. Touched: src/services/render/referencesV1.ts. Nothing committed. (written automatically — no one said what is next)

### 2026-12-15 17:42
Built JET-541 (motif, places by length, outfit change per act, self-review), JET-542 (references[] -> cast faces, outfits, place plates; Element role/consent), JET-543 (treatment GET/PATCH as edits, director chat). Contracts api-music-videos + api-elements updated. JET-533 deferred (note on it). Next: user review, commit, a test render with references; iris side is JET-544.


### 2026-12-15T16:12:02+05:30

Session ended while on JET-539. Touched: there-is-an-observation-enchanted-mango.md, src/services/render/cinematographyV1.ts, src/services/render/clipQaV1.test.ts, src/services/render/cinematographyV1.test.ts, src/services/render/shotCastV1.test.ts, scripts/rnd/jet540Redraw.ts. Nothing committed. (written automatically — no one said what is next)

### 2026-12-15T14:10:00+05:30
JET-540 code done (16 files, tests green bar 13 pre-existing posthog/captcha failures), D-136. Smoke scripts/rnd/jet540Smoke.ts: photoreal portraits, one origin per person. Next: b1-11 Omni re-probe and b1-12 3-song comparison once the dev OKs the spend; then batch 3 (JET-541) or batch 2 (iris, JET-544) on approval.

### 2026-12-15T13:25:00+05:30
Filed JET-540..544 + notes on JET-533/534, D-134/D-135; artifact updated. Next: once JET-540 is approved, build it first (thumbnails.ts:273 realism branch, stillBriefV1 on portraits/sheet/closing stills, cast identity lines, de-stereotype directors/songContext).

### 2026-12-15T13:15:00+05:30
Director v2 audit and plan (no code). Artifact "Director v2 plan" + plan file ~/.claude/plans/there-is-an-observation-enchanted-mango.md. Next: on go, file Phase A–D (backend), F (iris), JET-534 extension, note on JET-533 for Phase E; then build Phase A behind flags realismRefs/castIdentity.

### 2026-12-15T13:00:00+05:30
JET-539 Phase 0 (read-only): cause verdict, consumer audit (no client change needed), two corrections to the fix plan (do not rewrite previewing; correct renderStatus in the list too) posted as a note. No code changed. Then the requester waived the evidence. Phase 1 done: renderStageV1.ts reportedStatusV1, moveStatusV1 notOver guard, renderPhaseRaceV1.test.ts (real Mongo, skipIf), contract guarantee, D-133. Moved to review. Next: commit when asked.

### 2026-12-14T16:56:54+05:30

Session ended while on JET-535. Touched: now-we-have-integrated-iridescent-kay.md. Nothing committed. (written automatically — no one said what is next)

### 2026-12-14T13:15:00+05:30
JET-536: listPageV1/listCursorV1 in musicVideo.controller.ts, X-Next-Cursor CORS-exposed, listPaging.test.ts, contract + D-132; moved to review. JET-535: planFailureV1 marks a 400/413/422 join refusal non-retryable (cause still 'error'); RCA note on the ticket; filed JET-537 at video-processing for one-clip stitch. Next: commit both (two commits suggested), approve JET-537, then verify a one-shot Hook after JET-537 deploys. Iris must forward X-Next-Cursor through its proxy.

### 2026-12-11T17:55:41+05:30

Session ended while on JET-528. Touched: the-quality-checks-that-vast-emerson.md. Nothing committed. (written automatically — no one said what is next)

### 2026-12-11T12:00:00+05:30
Researched AI-video failure modes (65, community + VBench/VideoPhy/Movie Gen) against our QA code. Plan: ~/.claude/plans/the-quality-checks-that-vast-emerson.md. Filed JET-533 (ours) and JET-534 (VPB sidecar). Next: once approved, start with phase 0 (taxonomy doc 17, qaEval labelled set, QaVerdict) before changing any cut.

### 2026-12-09T18:30:00+05:30
JET-529 committed (8768769). Staging verified on Decisions for still+clip QA (84/84 calls since the 8 Dec deploy; console badge wrongly says Production; Health "API" panel 500s on r.buckets). JET-530 built, uncommitted; details and Test steps in its thread. src/index.ts has an uncommitted localhost:5001 CORS line that is not mine.

### 2026-12-09T15:40:00+05:30
JET-529 built, uncommitted (env.ts, AuthFlowV1.ts, auth.service.ts partnerUserId, auth.routes.ts, partner.ts + partner.test.ts, jetsynth.ts non-null asserts after the schema change). Wire format and Test steps are in JET-529's thread. Next: commit, then the iris side (its music-studio proxy calls this instead of the Connect button) — that is iris's work.

### 2026-12-09T13:38:12+05:30

Session ended while on JET-528. Touched: i-was-thinking-about-structured-pretzel.md, content-engine-mcp-experiment.md. Nothing committed. (written automatically — no one said what is next)

### 2026-12-09T12:00:00+05:30
Audit 16 (docs only, uncommitted): a general content engine behind MCP.
- Research: Gemini 3.8 TTS covers 10+ Indian languages. Omni 1.2 and Seedance 2.x lip sync are solid in English but unproven in Hindi. Next.js 16.5 route.go is experimental, self-host only, and Go doesn't speed up ffmpeg, so the plan is a separate Go worker.
- Safe shipping: one `npm run up` command (next on 127.0.0.1, worker, cloudflared), OAuth via better-auth with CIMD (DCR off), a JetSynth sign-in with an email allow-list, per-person and global caps, a pause switch, and no arbitrary URL fetches.
- Found: `PUT /api/ai/local-upload` has no auth (src/routes/index.ts:114-120), and `audioUrl` SSRF. That needs its own request.
- Next: the user commits, then on go: create and onboard the new repo, a lip-sync spike (Omni vs Seedance with reference audio), the engine, then MCP and rollout.

### 2026-12-08T23:55:00+05:30
Feasibility audit, docs only: docs/strategic-audit/15-admin-composer-atlas-feasibility.md.
- Atlas is `/atlas` inside Iris (Next 16, Postgres, JetSynth). Iris already proxies to us through /api/auth/jetsynth/* and /api/music-studio. The bridge is independent of which JetSynth client each side uses, but `externalUserId` overwrites jetsynthSub on an email match: that needs fixing before both apps' users reach us.
- Google-only is lifted for these paid features.
- Recommended order: Atlas bridge, then QA labels, then director tuning; the composer vendor spike runs in parallel.
Committed 3cc0131 on 2026-12-09, parked by the user to take up later. No requests filed.

