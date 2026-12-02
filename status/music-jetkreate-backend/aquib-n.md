# music-jetkreate-backend — aquib N

- **Current task:** JET-502 + JET-504 (launch limits: trusted domains, credits enforced, Free 2000/week 1500/day, Team plan, per-user timezone; D-121, D-122) built, uncommitted, waiting on you: approve both, then commit. JET-505 (mobile: X-Timezone, X-Device-Id) needs approve. JET-491/492 committed (37f89ea). JET-500 still needs `coord done`.
- **Status:** waiting on human
- **Blockers:** JET-262 is waiting on you: `coord done` once a flag-on vs flag-off render of the same song has been compared (its Test steps). D-075 was recorded empty by mistake and is superseded by D-076. JET-250 needs `coord done` after a blocked render is fixed through …/clips/fix end to end. JET-251 (mobile fix screen) needs `coord approve`, and is now unblocked. JET-249 needs `coord done` once a pause-then-instant-resume has been watched end to end. THE BOARD IS NOT SYNCING FROM THIS MACHINE — `.coord` push fails with `remote: error: inflate: data stream error (invalid distance too far back)`, 4 times since 23:10 on 2026-11-03. Nothing filed here reaches anyone until it is fixed, and that includes JET-242's review and D-067. `coord sync --resolve`, or the manual push in `coord fix`; it looks like a corrupt object on the remote, so do not force it. JET-242 needs `coord done` once a render is paused and resumed end to end. JET-243 needs `coord done` once demo, standard and hero have each rendered the same song — and read its thread first: the tiers do NOT differ in model, which half of its "done when" asked for. JET-244 stays OPEN after today — attestation is still unbuilt and the flag must be deleted, not just unset, before public launch (D-065). JET-246 needs `coord approve` — it is theirs to fix and the render that found it is still stitching. JET-245 needs `coord approve` — it is the seam threshold, and it should not start until two or three more 16:9 renders exist. JET-241 is mine to report and yours to close — `coord no 241`, the provider refuses 1:1 (D-064). JET-240 needs `coord done` once a gemini render is watched end to end. JET-232 is only now testable end to end: re-check a short portrait render before closing it. Two commits unpushed. JET-241/242/243 from mobile need `coord approve`. JET-232/233 need `coord done` (their halves landed; ours is now built too). JET-234 is mobile's to start — one line unblocks every render. 9.2 is the next real gap: generation still draws 16:9 clips whatever the frame says, so a portrait master is padded rather than composed. JET-225/226/227/231 need `coord done`. JET-228/229 need `coord approve`. Git hooks still not installed — `coord devsetup --hooks`.
- **Last updated:** 2026-12-02T21:30:00+05:30

## Handoff notes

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

### 2026-12-02T12:00:00+05:30
- JET-491: byteplus clip adapter in omniVideoService.ts. Render start allows any clip model with an adapter. Built-in catalog stays Google-only (D-116). Start-only models get no closing stills, no end pin, and an opening-frame-only seam score. Suite equals baseline.
- JET-492: catalog providerOptions.pinStartInstruction; scripts/rnd/seedance.ts. Part A was run (free); Seedance 1.5 Pro is about 20–30% cheaper per song with fewer cuts. Part B is paid and not run.
- Next: commit when told; a go on B's spend; then publish the Seedance catalog + rate card.

### 2026-12-02T11:55:00+05:30
JET-500 committed eb075a8: src/modules/notifications (notifyUser over FCM, tokens on User.pushTokens, push-tokens router), one push on render_completed, src/shared/push.ts + User.pushTokens removed, contract updated. Suite equals baseline.
- Next: commit when told; needs APNs key in Firebase + JET-501 before a phone can receive it.

### 2026-12-01T19:55:55+05:30

Session ended while on JET-490. Touched: check-if-we-can-vast-blanket.md. Nothing committed. (written automatically — no one said what is next)

### 2026-12-01T19:30:00+05:30
Filed, nothing built: JET-500 (backend: src/modules/notifications over FCM via firebase-admin, own DeviceToken collection, one push on render completed, replaces src/shared/push.ts) and JET-501 (mobile: @react-native-firebase/messaging, token register, tap -> /video/{projectId}). D-119 records Expo push -> FCM. JET-393 noted as superseded.
- Needs before it works: APNs key uploaded to the Firebase project in FIREBASE_PROJECT_ID; per-variant google-services files from that project.
- Next: `coord approve JET-500` / `JET-501`.

### 2026-12-01T18:55:00+05:30
Apple sign-in backend for JET-497, uncommitted: POST /api/auth/apple (modules/auth/apple.ts) checks the iOS identity token against Apple's keys (aud = bundle id, nonce = sha256hex(rawNonce)), then AuthService.externalUserId('apple') — the jetsynth find/link/create, now shared. User.appleSub, User.appleRefreshToken (select:false), revoked on account delete when APPLE_TEAM_ID/KEY_ID/PRIVATE_KEY are set. apple.test.ts covers good/wrong nonce/wrong audience/wrong signer. Suite equals baseline.
- Next: commit when told; mobile JET-497 after approval.

### 2026-12-01T17:45:00+05:30
JET-493 built, uncommitted: GET /api/auth/jetsynth/start, /callback, POST /exchange (modules/auth/jetsynth.ts, models/AuthFlowV1.ts). Backend is jetsynth's confidential client; app gets a one-time code bound to its own PKCE challenge, then our usual JWT pair. Users link by verified email (User.jetsynthSub).
- Removed POST /api/auth/google (takeover hole; web's Google button now 404s), GET /api/auth/users/one and PUT /api/auth/users/:id. PUT /api/users/:id now only updates yourself. Email regex escaped.
- Email/password routes kept for creator web until it moves.
- Needs: a jetsynth client registered (confidential, Google only, redirect <backend>/api/auth/jetsynth/callback) and JETSYNTH_CLIENT_ID/SECRET/RETURN_TO_ALLOWLIST in env. Untested against real jetsynth.
- Suite equals baseline (13 posthog failures pre-existing).
- Next: commit when told; JET-494/495 after approval.

### 2026-12-01T15:55:00+05:30
Batch 6 built on top of the uncommitted b4/b5.
- JET-489: ClipAdapterV1 {start, status} lives in omniVideoService.ts. resumeClipV1 polls a stored `clips[i].operationId`. renderOneClipV1 re-attaches when the prompt is unchanged. interactions.get is now gated.
- Re-attach only works with `flags.render.clipBackground` (PostHog render-clip-background), which is OFF: `background: true` on a video interaction is unverified, and checking it costs one paid clip.
- JET-490: clipModelOfV1(plan) is the one read of the pinned clip model (limits, end frame, price, seam threshold). Catalog rows gain limits and providerOptions.seamThreshold. Anchors now go to start-only models too. Create-and-render storyboards size scenes to the clip model (8s, was the legacy 10s).
- Not done: rate-card credits still price clips by the code's model.
- Suite equals baseline.
- Next: commits when told (b4, b5, b6), then JET-485/488.

### 2026-12-01T15:10:00+05:30
Batch 5 backend built on top of the uncommitted batch 4. JET-486: the resolver skips models whose PostHog `model-<id>` switch is off. Server switches are read on every ensureCatalogFreshV1; per-person switches are read at render start and pinned. When PostHog has no answer, active models run and preview models don't. Default off → next allowed (reason `fallback`). JET-487: GET /api/v1/models, GET/PUT /api/v1/me/model-preferences (UserSettings.models), and optional `models` on render, create-and-render and estimate, with 409 model_unavailable. The credit hold now prices the pinned clip model. Contract api-models.md is new. Both requests are back with the requester, waiting. Next: commit b4 and b5 when told; then JET-485/488 (other repos); then b6.

### 2026-12-01T14:30:00+05:30
Batch 4 backend built, uncommitted. The catalog is the server-only `models` bundle, validated against steps/adapters in code; the live one is read with a 10s cache (falls back to the code seed when nothing is live or there is no DB). /api/admin/models: list, usage, version, save, test, activate (C2). Contract api-admin.md has the Model catalog section for JET-485 (web). Suite failures identical to before. Next: JET-485 in music-jetkreate-web once approved; then batch 5.

### 2026-12-01T13:45:00+05:30
Batch 3 built, uncommitted. src/services/models/llm.ts is the only place text/vision calls reach Google; render steps, frame gate, clip QA, storyboard, cast and all live legacy /api/ai text/vision calls use generateV1. Image generation and TTS still call generateContent directly (their adapters come later). Deleted dead code: 7 thumbnail/SEO functions, trendingService, generateVeoVideo, commented routes, 5 schemas. Suite failures identical to before. Not run: evalPlans on 3 songs (paid calls). Next: batch 4 (JET-483/484/485).

### 2026-12-01T13:05:00+05:30
Batch 1 committed (06690d5 JET-477, f08fcf0 JET-482). Batch 2 built, uncommitted: src/services/models/ (steps, catalog seed derived from aiModels/videoModelsV1/MODEL_PRICING, resolver), modelSnapshot pinned on RenderPlanV1 and in aiContext, old plans backfilled on resume, v1 call sites resolve by step, GenerationLog step/modelId/catalogVersion/durationMs, failed rows, MODEL_PROVIDER_MAP deleted, PostHog step props. Golden test passes. The suite's failures are the same set as before this work; posthog.test.ts fails on an OverwriteModelError for GenerationLog when modules are re-imported (pre-existing). Next: batch 3, JET-480 (llm.generate) and JET-481.

### 2026-12-01T12:45:00+05:30
Batch 1 of the model catalog plan is built and uncommitted. JET-477: legacy Omni guard, settings ownership (403), admin-only render modelKey, allowlisted enhance/TTS models, free-string GenerationLog.provider, 2 vision calls logged, idea-titles model fixed, thinking tokens priced. JET-482: ConfigPointerV1, activate writes Mongo then mirrors ui-config (`mirrored` in the response), manifest reads pointers with a 10s cache and copies a PostHog or env pointer in the first time. api-admin.md contract updated. Both are back with you to verify. Next: JET-478 and JET-479 (batch 2) once these are closed. The suite still has 13 failures in posthog.test.ts and videoVersions.test.ts that were there before this work.

### 2026-12-01T12:12:45+05:30

Session ended while on JET-476. Touched: pasted-content-id-1330-system-wide-distributed-hollerith.md. Nothing committed. (written automatically — no one said what is next)

### 2026-11-30T13:09:14+05:30

Session ended while on JET-476. Touched: can-you-explore-the-crispy-mccarthy.md. Nothing committed. (written automatically — no one said what is next)

### 2026-11-27T16:30:04+05:30

Session ended while on JET-476. Touched: src/routes/adminSources.ts. Nothing committed. (written automatically — no one said what is next)

### 2026-11-26T17:29:57+05:30
JET-475 built, uncommitted: no replayed footage in the edit (subShotV1), one outfit per person (treatment prompt + recast), only the shot's cast in stills and clip prompts (shotAbsentV1), performance camera moves vary in a section. Works for every director. Needs a Heroine re-render with Dev and one other director to verify, then commit. JET-473 (lyrics script) is being done in its own session; bump SONG_READ_CACHE_V1 here once it lands.

### 2026-11-26T17:18:04+05:30
Quality audit of the Heroine render (Dev, 9:16), read-only, no code changed. 15% of the video replays footage frame for frame: subShotV1.ts:128 rewinds an exhausted source to 0.5s, :104/:122 allow mutual partners, :96 refills dropped slots with a neighbour. Identity drift: castWardrobeV1 appends a second outfit (lookBibleV1.ts:207). Full report with roadmap: https://claude.ai/artifact/8pu3tvf2t1gsUMQV34EQG7. Filed JET-473 to video-processing-backend (Bhojpuri lyrics in Bengali script); after it lands, bump SONG_READ_CACHE_V1 here. Next: Q1-Q5 quick fixes once the report is reviewed.

### 2026-11-26T15:55:00+05:30
JET-448..458 built here, uncommitted, all in review; each request has a BUILT note for the web session plus Test steps. New: src/routes/adminAccess.ts (roles, permission per route, C2 re-auth via token auth_time), adminAudit.ts (domain actions, before/after via auditV1, redaction, kinds, 400d TTL), adminOps.ts + src/shared/opsMetricsV1.ts (per-minute API rollup, loop beats), src/modules/billing/costsV1.ts, src/modules/finance/ (inputs and scenarios in the BillingConfigV1 store), adminAccess.test.ts. Changed: admin.ts (me/search/meta, cursor paging, allowedActions + restart for stuck renders, flags create/target/archive/usage, kill switch route, export, AppError everywhere), billing.routes (costs, grant cap, audits), jwt/auth (auth_time, login_failed), deleteAccount (anonymise audit rows), posthogApi (7 new named queries + segments, all run against live PostHog), renderOrchestrator (plan_approved event, isStuckV1/restartStuckRenderV1, beats). Feasibility answers only: MFA (448), revenue (454), view-as/announcements/push (457). Tests: 637 pass; the 13 failures are the old posthog.test/captchaBypass ones. POST-DEPLOY on each environment: `db.runCommand({collMod:'auditlogs', index:{keyPattern:{timestamp:1}, expireAfterSeconds:34560000}})` (Mongoose logs IndexOptionsConflict until then, harmless). Admins must sign in once after deploy before any C2 action. Next: user verifies and commits; web session builds against the contract.

### 2026-11-26T12:45:00+05:30
JET-426..431 built here, uncommitted, all in review. New: src/shared/posthogApi.ts, src/routes/adminConsole.test.ts, contract api-admin.md, D-108. Changed: admin.ts (users/renders/content/analytics/flags/config/audit), requireAuth + refresh (sessionsRevokedAt), User/MusicVideo/Podcast fields, share guard, billing /ledger, seed routes removed, auth audit rows. Each request's thread has a "BUILT" note written for the web session (shapes, error codes, gaps). PostHog REST calls are not yet verified against a live project: they need POSTHOG_PERSONAL_API_KEY + POSTHOG_PROJECT_ID on staging. The posthog.test.ts/captcha failures (13) are pre-existing. JET-446 is committed (66e01ee).

### 2026-11-25T18:10:00+05:30
JET-446 done here, uncommitted: songReadInterestV1.ts, abort signal through video-api.service postWithCallback/songRead/lyricTranscription, POST /song-read/cancel, contract updated, tests pass. JET-445 not started (other repo): my implementation notes are on its thread. Until 445 ships, Node's cancel call 404s and is only logged. video-processing-backend has someone's uncommitted Demucs single-thread work in separator.py and gemini_transcriber.py. JET-425 committed (e640887), not pushed.

### 2026-11-24T18:55:00+05:30
JET-425 built in music-jetkreate-backend, uncommitted; contracts api-billing.md and api-music-videos.md updated. Billing, musicVideo and render tests all pass, including real Mongo (`MONGO_TEST_URI=mongodb://127.0.0.1:27017/?directConnection=true`, `--hookTimeout=90000`). `support.contact` in copy v2 is a placeholder (mailto:support@jetsynthesys.com): confirm it before the config seed runs, because published copy versions are never edited. Test steps are in a thread note; they need to go into the request's Test steps section before `coord review 425`. posthog.test.ts has 13 failures that also fail on a clean tree.

