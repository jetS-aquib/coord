# Decisions

| id | title | date | status | repos | tickets |
| --- | --- | --- | --- | --- | --- |
| D-001 | Onboarded music-jetkreate-backend to coordination | 2026-10-19 | active | music-jetkreate-backend |  |
| D-002 | Onboarded music-jetkreate-frontend to coordination | 2026-10-19 | active | music-jetkreate-frontend |  |
| D-003 | Onboarded video-processing-backend to coordination | 2026-10-19 | active | video-processing-backend |  |
| D-004 | Onboarded music-jetkreate-mobile to coordination | 2026-10-20 | active | music-jetkreate-mobile |  |
| D-005 | Stitch output orientation follows the source clips | 2026-10-22 | superseded by D-011 | video-processing-backend music-jetkreate-mobile music-jetkreate-backend creater-ai-backend | JET-196 |
| D-006 | Build the v1 render pipeline additively rather than migrating v0 | 2026-10-23 | active | music-jetkreate-backend |  |
| D-007 | v1 render orchestrator is standalone, not a jobService job type | 2026-10-23 | superseded by D-012 | music-jetkreate-backend |  |
| D-008 | v1 needs no data migration: the project document stays the source of truth | 2026-10-23 | superseded by D-013 | music-jetkreate-backend music-jetkreate-frontend music-jetkreate-mobile |  |
| D-009 | No ffmpeg in music-jetkreate-backend; frame work moves to video-processing-backend | 2026-10-23 | superseded by D-014 | music-jetkreate-backend video-processing-backend | JET-197 |
| D-010 | Frame endpoints answer synchronously and return the frame inline | 2026-10-23 | active | video-processing-backend music-jetkreate-backend | JET-197 |
| D-011 | A render missing any shot is blocked, not stitched; prompts are checked before any still is drawn | 2026-10-23 | superseded by D-015 | music-jetkreate-backend music-jetkreate-mobile | JET-198 |
| D-012 | v1 render orchestrator is standalone, not a jobService job type | 2026-10-23 | active | music-jetkreate-backend |  |
| D-013 | v1 needs no data migration: the project document stays the source of truth | 2026-10-23 | active | music-jetkreate-backend music-jetkreate-frontend music-jetkreate-mobile |  |
| D-014 | No ffmpeg in music-jetkreate-backend; frame work moves to video-processing-backend | 2026-10-23 | active | music-jetkreate-backend video-processing-backend | JET-197 |
| D-015 | A render missing any shot is blocked, not stitched; prompts are checked before any still is drawn | 2026-10-23 | active | music-jetkreate-backend music-jetkreate-mobile | JET-198 |
| D-016 | A clip is one shot: prompts carry the environment, anchors share one plate, and identity survives | 2026-10-23 | active | music-jetkreate-backend | JET-198 |
| D-017 | Portrait output is opt-in per deployment, not the default | 2026-10-26 | superseded by D-026 | video-processing-backend music-jetkreate-mobile music-jetkreate-backend creater-ai-backend | JET-196 |
| D-018 | Seam threshold re-based to 9.0 and re-renders capped at a fifth of the song | 2026-10-26 | active | music-jetkreate-backend video-processing-backend | JET-200 |
| D-019 | The anchor plate is a drawn six-panel reference sheet, on by default | 2026-10-26 | active | music-jetkreate-backend | JET-203 |
| D-020 | Lyric transcription is cached on the audio's bytes, not a transcript id | 2026-10-26 | superseded by D-021 | video-processing-backend music-jetkreate-backend | JET-201 |
| D-021 | Lyric transcription is cached on the audio's bytes, not a transcript id | 2026-10-26 | active | video-processing-backend music-jetkreate-backend | JET-201 |
| D-022 | Segments are jobs of their own; the finalise call is the one that settles the attempt | 2026-10-26 | active | video-processing-backend music-jetkreate-backend | JET-202 |
| D-023 | Anchors stay on the lite image model; the tier is a known ceiling on continuity | 2026-10-26 | superseded by D-136 | music-jetkreate-backend | JET-203 |
| D-024 | Seams are measured as each clip lands, and the budget is spent first-come | 2026-10-26 | active | music-jetkreate-backend | JET-200 JET-202 |
| D-025 | video-processing-backend keeps job state in the platform's Mongo, connecting to it directly | 2026-10-27 | active | video-processing-backend music-jetkreate-backend |  |
| D-026 | The output frame is chosen per render by the caller, not by a deployment flag | 2026-10-27 | active | video-processing-backend music-jetkreate-mobile music-jetkreate-backend creater-ai-backend | JET-196 |
| D-027 | Clips are generated at the model's length and trimmed to the music's length | 2026-10-27 | active | music-jetkreate-backend video-processing-backend |  |
| D-028 | Beat tracking is numpy and ffmpeg, not librosa | 2026-10-27 | active | video-processing-backend music-jetkreate-backend | JET-206 |
| D-029 | Scene changes are cuts: no end pin, no seam score, measure the break and do not enforce it | 2026-10-27 | superseded by D-088 | music-jetkreate-backend video-processing-backend | JET-210 |
| D-030 | The lyrics are stored here, keyed on the audio URL, and fill MusicVideo.lyrics when a project exists | 2026-10-27 | active | music-jetkreate-backend video-processing-backend | JET-211 JET-208 |
| D-031 | Scenes and clip lengths derive from the song's structure, not from the model's maximum duration | 2026-10-27 | active | music-jetkreate-backend video-processing-backend music-jetkreate-mobile | JET-206 JET-207 JET-212 |
| D-032 | The song read gates the flow: no brief until the track has been read | 2026-10-29 | active | music-jetkreate-mobile music-jetkreate-backend | JET-213 JET-214 JET-206 |
| D-033 | Performance and narrative are a ratio, defaulting to a third performance | 2026-10-29 | active | music-jetkreate-backend music-jetkreate-mobile |  |
| D-034 | The shot grammar is arithmetic in code; only what is in the frame is a model call | 2026-10-29 | active | music-jetkreate-backend |  |
| D-035 | Beam search only: a reproducible transcript beats a second look at a bad window | 2026-10-29 | active | video-processing-backend | JET-215 |
| D-036 | Subdivide a long block on its own lyric repetition, not with a structure model | 2026-10-29 | active | video-processing-backend | JET-215 |
| D-037 | The brief's questions are fixed; only its examples, hints and defaults come from the song | 2026-10-29 | active | music-jetkreate-backend music-jetkreate-mobile | JET-218 |
| D-038 | A stored song read carries the generation that wrote it, and a mismatch re-reads | 2026-10-29 | active | music-jetkreate-backend video-processing-backend | JET-219 |
| D-039 | Generated copy is written in the reader's language, which the song does not get to choose | 2026-10-29 | active | music-jetkreate-backend music-jetkreate-mobile |  |
| D-040 | The frame gate spends on what it can count, and only records what it must judge | 2026-10-29 | active | music-jetkreate-backend |  |
| D-041 | Mobile shows nothing of the frame gate until a live render says how often it fires | 2026-10-29 | active | music-jetkreate-mobile music-jetkreate-backend |  |
| D-042 | A list of times and a maxWidth on extraction only, beside what is there | 2026-10-29 | active | video-processing-backend music-jetkreate-backend | JET-222 |
| D-043 | The measured check spends first; the clip check gets what is left, and never for a judgement | 2026-10-29 | active | music-jetkreate-backend | JET-222 |
| D-044 | The look is keyed on the section index, not on the section label | 2026-10-29 | active | music-jetkreate-backend | JET-215 |
| D-045 | The gate asks for lettering that does not belong, not for lettering | 2026-10-30 | active | music-jetkreate-backend |  |
| D-046 | A director is a parameter set that biases the grammar, not a prompt that describes a style | 2026-10-30 | active | music-jetkreate-backend music-jetkreate-mobile |  |
| D-047 | An unset director is the house style, not the default director | 2026-10-30 | active | music-jetkreate-backend music-jetkreate-mobile | JET-225 |
| D-048 | A director's cut rate is a rank within the song, and it is allowed to be inert | 2026-10-30 | active | music-jetkreate-backend | JET-225 |
| D-049 | A library track is an upload: one stable backend-hosted audioUrl, not a trackId everywhere | 2026-10-30 | active | music-jetkreate-backend music-jetkreate-mobile | JET-226 |
| D-050 | Library audio, cover art and director avatars are served unauthenticated, from the request's own origin | 2026-10-30 | active | music-jetkreate-backend music-jetkreate-mobile | JET-226 |
| D-051 | The review gate is a state before anchoring, opt-in per render, and the direction pass stays in the worker | 2026-10-30 | active | music-jetkreate-backend music-jetkreate-mobile | JET-228 |
| D-052 | Casting stays before the director and the director's profile steers it, as a range that biases | 2026-10-30 | superseded by D-056 | music-jetkreate-backend | JET-228 |
| D-053 | The pitch is persisted and reaches the treatment as the artist-facing contract | 2026-10-30 | active | music-jetkreate-backend music-jetkreate-mobile | JET-228 |
| D-054 | A section's shot progression is split into even runs, so a re-establish is never one clip long | 2026-10-30 | active | music-jetkreate-backend |  |
| D-055 | A human override wins over the director and is recorded as one, so a hand-edited render never pollutes the comparison | 2026-10-30 | active | music-jetkreate-backend music-jetkreate-mobile | JET-229 |
| D-056 | The cast was never empty — the director's range sets the SIZE, and the storyboard's tags only set the ordinals | 2026-10-30 | active | music-jetkreate-backend | JET-228 |
| D-057 | The cast gets portraits, but only on a render that asked for the gate | 2026-10-30 | active | music-jetkreate-backend music-jetkreate-mobile | JET-231 |
| D-058 | Fix the zod guard in the shared error handler, rather than wrapping the one v1 route that needed a 400 | 2026-11-01 | active | music-jetkreate-backend | JET-234 |
| D-059 | Gemini may transcribe lyrics instead of Whisper, per deployment | 2026-11-02 | superseded by D-061 | video-processing-backend music-jetkreate-backend |  |
| D-060 | Director portraits are served from GCS, not from this backend | 2026-11-02 | active | music-jetkreate-backend music-jetkreate-mobile | JET-235 |
| D-061 | The lyric engine is named per request, not per deployment | 2026-11-03 | active | video-processing-backend music-jetkreate-backend creater-ai-backend |  |
| D-062 | The brief offers Tall and Wide, not 1:1, and names the frame by where the video is going | 2026-11-03 | active | music-jetkreate-mobile music-jetkreate-backend | JET-241 |
| D-063 | Our song-read cache keys on the lyric engine, rather than bumping its generation | 2026-11-03 | active | music-jetkreate-backend | JET-240 |
| D-064 | Square is refused by the only model that can pin both ends of a clip, so the brief stays at two frames | 2026-11-03 | active | music-jetkreate-backend music-jetkreate-mobile | JET-241 |
| D-065 | Staging lets a named client past the captcha; production has nothing for a header to match | 2026-11-03 | active | music-jetkreate-backend music-jetkreate-mobile | JET-244 |
| D-066 | An ffmpeg call that overruns is killed and the job fails, rather than waited on | 2026-11-03 | active | video-processing-backend music-jetkreate-backend | JET-246 |
| D-067 | Pause is a non-terminal render status, not a second kind of cancel | 2026-11-03 | active | music-jetkreate-backend music-jetkreate-mobile | JET-242 |
| D-068 | A render tier buys checking and re-shooting, not a cheaper model | 2026-11-03 | active | music-jetkreate-backend music-jetkreate-mobile | JET-243 |
| D-069 | A render's cost is itemised, and the lines we cannot predict are counted rather than guessed | 2026-11-04 | active | music-jetkreate-backend music-jetkreate-mobile | JET-243 |
| D-070 | A refused shot's suggested fix is asked for once, at the blocked gate, and the fix is one call for many shots | 2026-11-04 | active | music-jetkreate-backend music-jetkreate-mobile | JET-250 |
| D-071 | One flat generation quota of 50 for every user while only internal users exist | 2026-11-04 | active | music-jetkreate-backend |  |
| D-072 | Refresh-token revocation: per-user tokenVersion, deferred (not built in JET-253) | 2026-11-05 | active | music-jetkreate-backend | JET-253 |
| D-073 | Gemini transcribes the mix AND the Demucs vocal stem, and merges them, instead of the mix alone | 2026-11-05 | active | video-processing-backend music-jetkreate-backend | JET-256 |
| D-074 | lyric-transcription and song-read answer 202 and call back when a read outlasts 20s, instead of raising the load balancer timeout | 2026-11-06 | active | video-processing-backend music-jetkreate-backend | JET-257 |
| D-075 | Story gets its own writer call before the treatment, and each location gets its own reference plate | 2026-11-06 | superseded by D-076 | music-jetkreate-backend | JET-262 |
| D-076 | Story gets its own writer call before the treatment, and each location gets its own reference plate | 2026-11-06 | active | music-jetkreate-backend | JET-262 |
| D-077 | Create flow: lyrics checked before direction, guided choices over free text, one review toggle for pros, rendering R&D server-first | 2026-11-09 | active | music-jetkreate-mobile music-jetkreate-backend video-processing-backend | JET-271 JET-272 JET-273 JET-274 JET-275 JET-276 JET-277 |
| D-078 | Feature flags and tuning live in config/flags.ts, not env | 2026-11-10 | active | music-jetkreate-backend | JET-279 |
| D-079 | Two job lanes instead of cancelling leftover segments | 2026-11-10 | active | video-processing-backend music-jetkreate-backend | JET-280 |
| D-080 | Each render makes one search-grounded call to name the song's region before casting | 2026-11-10 | active | music-jetkreate-backend | JET-288 |
| D-081 | Renders use Omni 1.2 at $0.07/s and keep 4-8s shots; 10s and 15s clips are not worth it | 2026-11-10 | active | music-jetkreate-backend | JET-292 |
| D-082 | Story writer off: a blind judge preferred shot lists without it in 5 of 6 pairs | 2026-11-10 | superseded by D-175 | music-jetkreate-backend | JET-285 JET-262 |
| D-083 | Stills-first preview and one scoped edit model for music videos | 2026-11-17 | active | music-jetkreate-backend music-jetkreate-mobile video-processing-backend | JET-325 JET-326 JET-327 JET-328 JET-329 JET-330 JET-331 JET-332 JET-333 |
| D-084 | Standard renders drop the middle-of-shot check; hero keeps it | 2026-11-17 | active | music-jetkreate-backend | JET-337 |
| D-085 | The still gate redraws split-panel stills | 2026-11-17 | superseded by D-086 | music-jetkreate-backend | JET-339 |
| D-086 | The still gate redraws split-panel stills | 2026-11-17 | active | music-jetkreate-backend | JET-339 |
| D-087 | Places come from the lyrics; a picked place is a commitment | 2026-11-17 | active | music-jetkreate-backend music-jetkreate-mobile | JET-342 JET-343 |
| D-088 | Every shot change is a cut: a clip is pinned to its own opening and closing still, never the next shot's | 2026-11-18 | active | music-jetkreate-backend | JET-350 |
| D-089 | PostHog (EU cloud) for product analytics, AI observability, evals and runtime flags; Mongo stays the record that enforces limits | 2026-11-19 | active | music-jetkreate-backend music-jetkreate-mobile | JET-372 JET-373 |
| D-090 | PostHog AI events captured by hand at our token log, not via @posthog/ai; admin audit reuses AuditLog | 2026-11-19 | active | music-jetkreate-backend | JET-372 |
| D-091 | Finished-video feedback stored per person, every cut kept as a version, post caption from chosen facts only | 2026-11-20 | superseded by D-092 | music-jetkreate-backend music-jetkreate-mobile | JET-380 |
| D-092 | Finished-video feedback stored per person, every cut kept as a version, post caption from chosen facts only | 2026-11-20 | active | music-jetkreate-backend music-jetkreate-mobile | JET-380 |
| D-093 | Lock the Studio Ink design language for the mobile app (V2) | 2026-11-23 | active | music-jetkreate-mobile | JET-397 JET-398 |
| D-094 | Over-the-air JS updates with EAS Update (expo-updates), fingerprint runtime | 2026-11-23 | active | music-jetkreate-mobile | JET-411 |
| D-095 | Deleting a project cancels its renders and keeps their plans | 2026-11-23 | active | music-jetkreate-backend | JET-388 |
| D-096 | Song reads are reused across uploads, and across users, by a hash of the audio bytes | 2026-11-23 | active | music-jetkreate-backend | JET-386 |
| D-097 | Typed lyrics are spread evenly, not aligned, and not yet burnt onto the video | 2026-11-23 | superseded by D-167 | music-jetkreate-backend video-processing-backend | JET-392 |
| D-098 | Config bundle manifest fallback order, and starters stay data in the starters bundle | 2026-11-23 | active | music-jetkreate-backend music-jetkreate-mobile | JET-412 JET-396 |
| D-099 | expo-media-library and expo-clipboard for Save to phone and Copy caption | 2026-11-24 | active | music-jetkreate-mobile | JET-406 |
| D-100 | Billing: credits as the unit, an append-only ledger as the record of truth, every AI call metered, free reshoots behind a switch | 2026-11-24 | active | music-jetkreate-backend music-jetkreate-mobile | JET-416 JET-417 JET-418 JET-419 JET-420 JET-421 JET-422 JET-423 JET-424 |
| D-101 | Billing config in one versioned collection; credits seeded at 100 per USD of cost; USD cost logging left on the old tables | 2026-11-24 | active | music-jetkreate-backend | JET-416 JET-418 |
| D-102 | Metering and charging hang off the GenerationLog sink; renders reserve then settle cumulatively; abuse controls hold in soft launch | 2026-11-24 | active | music-jetkreate-backend | JET-417 JET-419 JET-420 |
| D-103 | Onboarded music-jetkreate-web to coordination | 2026-11-24 | active | music-jetkreate-web |  |
| D-104 | Admin console reaches PostHog only through music-jetkreate-backend | 2026-11-24 | active | music-jetkreate-web music-jetkreate-backend |  |
| D-105 | Song reads: a lock per song, re-asks join the work in flight, and gates only around Demucs and Whisper | 2026-11-25 | active | video-processing-backend | JET-442 |
| D-106 | Vocal stem stays; Demucs runs in-process on every vCPU, preloaded at startup | 2026-11-25 | active | video-processing-backend | JET-443 |
| D-107 | Song reads stop cooperatively on cancel; the caller decides when nobody wants a song | 2026-11-25 | active | video-processing-backend music-jetkreate-backend music-jetkreate-mobile | JET-445 |
| D-108 | Admin force logout by a revocation time on User; takedown as a moderation flag, not a delete | 2026-11-26 | active | music-jetkreate-backend music-jetkreate-web | JET-428 JET-429 |
| D-109 | Console v2 backend: admin roles, re-auth, audit hardening, metrics store, finance store and the business defaults behind them | 2026-11-26 | active | music-jetkreate-backend music-jetkreate-web | JET-448 JET-449 JET-450 JET-451 JET-452 JET-453 JET-454 JET-455 JET-456 JET-457 JET-458 |
| D-110 | Go-to-market business defaults for the console: money, finance inputs, roles, retention, metric definitions, view-as, monitoring | 2026-11-26 | active | music-jetkreate-backend music-jetkreate-web music-jetkreate-mobile | JET-448 JET-449 JET-451 JET-452 JET-453 JET-454 JET-455 JET-457 |
| D-111 | Console charts: hand-written SVG server components in packages/ui, no chart library | 2026-11-26 | active | music-jetkreate-web | JET-461 |
| D-112 | Models are published data checked against steps and adapters in code; no gateway service | 2026-12-01 | active | music-jetkreate-backend music-jetkreate-web music-jetkreate-mobile | JET-478 JET-483 JET-484 |
| D-113 | Each render pins its resolved model per step at start; clip and still models never change mid-render | 2026-12-01 | active | music-jetkreate-backend | JET-478 JET-490 |
| D-114 | The live config version is held in Mongo; PostHog only mirrors it and switches/rolls out models | 2026-12-01 | active | music-jetkreate-backend music-jetkreate-mobile | JET-482 JET-486 |
| D-115 | Users pick models only in an opt-in Advanced section with three slots; tiers remain the default | 2026-12-01 | active | music-jetkreate-backend music-jetkreate-mobile | JET-487 JET-488 |
| D-116 | Seedance (BytePlus) clips onboarded after the App Store release, as a backend-only deploy | 2026-12-01 | active | music-jetkreate-backend | JET-491 JET-492 |
| D-117 | Sign-in through jetsynth with the backend as the confidential client | 2026-12-01 | active | music-jetkreate-backend music-jetkreate-mobile music-jetkreate-web | JET-493 JET-494 JET-495 |
| D-118 | Separate app ids and schemes per build: .dev, .staging, production unchanged | 2026-12-01 | active | music-jetkreate-mobile music-jetkreate-backend | JET-498 JET-499 |
| D-119 | Push over FCM via firebase-admin, replacing Expo push | 2026-12-01 | active | music-jetkreate-backend music-jetkreate-mobile | JET-500 |
| D-120 | Seedance 2.5 onboarded as a preview clip model; 1.5 Pro dropped | 2026-12-02 | active | music-jetkreate-backend | JET-492 |
| D-121 | Trusted users by verified email domain get generous launch limits, set in PostHog | 2026-12-02 | active | music-jetkreate-backend | JET-502 |
| D-122 | Public launch: credits enforced; Free 2000/week and 1500/day; Team plan by verified company domain; windows in each user's timezone | 2026-12-02 | active | music-jetkreate-backend music-jetkreate-mobile | JET-504 JET-505 |
| D-123 | While credits are enforced, the plan's credits are the only per-user allowance; weekly seconds switch off | 2026-12-02 | active | music-jetkreate-backend | JET-504 |
| D-124 | Hero tier = best of 2 takes per shot, stricter clip QA, up to 3 attempts; tiers own their retake budget again | 2026-12-07 | active | music-jetkreate-backend | JET-515 JET-516 |
| D-125 | Load limits stay in-process (semaphore + pending-job counter + caller retry), no Pub/Sub, until the video service scales horizontally | 2026-12-08 | active | video-processing-backend music-jetkreate-backend | JET-511 JET-512 |
| D-126 | Render QA reads with the Gemini Decisions API, not flash; shadow first | 2026-12-08 | superseded by D-127 | music-jetkreate-backend | JET-525 JET-526 |
| D-127 | Render QA reader is chosen in the model catalog (config), with Decisions available and shadowed first | 2026-12-08 | active | music-jetkreate-backend | JET-525 JET-526 |
| D-128 | Bhojpuri gets its own director; reference images are QA'd; the special request is never baked raw | 2026-12-08 | active | music-jetkreate-backend | JET-527 |
| D-129 | Onboarded iris to coordination | 2026-12-09 | active | iris |  |
| D-130 | Music module inside iris follows the iris design language | 2026-12-09 | active | iris |  |
| D-131 | Music render lifecycle is one typed function in iris (render-phase) | 2026-12-09 | active | iris | JET-529 |
| D-132 | List paging: plain array always, next cursor in X-Next-Cursor, keyset on updatedAt+id | 2026-12-14 | active | music-jetkreate-backend iris | JET-536 |
| D-133 | Reported render phase never trails the shots; fixed server-side only | 2026-12-15 | active | music-jetkreate-backend iris music-jetkreate-mobile | JET-539 |
| D-134 | Feature flags only gate user-facing availability; quality and prompt fixes ship directly | 2026-12-15 | active | music-jetkreate-backend iris | JET-540 JET-541 JET-542 JET-543 JET-533 JET-544 |
| D-135 | Director v2 stays on /api/v1: references are Elements, co-directing lives inside the review state | 2026-12-15 | active | music-jetkreate-backend iris | JET-542 JET-543 JET-544 |
| D-136 | Standard and hero stills draw on Nano Banana 2; demo stays on lite | 2026-12-15 | superseded by D-166 | music-jetkreate-backend | JET-540 |
| D-137 | Camera and light are chosen per shot from its action and place, within the director's own vocabulary | 2026-12-15 | active | music-jetkreate-backend | JET-540 |
| D-138 | Lip sync on Seedance sends the vocal stem as reference_audio and films lip-sync shots from portrait-asset references, never a start frame | 2026-12-17 | superseded by D-156 | music-jetkreate-backend video-processing-backend | JET-560 |
| D-139 | Lip sync is measured, not judged: av-offset gates sync, sung blocks are filmed as long takes, and the engine is a resolver step (Seedance now, Kling later) | 2026-12-18 | active | music-jetkreate-backend video-processing-backend | JET-568 JET-566 |
| D-140 | Providers live in src/providers; the pipeline asks clip capabilities, never provider names | 2026-12-18 | active | music-jetkreate-backend |  |
| D-141 | Lip sync parked until we have a dedicated lip-sync model; code and requests kept | 2026-12-18 | superseded by D-156 | music-jetkreate-backend iris | JET-568 JET-566 JET-560 JET-565 |
| D-142 | QA rules and directors become versioned config bundles, edited in Atlas; real places only from team-uploaded licensed photos | 2026-12-18 | superseded by D-143 | music-jetkreate-backend iris | JET-533 JET-571 JET-572 |
| D-143 | QA rules and directors become versioned config bundles, edited in our admin console (music-jetkreate-web); real places only from team-uploaded licensed photos | 2026-12-18 | active | music-jetkreate-backend music-jetkreate-web | JET-533 JET-571 JET-572 JET-575 |
| D-144 | Video analysis reuses the JET-511 heavy-slot gate (threads), not a new asyncio subprocess limiter | 2026-12-18 | active | video-processing-backend | JET-577 |
| D-145 | Director studio reads reference videos from YouTube and public GCS links; only grammar is kept | 2026-12-18 | active | music-jetkreate-backend video-processing-backend music-jetkreate-web | JET-579 JET-580 |
| D-146 | Library places: real photos are inspiration, renders use approved four-view sheets; credits kept on every sheet | 2026-12-20 | active | music-jetkreate-backend music-jetkreate-web | JET-582 |
| D-147 | One platform wallet: Iris ledger pays every music render; Atlas manages music money and people | 2026-12-21 | superseded by D-150 | iris music-jetkreate-backend music-jetkreate-web | JET-585 JET-586 JET-587 |
| D-148 | Video reads go async (202 + job poll) instead of raising the load balancer timeout | 2026-12-21 | superseded by D-149 | music-jetkreate-backend video-processing-backend | JET-588 |
| D-149 | Video reads go async (202 + job poll) instead of raising the load balancer timeout | 2026-12-21 | active | music-jetkreate-backend video-processing-backend | JET-588 |
| D-150 | Unified wallet first: Iris holds and charges every music render; plans, limits, Team and freeze stay in music | 2026-12-21 | superseded by D-151 | iris music-jetkreate-backend music-jetkreate-web | JET-585 JET-586 JET-587 |
| D-151 | Iris owns all music billing: plans, credits, price and per-plan/per-person music limits; music keeps cost measurement and safety switches | 2026-12-21 | superseded by D-152 | iris music-jetkreate-backend music-jetkreate-web music-jetkreate-mobile | JET-585 JET-586 JET-587 |
| D-152 | Music uses Iris plans as Studio does: shared Plans → Access model rules, queue limits and price rules; music_limits only for renders a day, song length and freeze | 2026-12-21 | active | iris music-jetkreate-backend music-jetkreate-web | JET-585 JET-586 JET-587 |
| D-153 | Omni is music's floor: music uses gemini-omni-1.2-flash even when Access locks it, never refuses a render for a locked model | 2026-12-21 | superseded by D-154 | iris music-jetkreate-backend | JET-585 JET-587 |
| D-154 | Omni is music's floor: music uses gemini-omni-1.2-flash even when Access locks it, never refuses a render for a locked model | 2026-12-21 | active | iris music-jetkreate-backend | JET-585 JET-587 |
| D-155 | Clip resolution is set per quality in the model catalog and priced at its own rate | 2026-12-23 | active | music-jetkreate-backend | JET-597 |
| D-156 | Lip sync returns on Seedance 2.5: voice in a black-screen reference video, sound off; Kling or TBDub added after filming for other models later | 2026-12-25 | active | music-jetkreate-backend video-processing-backend iris | JET-568 JET-606 JET-608 |
| D-157 | One video model films a whole music video; models are never mixed | 2026-12-25 | active | music-jetkreate-backend | JET-568 JET-603 |
| D-158 | All ffmpeg work lives in video-processing-backend; the music backend runs none | 2026-12-25 | active | music-jetkreate-backend video-processing-backend | JET-604 JET-605 |
| D-159 | The reference picture maker lives in the music backend | 2026-12-27 | active | music-jetkreate-backend iris music-jetkreate-mobile | JET-624 |
| D-160 | Given lyrics are timed by their own endpoint and burnt through timedLyrics, not by changing song-read | 2026-12-28 | active | video-processing-backend music-jetkreate-backend | JET-628 |
| D-161 | Voice split into lead and backing is parked after a first trial, with no service code | 2026-12-28 | active | video-processing-backend music-jetkreate-backend | JET-630 |
| D-162 | omniASR CTC 300M v2 replaces MMS_FA as the forced aligner | 2026-12-28 | active | video-processing-backend | JET-628 |
| D-163 | Someone made up is drawn whole, as one matching set | 2026-12-28 | active | music-jetkreate-backend iris music-jetkreate-mobile | JET-635 |
| D-164 | One set of lyrics: the stored song read feeds story, cast and captions | 2026-12-29 | superseded by D-165 | music-jetkreate-backend video-processing-backend | JET-640 |
| D-165 | The stored song read is the one set of lyrics for story, cast and captions | 2026-12-29 | active | music-jetkreate-backend video-processing-backend | JET-640 |
| D-166 | Every picture draws on Nano Banana 3, on every quality | 2026-12-29 | active | music-jetkreate-backend | JET-647 |
| D-167 | Lyrics a person gives are kept for them alone and timed to the voice | 2026-12-29 | active | music-jetkreate-backend video-processing-backend | JET-629 |
| D-168 | Lyric fixes are sent by line id and change only that line; text-only saves keep replacing | 2026-12-29 | superseded by D-169 | music-jetkreate-backend iris music-jetkreate-mobile | JET-632 |
| D-169 | Lyric fixes go line by line, by id; a text-only save still replaces only text | 2026-12-29 | active | music-jetkreate-backend iris music-jetkreate-mobile | JET-632 |
| D-170 | Mobile adds expo-image-picker for the camera and the phone's photos | 2026-12-29 | superseded by D-171 | music-jetkreate-mobile | JET-646 |
| D-171 | Mobile adds expo-image-picker for the camera and the phone's photo library | 2026-12-29 | active | music-jetkreate-mobile | JET-646 |
| D-172 | Films are planned on Gemini 4 Carbon; the scene plan and the rest stay on Gemini 3.6 Flash | 2026-12-30 | active | music-jetkreate-backend | JET-665 |
| D-173 | Swap only the camera moves that measurably cut away, and draw crowds from a full place picture | 2026-12-30 | active | music-jetkreate-backend | JET-662 |
| D-174 | Cuts and shot lists do not follow a listen to the voice; story clips keep eyes off the camera | 2026-12-30 | active | music-jetkreate-backend | JET-569 |
| D-175 | One story writer, always on, with no critic | 2026-12-30 | active | music-jetkreate-backend | JET-663 JET-664 |
| D-176 | Echoes never move lips in the first lip-sync release | 2026-12-30 | active | music-jetkreate-backend iris music-jetkreate-mobile | JET-568 JET-631 JET-667 JET-668 JET-669 |
| D-177 | The action chooses the camera, not its place in the section | 2027-01-02 | active | music-jetkreate-backend | JET-684 |
| D-178 | The talk with the director is sent as blocks, and never changes the film until one update | 2027-01-02 | active | music-jetkreate-backend iris music-jetkreate-mobile | JET-687 |
