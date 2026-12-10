# music-jetkreate-backend — aquib N

- **Current task:** JET-530 committed (6827b98, not pushed): orphaned in_production projects settle on list, detail cast falls back to a solo-shot still, crew counts pluralise, direction drops place when where is set, contract lists director/crew and hashtag form. Waiting on you: push, paste Test steps from JET-530's thread. Before that: JET-529 committed (8768769, not pushed). Feasibility audit 16 written, uncommitted: docs/strategic-audit/16-mcp-content-engine-feasibility.md. It covers a general video engine as MCP tools that users' own Claude/ChatGPT call; POSH course is the first test. The plan is a new repo (Next.js + Go worker) running on aquib's machine via Cloudflare tunnel with OAuth (better-auth + CIMD, JetSynth, allow-list) and caps; lip sync required; English first; Google TTS; Omni/Seedance. Waiting on you: commit, then say go to create and onboard the new repo and file the spike, build and local-upload/SSRF requests. Before that: Feasibility audit for 4 ideas (director tuning, QA review labels, AI composer for GMJ artists, moving our admin into Atlas) committed (3cc0131, not pushed), parked to take up later. When resumed: pick an order, and re-onboard Iris first if #4 goes ahead. Before that: JET-527 + JET-528 committed together (e55e192, not pushed). JET-528: clips generated ~1s longer than their slot behind render-clip-headroom (default off), headroom not charged; scripts/rnd/freezeCheck.ts baseline 5/37 clips freeze on screen. Waiting on you: paste both requests' Test steps from their threads, push, deploy, run seed-config, then a flag-on render of 4 Kilo. Before that: JET-527 built, uncommitted: Bhojpuri director (Suraj) ranks first for Bhojpuri songs; ranking rescored (genre 3, place/language 2, general directors ordered by tempo/energy); shot craft behind render-shot-craft (default off); qaRegistryV1 + frame gate on plate/portraits/location plates; special request refined once per project and never baked raw; D-128. Waiting on you: commit, paste the Test steps from JET-527's thread, deploy, run seed-config and the bhojpuri avatar. Before that: JET-526 committed: Decisions (gemini-decision-1) is the default still and clip QA reader in the model catalog config; shadow is off and can be set per step in the catalog; with the take pick on its own step. Switching the reader means publishing the catalog, no deploy. No mobile change. The scene-jump check was dropped: scdet doesn't separate broken from fine clips. Waiting on you: commit, paste JET-526's and JET-525's Test steps from their threads, then deploy and run one standard render. Before that: JET-512 (resend to the video service when it answers busy 503/429, up to 10 min; D-125) built, tested, uncommitted, waiting on you: commit, then deploy before setting MAX_PENDING_JOBS on the video service. Earlier: Strategic audit written to docs/strategic-audit/ (01–14 + model/), docs only, uncommitted, waiting on you: read 01, answer F-1..F-9 in 12. Before that: JET-515 + JET-516 (tiers differ again; hero = best of 2 takes per shot, strict QA, 3 attempts; D-124) built, uncommitted, waiting on you: commit, run the Test steps, set tierMultiplier.hero. Earlier: JET-502 + JET-504 (launch limits: trusted domains, credits enforced, Free 2000/week 1500/day, Team plan, per-user timezone; D-121, D-122) built, uncommitted, waiting on you: approve both, then commit. JET-505 (mobile: X-Timezone, X-Device-Id) needs approve. JET-491/492 committed (37f89ea). JET-500 still needs `coord done`.
- **Status:** waiting on human
- **Blockers:** JET-262 is waiting on you: `coord done` once a flag-on vs flag-off render of the same song has been compared (its Test steps). D-075 was recorded empty by mistake and is superseded by D-076. JET-250 needs `coord done` after a blocked render is fixed through …/clips/fix end to end. JET-251 (mobile fix screen) needs `coord approve`, and is now unblocked. JET-249 needs `coord done` once a pause-then-instant-resume has been watched end to end. THE BOARD IS NOT SYNCING FROM THIS MACHINE — `.coord` push fails with `remote: error: inflate: data stream error (invalid distance too far back)`, 4 times since 23:10 on 2026-11-03. Nothing filed here reaches anyone until it is fixed, and that includes JET-242's review and D-067. `coord sync --resolve`, or the manual push in `coord fix`; it looks like a corrupt object on the remote, so do not force it. JET-242 needs `coord done` once a render is paused and resumed end to end. JET-243 needs `coord done` once demo, standard and hero have each rendered the same song — and read its thread first: the tiers do NOT differ in model, which half of its "done when" asked for. JET-244 stays OPEN after today — attestation is still unbuilt and the flag must be deleted, not just unset, before public launch (D-065). JET-246 needs `coord approve` — it is theirs to fix and the render that found it is still stitching. JET-245 needs `coord approve` — it is the seam threshold, and it should not start until two or three more 16:9 renders exist. JET-241 is mine to report and yours to close — `coord no 241`, the provider refuses 1:1 (D-064). JET-240 needs `coord done` once a gemini render is watched end to end. JET-232 is only now testable end to end: re-check a short portrait render before closing it. Two commits unpushed. JET-241/242/243 from mobile need `coord approve`. JET-232/233 need `coord done` (their halves landed; ours is now built too). JET-234 is mobile's to start — one line unblocks every render. 9.2 is the next real gap: generation still draws 16:9 clips whatever the frame says, so a portrait master is padded rather than composed. JET-225/226/227/231 need `coord done`. JET-228/229 need `coord approve`. Git hooks still not installed — `coord devsetup --hooks`.
- **Last updated:** 2026-12-09T18:30:00+05:30

## Handoff notes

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

### 2026-12-08T23:30:00+05:30
JET-527 built and tested, uncommitted (D-128).
- New director `bhojpuri` (Suraj) and a rescored `rankDirectorsV1`.
- Every director has a `craft` block; the shot list rule and the clip motion line are behind `shotCraft`.
- `qaRegistryV1.ts` is the one table of QA rules; `gateAssetV1` checks the plate, portraits and location plates.
- Fixed `checkFrameV1` ignoring its shadow argument.
- `refineSpecialV1` and `cleanSpecialV1`; `direction.refined`.
- `docs/directors-and-qa.md`.
- Seeds: starters v3 and directors v2.
- The 13 posthog/captcha test failures were already there before this change.

Next: commit, deploy, seed-config, avatar, a flag-on vs flag-off render of the same song.

### 2026-12-08T21:15:00+05:30
JET-526: shadow off by default; the seed makes Decisions the QA reader; shadow is set per step via policy.steps[step].shadow. Live: 11/13 labelled clips right, ~2.9s and ~$0.0005 per clip check. New Test steps are in the thread. Next: commit, deploy, one standard and one hero render.

### 2026-12-08T20:45:00+05:30
Built JET-526 (uncommitted, 11 files + decisionsV1.ts + decisionsReaderV1.test.ts). Catalog: gemini-decision-1, output.decision capability, step.oneOf, policy shadow, render.takePick. readFramesV1 branches on the resolved adapter; verdict.shadow on gate/clipCheck. Live-tested on 0cff679c#c2. scdet dropped (measurements in the JET-526 thread). Next: commit, deploy, one standard render, compare shadow verdicts, then publish a catalog with Decisions as the QA default.

### 2026-12-08T20:00:00+05:30
JET-526 revised by note (no coord command rewrites a request): QA reader is configuration in the model catalog, not a flag. Adds gemini-decision-1 with a google-decisions adapter, an optional per-step shadow model, and a render.takePick step. D-127 supersedes D-126. Next: approval, then build.

### 2026-12-08T19:30:00+05:30
Committed JET-525 spike (624a54d, scripts/rnd/decisionsQa.ts only). Filed JET-526 (build: decisionsV1.ts raw fetch, mapping moved to src, flags.render.decisionsQa still/clip off|shadow|on, default shadow, scdet jump check) and D-126. Next: approval of JET-526, then build. JET-525 can't go to review until its Test steps section is filled (no coord command for it).

### 2026-12-08T19:00:00+05:30
JET-525 labelled: on 13 clips flash had stored as re-render fails, the user found 3 broken, 10 fine. Decisions (with criteria) passed all 10 fine ones and caught 1 of the 3 broken (missed a mid-clip location jump and a teleport glitch). Added --ids to the script. Next, if the user agrees: build request to move still and clip QA to Decisions behind a flag, plus a decision record; consider an ffmpeg scdet scene-jump check for what both miss.

### 2026-12-08T18:00:00+05:30
JET-525: the user's labels flipped the clip reading: 4 of 4 stored flash re-render fails were false alarms that Decisions rightly passed. Added DECISION_CRITERIA_V1 (true/false descriptions per question; --bare turns them off): stills 95% same redraw decision vs flash 88%, the orphan-limb false alarm gone. Whole-video input is worse; frames stay. Next: user labels 10 more clips (in the thread); if Decisions holds, file a build request for stills, then clips, behind a flag, plus a decision record.

### 2026-12-08T17:00:00+05:30
JET-525 full pass. Clips: Decisions kept 8/19 stored re-render decisions vs flash 14/20; it misses location (1/5 vs 5/5) and identity. Stills: 87% vs 88% same redraw decision. No hero renders exist yet, so the pick is untested. A 0.3 cut-off floods false redraws. Sampler change: redraw-driving fails are sampled first. Next: user judges the disagreement links; if confirmed, record a decision (keep flash for clip QA) and close; revisit the hero pick once hero renders exist.

### 2026-12-08T16:00:00+05:30
JET-525: scripts/rnd/decisionsQa.ts built (raw fetch to v1beta/decisions, reuses production failure rules). Selftest passes and the script typechecks. Small live pass (3 renders): stills $0.00014 vs $0.00107 and 1.6s vs 3.6s; clips $0.00049 vs $0.0097 and 3.3s vs 16.5s. Same redraw decisions on that small sample; missed 2 clip anatomy fails. No hero pairs in the last 3 renders. Next: full pass with --plans 30, judge disagreements by eye, decide per check. Test steps are in the thread (no coord command to set them).

### 2026-12-08T15:00:00+05:30
Feasibility study: Gemini Decisions API (gemini-decision-1) vs our QA. It fits the three vision checks (frameGateV1 checkFrameV1, clipCheckV1 checkClipV1, pickBetterTakeV1), because they ask closed questions and failure sentences are templated. Keep seam MAD, dark-clip and grid crop deterministic. Blockers: @google/genai 2.17 vs >=3.2 (spike uses raw fetch); AI Studio only; credits coverage unverified. Filed JET-525 for an offline spike (scripts/rnd/decisionsQa.ts, copied from visionThinking.ts). Next: approve, then build the spike.

### 2026-12-08T12:30:00+05:30
JET-512 built in src/modules/video/video-api.service.ts post() + busyRetry.test.ts; in review, uncommitted. Recorded D-125 (load limits stay in-process until we scale out). posthog.test.ts and captchaBypass.test.ts were already failing (13 tests) before this change. Next: commit, deploy, then turn on MAX_PENDING_JOBS; first check whether creater-ai-backend / music-jetkreate-frontend call the same video deployment (they don't retry).

### 2026-12-07T21:00:00+05:30
Strategic audit (docs only, no code changed, no paid calls): docs/strategic-audit/00–14 plus model/cogs_and_prices.py and model/scenarios.py. It uses real PostHog numbers (read-only HogQL; internal users only): Standard costs $0.082 per output second, Omni is 74% of spend, stills 14%, text under 1%. Top findings:
- Credits are priced at cost (all multipliers 1).
- Hero is underpriced.
- Re-film paths reserve no credits.
- Free 2,000/week means about ₹7.6k/month of exposure per maxed-out user.
- The share page is noindex and its link is hidden.
- Nothing can be purchased.
Next: the founder reads 01 and answers 12 §3 (F-1 is the Google free-credit balance and expiry). Then file requests for the 11 "Immediate" items. Nothing has been filed yet.

### 2026-12-07T17:40:00+05:30
Built JET-515 and JET-516, both handed back for review (D-124). Under clipQa, standard and hero had been the same render (same budget, checks, model, price). Now: each tier owns its retake budget; drift retakes describe what to film instead of quoting the defect; hero films 2 takes per shot (take B on plan.seed+1) and a side-by-side vision call keeps the better one, with strict two-read QA that also acts on anatomy, and maxAttempts 3. Fixed along the way: revertTakeV1 restores status 'done', so a failed retake can't block the render. Estimate and credit hold count the second take. Next: commit (renderOrchestratorV1.ts also carries someone's unrelated SONG_READ_CACHE_V1 9 -> 10 bump from JET-514; leave it out or commit it separately), a hero render to check the `filmed twice` logs, the blind A/B, and a person to set tierMultiplier.hero (still 1; with freeReshoots the losing take is free to the user). posthog.test.ts has 13 unrelated failures (`client?.on is not a function`).

### 2026-12-07T16:33:29+05:30

Session ended. Touched: src/modules/video/synthesis.service.ts, src/modules/video/sweepDownloads.test.ts. Nothing committed. (written automatically — no one said what is next)

### 2026-12-04T16:21:16+05:30

Session ended while on JET-504. Touched: src/modules/auth/jetsynth.ts. Nothing committed. (written automatically — no one said what is next)

### 2026-12-02T21:30:00+05:30
- JET-504: seed billing = enforced, free 2000/week top-up + 1500/day, trusted (Team) 12,500/day; accountV1 gives trusted users launch-limits.trusted.planId; CreditAccountV1.timezone from X-Timezone (set once). Billing tests pass on local Mongo (MONGO_TEST_URI); suite equals baseline.
- Next: approve JET-502/504/505, commit; set launch-limits payload; on any env with plans already published, publish the new plans in admin.

### 2026-12-02T20:00:00+05:30
- JET-502: isTrustedV1 (verified email on launch-limits.trusted domains/emails) gives 1800s/week, 500/month per type, and skips the daily spend cap. generationLimiter.ts, flags.ts, tests. Suite equals baseline. D-121.
- Next: approve + commit; after deploy, check the live launch-limits payload (add `trusted` only if changing defaults; its domains replace the code's list).

### 2026-12-02T18:30:00+05:30
- Probe on Seedance 2.5 (4 clips, ~$5.50): opening scores 2.35-2.64 (Omni 2.6-3.3), wording makes no difference, 23-50 s per output second. Recorded on JET-492.
- Onboarded as preview (D-120): built-in catalog allows seedance-2-5 for render.clip as preview, seamThreshold 9, label/blurb; secondsPerOutputSecond 30. Rate card already prices it at cost. Tests updated; suite equals baseline. JET-492 sent for review.
- Next: commit when told; deploy after release; BYTEPLUS_API_KEY on the server; flag model-seedance-2-5 for testers.

### 2026-12-02T16:30:00+05:30
- Paid probe on Seedance 1.5 Pro: all 8 submissions refused with ClosedEndpoint, nothing charged. Dev's call: keep only Seedance 2.5; 1.5 Pro removed from videoModelsV1, tests and scripts/rnd/seedance.ts (default model now seedance-2-5).
- Fixed createAndRender.test.ts (pre-existing since batch 5): mock userModelCtxV1, and the retry test waits for its background start. Suite equals baseline.
- Next: commit when told; a go + budget for the 2.5 probe; then wording, seam threshold, decision, catalog publish and rate card (JET-492).

### 2026-12-02T15:02:46+05:30

Session ended while on JET-492. Touched: scripts/rnd/seedance.ts. Nothing committed. (written automatically — no one said what is next)

