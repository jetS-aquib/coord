# Archived handoff notes — music-jetkreate-mobile/aquib-n

### 2026-12-30T14:00:41+05:30
**Done, not committed:** JET-608, following Iris JET-606: all directors, 11 offline in the server's order; Video model on Ready for this film only (clip-model.ts, use-clip-model.ts); a Lip sync switch that follows `lipSync` on GET /models; Who sings on the call sheet (who-sings.tsx). LIP_SYNC is gone: singer and echo choices on Lyrics follow the model too.
**Checked:** tsc, 19 checks (new models-check.mts); Ready, Director and the Who sings card on an iPhone simulator with made-up answers. Not Android (Pixel_9 is frozen), not the real backend, no film started.
**Next:** commit yes. Lip sync itself waits for JET-568, so 608 stays on go until a real lip-sync film.

### 2026-12-30T12:53:00+05:30
**Done, committed (e9ef901), not pushed:** JET-660: useGoodPart in src/features/create/good-part.ts, used by clip-player.tsx (loops) and shot-reel.tsx (moves on). It stops 0.25 s early because expo-video has no end time and JS hears the clock late. JET-646's photo fix is committed (6e1ec9f), not pushed.
**Checked:** tsc, all 18 checks; made-up clips recorded on an iPhone simulator and a throwaway Android emulator. With 0.25 s one slip of about 0.65 s on Android with three virtual devices running, none in later runs. Not a real film or phone. The Pixel_9 emulator (5554) froze during the test and needs a restart.
**Next:** the dev's check on a real film and phone.

### 2026-12-30T12:14:27+05:30
**Done, not committed:** JET-646 fix in src/lib/photos.ts (on Android the picker reports the original's type and size, so HEIC and over-10 MB photos were refused), and a plain sentence for a lost connection in src/lib/plain-error.ts, with a check.
**Checked:** new Android build on the emulator with the real local backend: camera, library, HEIC, a 38 MB photo, refused permission, photo read, set price. tsc, all 18 checks. Nothing drawn, no credits spent.
**Next:** commit yes; iPhone build (ios/ is from 21 Dec, no camera) and a real Android phone; then coord review 646.

### 2026-12-29T18:42:17+05:30
**Done, committed (bc45616), not pushed:** JET-634 (lyric-rows.ts, line-editor.tsx, lyrics.tsx, manual-lyrics-sheet.tsx, lib/lyrics-file.ts), JET-645 (people.tsx, person-card.tsx, photo-tray.tsx; pictures and photo support now live in create-context; the pitch gets `references`), JET-646 (expo-image-picker, D-171; photo-sources.tsx, lib/photos.ts). Same rules and words as Iris. Test steps are filled in.
**Checked:** tsc, all 18 checks. 634 and 645 on the Android emulator with a made-up server, on a build without the camera module, which showed the file picker as it should. Not on iPhone or the real backend. The camera and photo library have never been run: they need a new build.
**Next:** your check of 634 and 645; a new build to try 646. README.md, app.config.ts, buildNumber in app.json and the android/start scripts in package.json were changed before this and are not part of it.

### 2026-12-29T12:02:59+05:30
**Done:** JET-627 part 2 committed as 2811e73 and JET-637 as 26f3967, not pushed. Test steps filled in, both sent for the dev's check, artifact updated.
**Next:** the dev's check, best with JET-635 on the backend. JET-634 (lyrics on mobile) waits for JET-629 and JET-632.

### 2026-12-28T18:32:06+05:30
**Done, not committed:** JET-637: `viewsOf(set)` in features/create/pictures.ts names the pictures from `made.wholeBody`; lib/pictures.ts used to drop that field. JET-627 part 2 is uncommitted in the same tree and shares picture-result.tsx and pictures.ts, so commit it first, then JET-637.
**Checked:** tsc, all 18 checks, Android emulator against a stub. Not iPhone, not the real backend (JET-635 is uncommitted there).
**Next:** the two commit yeses, then Test steps, `coord review` and the artifact for both.

### 2026-12-28T13:25:11+05:30

JET-627 part 1 committed as 4144222, not pushed: call sheet cards (film-items.tsx) and the picture sheet (picture-sheet.tsx, picture-result.tsx), rules in features/create/pictures.ts. Cards show only when the film sends items and the prop price call works. tsc and all 18 checks pass; Android emulator against a stub, not iPhone or a real backend. Next: part 2, the same maker plus prop and crowd photos on Direction, then Test steps and review.

### 2026-12-28T01:39:07+05:30

JET-612 committed as d103f3b, not pushed. Own photos on Direction (photo-tray, photo-sheet, references.ts, lib/photos.ts), marked on the call sheet. The section shows only if the server accepts photos, asked with a start request that cannot start anything. The shared sheet now rises above the keyboard on every screen. Camera and the iPhone photo library need expo-image-picker and a new build; only pickPhotos() would change. tsc and all 17 checks pass; Android emulator against a stub, not iPhone or a real backend. Next: JET-627.

### 2026-12-26T21:24:56+05:30

JET-621 committed as 49e8276, not pushed: the bill's line names in src/lib/credit-fit.ts now match Iris, with scenes for shots; song and lyrics are two lines. tsc and all 16 checks pass; not looked at on a screen. The Credits screen (src/lib/credits-breakdown.ts) keeps its own names, outside this request. Next: your check.

### 2026-12-26T20:44:02+05:30

JET-619 built and committed as 4d7d852, not pushed. All wording is in src/lib/credit-fit.ts (billLine, billRows, editCost, offerLine), checked by scripts/credits-check.mts; the bill is src/features/video/film-bill.tsx. Says free only at 0%, and says checks are still charged, because the backend's edit price leaves them out. tsc and all 16 checks pass. Run on the Android emulator against a stub, with and without the new fields; not on iOS or a real backend. Next: your check.

### 2026-12-26T19:30:40+05:30

JET-611 built. First part committed as 8326a03 (not pushed); second part as 45f3a49 (not pushed): failed stills and Film anyway, motif, percent and time left, start errors with an action that can work, 409s said in words then reloaded, web's button words. src/lib/plain-error.ts holds the wording rules (node scripts/errors-check.mts; no npm script, because package.json has other uncommitted changes). tsc and all 16 check scripts pass. Run on the Android emulator against a stub; not on iOS or a real backend. Next: your check. Do not open batch 3.

### 2026-12-26T18:38:23+05:30

JET-610 + JET-599 committed as 1f0f132, not pushed. Home loads 24 videos at a time (src/lib/library.ts holds the merge, shelf and label rules; scripts/library-check.mts checks them), All / Finished / Drafts, stopped films say Stopped. Model and resolution show on the finished screen and the video page when the server sends filmedOn. tsc and check scripts pass; run on the Android emulator against a stub server, not against a real backend and not on iOS. eslint does not run here (eslint/config missing). Next: JET-611.

### 2026-12-02T14:00:00+05:30

JET-501: @react-native-firebase/app+messaging v27, expo-build-properties (dynamic frameworks), expo-nse-plugin with our own native/nse/NotificationService.m (poster image). lib/push.ts: register after sign-in once allowed, onTokenRefresh, DELETE on sign-out; permission asked after create-and-render starts; PushRouter in _layout opens /video/{projectId} from killed/background/foreground (Android foreground Alert). All gated on firebase/<variant>/ files existing (extra.push). tsc clean; expo config resolves with dummy files; not prebuilt or run. Next: Firebase files + Push capability on the three App IDs + NotificationService App IDs, dev build, device test against JET-500.

### 2026-12-01T19:45:00+05:30

JET-498: app.config.ts variants, eas.json APP_VARIANT per profile, npm run ios/android build .dev, RETURN_TO from the installed app id, native-intent accepts all three schemes, OTA scripts set APP_VARIANT (fingerprint differs per variant). README + ota-runbook updated. Verified with expo config for all three and fingerprint:generate. Not built on EAS: register .dev/.staging App IDs (Sign in with Apple) first. Next: JET-499 backend, then EAS builds.

### 2026-12-01T19:10:00+05:30

JET-497: expo-apple-authentication added, usesAppleSignIn in app.json, signInWithApple() in lib/auth (hex nonce, POST /api/auth/apple), native button under JetSynth behind PostHog apple-sign-in. tsc + iOS export clean; entitlement present in config. Not run on an iPhone. Next: rebuild dev client, enable the capability on the App ID, device test, commit with JET-494.

### 2026-12-01T18:10:00+05:30

JET-494: PKCE + openAuthSessionAsync to /api/auth/jetsynth/start, exchange, fetchProfile on /api/users/one; deleted create-account and verify; +native-intent keeps the Android auth redirect off the router. tsc + Android export clean; not run on a device. Next: device test against a backend with JETSYNTH_* set, then commit.

### 2026-12-01T15:30:00+05:30

Built JET-488 on top of backend JET-487 (uncommitted there too). New src/lib/models.ts + (app)/models.tsx; Settings shows Advanced only when the server says advanced; Ready shows effective picks. Render does not send `models` (saved picks apply server-side; noted on the request). tsc clean; eslint config broken locally (eslint/config missing). Next: test on device with the flag on, then commit.

### 2026-11-25T11:58:24+05:30

Session ended while on JET-406. Touched: src/app/(create)/working/[id].tsx. Nothing committed. (written automatically — no one said what is next)

### 2026-11-24T12:23:42+05:30

Session ended while on JET-409. Touched: src/features/create/stage-rail.tsx. Nothing committed. (written automatically — no one said what is next)

### 2026-11-24T01:00:00+05:30

Drew and uploaded 20 config stills (backend draw-config-art), seeded all bundles into local Mongo. Built JET-413 + JET-409 (agent, verified: tsc, 11 checks incl. new check:config, Android export). Fixed timeline on long songs (fixed columns), lyrics preview redesign with real caption colours (video service luxury/gold look BGR-swapped -> blue; worth a ticket). Waiting: user makes sign-in video in app (I cut a 6s muted loop and bundle it); commit go-ahead; backend art commit.

### 2026-11-23T23:00:00+05:30

Built JET-400, 401, 404, 407 (three parallel agents, integrated and checked). tsc clean, all check:* pass, Android export bundles; not seen on a device. Stubs: resend code (JET-385), Google (JET-384), style stills / password rule / legal links (JET-413), lyric-look previews (JET-233), auth backdrop image. lib/waveform.ts kept for planning-stage. Next: device test, commit go-ahead, coord review.

### 2026-11-23T21:00:00+05:30

Implemented JET-399, 402, 403 against backend 23580cc (create-and-render, list thumbnailUrl/progress, plan failure, allowance, delete stops render). Film now is one server call; createStoryboard/saveProject removed from the app. tsc clean, all check:* pass (new check:title), Android export bundles. Not seen on a device. Test steps filled on all three. Skipped: long-press Rename (no partial-update endpoint). Next: device test, commit go-ahead, coord review.

### 2026-11-23T19:30:00+05:30

Implemented JET-411, 397, 398 (nothing committed; notes with full detail on each request). expo-updates added (D-094): existing dev builds must be rebuilt or the app crashes at import. tsc clean; Android export bundles. Not yet seen on a device. ESLint isn't installed, so `expo lint` can't run. Can't move the three to review: `coord review` needs Test steps and the CLI has no way to set them after `new`; test steps are in each thread. Next: user rebuilds the dev client, checks, and says commit; then V2-2/V2-3 screens (Working, video-studio panel, edit-bar bar still use old layouts).

### 2026-11-23T18:00:00+05:30

Remote config design note docs/ux-revamp-v2/REMOTE_CONFIG.md (OTA + versioned bundles behind PostHog 'ui-config' pointer + content-block renderer; no full server-driven UI). Filed JET-411/412/413. Revised unapproved JET-384 (adds Google sign-in), 396 (starters = bundle), 404, 407 (UI now, wiring in auth batch), 409, 410 (QA no longer waits on push). Deprioritised 384/385 to B7 pre-release auth, 393/408 to B9 last. Batches on the artifact with approve commands. Next: user approves B0/B1/B2.

### 2026-11-23T17:00:00+05:30

Locked Studio Ink (D-093). Filed backend JET-384 (Google ID token, security), 385 (send+resend verification code, mobile signups dead-end today), 386 song-read by content hash, 387 list thumbnail+progress, 388 delete cascade, 389 detail additions (castTags, video time, cast summary, recipe), 390 plan failure cause, 391 create-and-render one call, 392 manual lyrics, 393 push, 394 estimate typical+allowance, 395 director why, 396 starters. Mobile JET-397..410 with 'Depends on:' lines. Notes added to JET-371, JET-376. Next: user approves backend tickets, implement backend (384, 385 first), then mobile.

### 2026-11-23T15:30:00+05:30

V2 design language: 7 docs in `docs/ux-revamp-v2/` + artifact https://claude.ai/artifact/7JdVEQRYBCeC5G1VveG3fM. Direction Studio Ink (warm charcoal #121110, ivory #F2ECE4, cue coral #FF7759 for live states only, Instrument Serif + Geist + Geist Mono). Starter library judged feasible (draft prefill); backend request to file on approval. Next: user approves direction, then V2-0/V2-1.

### 2026-11-23T12:45:00+05:30

Pre-release UX audit, docs only: `docs/ux-revamp/` (README + 6 docs, 27 emulator screenshots). 46 findings (third pass: auth + one real render on dev, Zaaya Hook 27s, throwaway ux.audit.1123@example.com left unverified in dev DB): 7 P0 (incl. JET-371 memory kill reproduced: lowmemorykiller took the app when the file picker opened), ~5-6 days (iOS exits on call sheet/working, keep draft on failed start, song-read failure outcomes, stopped cause + delete, render_limit as final + allowance). 8 backend requests proposed, NOT filed (incl. BE-6 shots[].castTags on detail, BE-7 list thumbnailUrl) (BE-1 reuse song reads by content hash: `SongReadV1` keyed on audioUrl, so every re-upload re-transcribes). One real upload + song read of Zaaya.mp3 made; nothing filmed or deleted. Next: user reviews README, approves Phase 1, decides which BE requests to file.

### 2026-11-19T17:14:30+05:30

Session ended while on JET-376. Touched: JET-376-release-forgot-password-on-the-sign-in-s.md. Nothing committed. (written automatically — no one said what is next)

### 2026-11-17T18:39:11+05:30

Session ended while on JET-223. Touched: src/lib/generation.ts, src/app/(create)/brief.tsx, src/features/create/song-window-picker.tsx, src/app/(create)/audio.tsx. Nothing committed. (written automatically — no one said what is next)

### 2026-11-10T00:42:14+05:30

Session ended while on JET-223. Touched: src/app/(create)/lyrics.tsx, i-want-you-to-piped-harbor.md, product-values-and-flow.md, src/app/(create)/ready.tsx, src/features/create/direction.ts, scripts/direction-check.mts, src/features/create/special-check.tsx, src/features/create/narration.ts, +1 more. Nothing committed. (written automatically — no one said what is next)

### 2026-11-10T05:00:00+05:30 (JET-274, mobile half)

`features/create/narration.ts` (deck + `check:narration`); working detail line uses
`narrate()` while running, falls back to `describeRender` without a stage. Warnings
panel is one sentence + "Tap to see". Library row unchanged (no render state on list).


### 2026-11-10T00:18:54+05:30

Session ended while on JET-223. Touched: src/app/(create)/lyrics.tsx, i-want-you-to-piped-harbor.md, product-values-and-flow.md, src/app/(create)/ready.tsx, src/features/create/direction.ts, scripts/direction-check.mts, src/features/create/special-check.tsx. Nothing committed. (written automatically — no one said what is next)

### 2026-11-10T03:00:00+05:30 (JET-273, mobile half)

`features/create/special-check.tsx` (inline card), `understandSpecial` in generation.ts,
draft `understood: { for, ingredients }`; directionBody sends `ingredients` only when
`for` matches the current special text (check:direction covers it). brief.tsx reads on
Continue. Not run on a device. Brief/treatment needs[] and the render-review hold are
still unbuilt on the backend (contract says so).


### 2026-11-09T23:56:17+05:30

Session ended while on JET-223. Touched: src/app/(create)/lyrics.tsx, i-want-you-to-piped-harbor.md, product-values-and-flow.md, src/app/(create)/ready.tsx, src/features/create/direction.ts, scripts/direction-check.mts. Nothing committed. (written automatically — no one said what is next)

### 2026-11-10T01:00:00+05:30 (JET-272, mobile half)

`features/create/direction.ts` (pure, `npm run check:direction`): groups, fallback
catalogue, `chosen()` (pick > ranked[0]), `directionBody()`, `directionText()`.
Draft holds picks/special/options instead of answers; answers.ts and its check
deleted. brief.tsx: chip groups + style + optional special; working saves
`direction` and the same choices as `prompt`. Not run on a device.


### 2026-11-09T23:40:16+05:30

Session ended while on JET-223. Touched: src/app/(create)/lyrics.tsx, i-want-you-to-piped-harbor.md, product-values-and-flow.md, src/app/(create)/ready.tsx. Nothing committed. (written automatically — no one said what is next)

### 2026-11-10T00:10:00+05:30 (JET-271, mobile half)

New `ready.tsx` between brief and working: shape, quality rows with prices from
`estimatePrices`, lyrics on/style/position (moved off brief), "Let me review the plan
first" (draft.reviewFirst, default off). startRender takes `review`; working sends
reviewFirst, forced true for a resumed project (never saw Ready) or when the price
failed. Brief's button is now Continue -> ready. Not run on a device.


### 2026-11-09T03:30:58+05:30

Session ended while on JET-223. Touched: src/app/(create)/lyrics.tsx, i-want-you-to-piped-harbor.md, product-values-and-flow.md. Nothing committed. (written automatically — no one said what is next)

### 2026-11-09T04:00:00+05:30 (D-077 P0, mobile only)

Done: lyrics as a SectionList with "Play this part" (stops at the part's end) and
follow via scrollToLocation; "Part n" everywhere via partName() (song-read.tsx);
"Song catalogue" / "Browse songs"; working idle button "Start filming"; plan's Start
filming disabled when the sheet never loaded; Change the direction refills the draft
from the resumed project; share Alert -> link + file glyphs, inline error; visible
em-dashes gone; MOBILE-DESIGN.md glossary, stale leave rule fixed, delete removed
pending JET-278 (DELETE has no owner check). Next: P1 waits on JET-271/272.


### 2026-11-09T01:22:58+05:30

Session ended while on JET-223. Touched: src/app/(create)/lyrics.tsx. Nothing committed. (written automatically — no one said what is next)

### 2026-11-09T02:00:00+05:30 (JET-266, mobile half)

New `src/app/(create)/lyrics.tsx`: tap a line plays from it, playing line follows the
audio, Edit/Done turns lines into inline fields, cleared line = removed (struck
through, Undo). Continue PUTs every line via `saveLyrics` only when something changed
since the last save (`lyricsToSend`, checked in `npm run check:lyrics`). audio's
Continue goes here only when the read has words. Nav Read updated. Not run on a
device. Edits reach the call sheet now; the burnt captions wait on JET-267.


### 2026-11-03T16:44:10+05:30

Session ended while on JET-223. Touched: app.json, eas.json. Nothing committed. (written automatically — no one said what is next)

### 2026-11-03 (JET-244, the narrow half) — a TestFlight tester can sign in, on staging only

The backend's half is in and the contract is exact: header `X-Client`, value
compared with `.trim()` and no case folding against `CAPTCHA_BYPASS_CLIENT`,
read on login and register as `req.get('x-client')`.

Most of the mobile line was already written when I got here. What I changed is
that it was a **string literal in one of two header builders**. `api.ts` has
two: `buildRequest`, and `refresh()`, which deliberately bypasses `api()` so it
cannot recurse and was building its own headers without the client. Both now
spread one `CLIENT` constant. The drift that matters is not a missing header,
it is a letter: the backend matches exactly, so `Mobile` or `mobile ` would not
fail loudly, it would put one route back behind a captcha this client cannot
answer.

Deliberately NOT sent on the GCS upload in `uploads.ts` — that PUT goes to a
signed Google URL, not our host, and our client name has no business there.

`.env`'s note said production mobile auth was "not filed yet", which was true
when it was written. It now names JET-244 and spells out the part that bites:
**staging sets the flag, production does not**, so `EXPO_PUBLIC_API_URL` on a
TestFlight build has to be staging. The header is a hint, not a credential, and
anyone can send it — that is the trade D-065 records, taken for a closed test
group against a backend with no real users.

JET-244 stays open. Attestation is the actual fix and nobody has built it.

### 2026-11-03T15:58:40+05:30

Session ended while on JET-223. Touched: app.json, eas.json. Nothing committed. (written automatically — no one said what is next)

### 2026-11-03 (JET-241 answered) — the brief stays at two frames, and now for the right reason

Square is off, and the ticket is worth reading before anyone reopens this. The
spike came back free: `400 value '1:1' is not supported for
'response_format.aspect_ratio'` on gemini-omni-1.1-flash, never billed. Had
steps 2 to 6 been written first we would own a route that accepts '1:1' and a
generator that throws on it, several dollars of stills later.

**The reason I filed it with was wrong, which is why the comments changed.**
I wrote that the route's zod enum was what refused square. The enum is a
symptom. `omni` is the only model in the registry that supports an END frame,
and pinning both ends is what lets every clip render once and lands the seams
at 2.2 to 2.4. Every model that does offer 1:1 is start-frame-only, so a square
song would be serially generated with visible cuts: a worse video, not the same
video in a different shape. D-064 names the condition to revisit — a model that
takes an end frame AND 1:1 — and that is a provider release, not work here.

Touched only the two comments that were telling the wrong story
(`lib/generation.ts` on `Aspect`, `brief.tsx` on `ASPECTS`) and the plan's 9.1,
9.2 and ticket rows. No behaviour changed: the brief was already two segments,
which is the point. D-062 still holds; D-064 closes the clause in it that said
the third was coming.

### 2026-11-03T15:48:41+05:30

Session ended while on JET-223. Touched: app.json, eas.json. Nothing committed. (written automatically — no one said what is next)

### 2026-11-03 (later) — the app stopped looking like the Expo template

Wired `JetKreateMusic-Icons` from the platform root into this app. Native dirs
are gitignored here, so this is CNG: `app.json` is the only source of truth and
`eas build` regenerates the icon catalogs. The kit's own `ios/` and
`android/res/` folders are for a native project and are not used.

Assets copied into `assets/images/`, the Expo template ones deleted:
`assets/expo.icon/` (the template's icon-composer bundle, which `ios.icon`
pointed at), the three `android-icon-*.png`, and `favicon.png`. `icon.png` is
RGB with no alpha, which is what App Store Connect requires, and the kit says
it QA'd the Android foreground against circle, squircle and teardrop masks.

**The splash is on the app's canvas, not the icon's background.** The kit's
`#0B0B10` is the icon's own field; the splash uses `canvas` from
`theme/tokens.ts` instead, `#fafaf8` light and `#0d0e11` dark, with the
transparent 2048 symbol at `imageWidth: 180`. `app/index.tsx` already said
"same background as the splash, so there is no flash between them" while the
splash was Expo's `#208AEF` blue. It is true now.

`name` is "JetKreate Music" now; `slug` is untouched, because that is what EAS
identifies the project by.

`eas.json` is new: remote versioning with `autoIncrement`, and
development/preview/production profiles that each name an EAS **environment**
rather than carrying any value. Deliberate: the three `EXPO_PUBLIC_*` are
inlined at build time and the real ones live only in gitignored `.env.local`,
so a cloud build with nothing set would ship the committed placeholders and
point at localhost. `submit.production` carries the team id and nothing else,
so the first `eas submit` prompts for the Apple ID rather than this file
guessing at it.

**Not verified, and say so to anyone who asks:** no prebuild was run. Running
`expo prebuild --clean` would have wiped the working `ios/` with its installed
Pods, which is not a thing to do to somebody's machine to check an icon. What
is verified is that `expo config` resolves, every declared path exists, and the
dimensions and alpha are right. The generated catalogs are a device check.

Next: JET-244 is the real blocker and it needs approving and then building.
Before any build, somebody has to run `eas init` and set the three env vars on
the production environment.

### 2026-11-03 — Batch 9 read, marked, and the frame picked up

Went through Batch 9 of the Render Pipeline Delivery Plan row by row and marked
the mobile side of it in the plan itself.

Already in and committed: **9.7** (re-attach through JET-198, which is also why
a 409 on start resolves through the lookup rather than by parsing the conflict
prose), **9.8** (lyrics on by default with the style picker, JET-234), **9.6's
resume half** (JET-239), and the **narration half of 9.9** — every line carries
a real count off the real plan and the planning phase shows the crew's own last
line off the wire. The ETA is the open half of 9.9 and it is ours: the numbers
to derive one from are on every poll tick already, so it needs no ticket.

Picked up **9.1**, and the thing worth remembering is that it was never
blocked. The render route has taken `aspectRatio` since v1 shipped,
`shotListV1` has had a framing ladder per aspect since 7.7,
`renderOrchestratorV1` threads it into the stills and the plate, and
`omniVideoService` passes it to the model. Mobile sent
`const ASPECT_RATIO = '9:16'` on every call. The frame now lives on the create
draft, goes out on the project save and on the render, and the brief asks for
it as **Tall / Wide** rather than as a ratio.

Two segments, not three, and that is D-062: the route validates
`z.enum(['16:9','9:16'])`, so a square segment would be a control that returns
a 400, and `thumbnails.ts` would draw landscape stills under square clips
anyway. Filed as JET-241, which spikes one square clip for about a dollar
before any of it is written.

Also filed, both of them things the brief could draw today and has nothing to
send: **JET-242** pause, **JET-243** a budget tier plus a cost before the money.
9.3 and 9.4 already had tickets from the backend side (JET-232, JET-233) and
the plan's ticket table now carries those ids.

Next: the three need `coord approve`, nothing in mobile is blocked meanwhile.
The 9.9 ETA is the next mobile-only piece. One finding not acted on:
`components/segmented.tsx` segments are `minHeight: 40` against a 44pt floor,
across settings, the shot override and now the brief. One token, three screens,
and not mine to change unasked.

### 2026-11-02T12:25:20+05:30

Session ended while on JET-223. Touched: src/features/create/caption-style-sheet.tsx, src/features/create/lyrics.ts, scripts/lyrics-check.mts. Nothing committed. (written automatically — no one said what is next)

### 2026-10-30T17:15:12+05:30

Session ended while on JET-223. Touched: src/app/(create)/plan.tsx, src/features/create/shot-override.tsx, src/features/create/shot-change.ts, scripts/plan-check.mts. Nothing committed. (written automatically — no one said what is next)

### 2026-10-30T12:17:22+05:30

Session ended while on JET-220. Touched: MOBILE-DESIGN.md, src/features/create/directors.ts, src/lib/generation.ts, src/features/create/create-context.tsx, src/app/(create)/director.tsx, src/app/(create)/library.tsx, src/app/(create)/_layout.tsx, src/app/(create)/audio.tsx, +4 more. Nothing committed. (written automatically — no one said what is next)

### 2026-10-30T12:55:00+05:30 — what the first device run found, both mapping faults

The library screen crashed on open: `page.genres` is `Array<{id, name}>`, not
`string[]`, so the chip rendered an object. The useful half of that bug is the
second one it exposed — **the bundled director ids were mine, not theirs**.
`features/create/directors.ts` shipped `close` / `floor` / `frame`;
`render/directorsV1.ts` ships `stays-close` / `fills-floor` / `holds-frame`,
and `resolveDirectorV1` answers an unknown id with the house style. So the
fallback path would have shown three cards, taken a tap, and rendered as
though nobody had chosen. It never fired on this device because the list call
succeeded, which is exactly why it was worth finding now. The ids and the copy
are transcribed from their file and the comment says the ids are the contract.

Also mapped properly while in there: `previewUrl` for the player and
`audioUrl` for the pick, which are the same string today and are two fields on
purpose.

### 2026-10-30T12:40:00+05:30 — Batch 8's mobile half, built against two tickets I filed first

**What is on disk.** `app/(create)/director.tsx` and `app/(create)/library.tsx`
are new, the Nav Read in MOBILE-DESIGN.md has both, and the brief is now the
director's answers rather than four empty optional fields. `npm run
check:answers` is the one runnable check and it covers the only rule here that
can be silently wrong: a typed answer survives a director change, the previous
director's answers do not.

**The two tickets are the point of the sitting, not an aside.** JET-225 is the
director list endpoint plus `directorId` on the brief and the project. JET-226
is the library routes. Both were filed before any code, both are approved, and
the screens are built against the shapes in them. If the backend answers with a
different shape, the cost is `lib/generation.ts` and nothing else — the screens
do not know what an endpoint looks like.

**I corrected JET-226 after filing it, in the thread.** I asked for `trackId`
to be accepted everywhere an `audioUrl` works, then traced it: the storyboard
call is `POST /api/video/music-storyboard`, which is v0 and on the do-not-touch
list, so "trackId everywhere" either edits v0 or leaves a library track with no
storyboard. The ask is now one stable backend-hosted `audioUrl` per track in
the list response, which makes a picked track indistinguishable from an upload
from the moment it is picked. Mobile is built that way. If the backend prefers
the original, the picker needs trackId plumbing through four call sites.

**What I did NOT build, and why.** Rows 8.1 to 8.8 — the call sheet, the cast
review, the shot list screen on `plan.tsx` — are not in either ticket addressed
to this repo and they need 8.5's endpoints (regenerate cast, regenerate scene,
accept plan), none of which exist. Filing a ticket for them is the next
decision, not mine to take unasked.

**Two things a device will decide.** Whether three director cards fit at 375pt
without scrolling once the real copy comes back in Hindi (JET-225 offers to cut
the intro line rather than add a carousel), and whether streaming a preview in
the library list is smooth enough on Android. Neither is checkable here.

**Pre-existing, found on the way past, not fixed:** `npx expo lint` cannot run
in this repo. ESLint is not a local dependency, so npx pulls v10, which cannot
load `eslint.config.js`. `npx tsc --noEmit` is clean.

### 2026-10-29T17:58:00+05:30 — 7B scoped, answered and closed. D-041. Nothing built.

**7B needs nothing from this repo yet, and that is the finding, not a punt.**
The 18:05 note's scoping question was asked and answered: show nothing. No
ticket was filed to music-jetkreate-backend and no gate field was asked for.
The reasoning is **D-041**; read that rather than re-deriving it.

Three things settled it, two of which the earlier note had not checked:

1. **The gate has never run live.** `music-jetkreate-backend/aquib-n.md` at
   17:50 today: built, unit-tested, uncommitted, never run on a render. So the
   distribution D-040 and JET-222 step 2 both wait on does not exist, and the
   18:05 note's own test — "if it fires on two anchors in forty-six, (1) is
   right" — has no reading yet.
2. **The wire claim holds.** `api-music-videos.md` lines 88-110 carry
   `anchorsTotal/anchorsDone` and per clip `state`, `openingFrameUrl`,
   `seamScore`, `sectionLabel`, `error`. No gate field in any contract.
3. **Option 2 was framed against the wrong phase.** 7B.1 runs inside
   `renderAnchorsV1`, during status `anchoring`, before any clip renders. So a
   redraw is not "a shot quietly takes three times as long" — the strip is fed
   by `state.clips` from the first poll, every tile sits on the `clock` glyph
   through that whole phase anyway, and a redrawn anchor is just a tile whose
   still arrives late under "Setting the look. N of 46 key frames." That is a
   far quieter symptom than assumed, which is what made option 1 cheap.

D-041 also records the part worth carrying forward: **7B.2/7B.3 may need no new
field at all.** They act on clips during `rendering`/`verifying`, where
`checking` and `regenerating` already exist on the wire and the strip already
draws both. What would be missing there is a reason, not a state.

**Revisit trigger, named so nobody re-asks:** the first render with
`RENDER_FRAME_GATE` on. Whoever runs it brings the fire rate back to D-041.

#### Where the session went after that: the live render

Everything that can be ready without a phone is ready. Verified, not assumed:

- **music-jetkreate-backend up on :5006**, running natively (not Docker —
  `docker ps` is empty). `/api/health` ok, mongo connected;
  `/api/health/providers` has google and magicroll configured, byteplus not.
- **video-processing-backend up on :5005**, also native. `/api/v1/health` 200.
  Note this re-opens **JET-196** differently: its blocker was "the container on
  :5005 is a pre-fix image", and there is no container — it is running from
  source. ffprobe a new master for 1080x1920 and it can probably be closed.
- **Metro already running on 8081** (pid 17200, not started by this session, so
  its `[reel]` output goes to whoever owns that terminal — watch it there). I
  started a second one by mistake, it took 8082, and I killed it. One Metro.
- **Tree clean, `npx tsc --noEmit` silent, 12 commits ahead of `main`,
  nothing pushed.** `.env.local` points the device at `192.168.2.173:5006`,
  which still matches this Mac's en0 — no stale-IP problem.
- `coord devsetup --hooks` is **still not run** — the sandbox refuses to
  install git hooks. One command, yours to run; commits keep landing without
  the ticket prefix until it is.

**What the render has to answer, in the order it answers them** — the 18:05
note's items 1-3 all fall out of one good run:
planning -> stills -> strip -> collage -> finished video autoplaying; then
whether `[reel]` shows a clip finishing with no `playToEnd` (an expo-video
platform bug worth a decision record); then whether shots 9/10 come back black
with no `[thumbnail]` warning, which would make `SAMPLE_AT = 1` in
`lib/thumbnails.ts` too early. Do not move that constant on a hunch.

Use a short track. A full song is ~31 shots and ~$24.80; the backend's own
estimate for a 30s trim across a section boundary is $2-3.

### 2026-10-29T18:05:00+05:30 — START HERE FOR BATCH 7B

**Do not write any code in your first hour. 7B has no mobile scope yet — work
that out, agree it, and file the tickets. The rest of this note is what you
need to do that and nothing more.**

#### What 7B is

A continuity supervisor in the render pipeline. It is the backend's batch, not
ours; the question for this repo is what a person on a phone is shown of it.
The rows, read off the backend source rather than a plan document (there is no
7B doc on the board — `grep -rn "7B\." music-jetkreate-backend/src` is where
they live):

| Row | What it does | State |
|---|---|---|
| 7B.1 | a vision model reads every anchor STILL against that shot's stated constraints before a clip is pinned to it | **shipped** 2026-10-29, `frameGateV1.ts` |
| 7B.2 | samples 2-3 frames of each FINISHED clip and judges them the same way | not built; wants JET-222 |
| 7B.3 | compares the person in shot N against shot N-1 | not built |
| 7B.4 | one redraw with the failure sentence appended to the prompt | in 7B.1 |
| 7B.5 | every verdict written to `RenderPlanV1.anchors[].gate` | in 7B.1 |
| 7B.6 | the redraw spend is capped per render | in 7B.1 |

Read **D-040** before anything else — it is the whole philosophy of the gate
(spend on what you can count, record what you can only judge) and it tells you
which verdicts are real decisions and which are just data. Then **JET-222**
(backend -> video-processing-backend, filed, not yet approved), which is the
clearest statement of where 7B is going next.

#### The one thing I checked that decides our scope

**Gate verdicts do not reach the client.** 7B.5 records five verdicts per
anchor on `RenderPlanV1`, and the v1 render state this app polls carries
`state`, `seamScore`, `error`, `openingFrameUrl` and `sectionLabel` per clip —
no gate field at all. So today a still can be judged wrong and redrawn and the
person watching the strip sees nothing: the shot simply takes longer.

That is the scoping question, and it is a product question before it is a
technical one. **Do not answer it alone — ask.** The honest options:

1. Show nothing. The gate is quality control and silent success is correct.
2. Show the redraw while it happens, in the strip, the way shot state already
   is. Needs a field on the wire -> a ticket to music-jetkreate-backend.
3. Show the verdicts after the fact, somewhere like `blocked-decision.tsx`,
   which already exists for clips the provider refused and is the closest
   thing we have to this.

My read, for what it is worth and not as a decision: (2) is the one that fits
what this screen is for — someone watches the strip for twenty minutes and a
shot that quietly takes three times as long is the most confusing thing on it.
But the backend has not run a render with the gate on yet, so nobody knows how
often it fires. **If it fires on two anchors in forty-six, (1) is right and we
should not build anything.** Wait for that distribution before filing; D-040
says it is coming and JET-222's plan step 2 is the render that produces it.

#### How to start, in order

1. `coord show JET-222`, read D-040, D-034, D-037. Skim
   `music-jetkreate-backend/src/services/render/frameGateV1.ts` — the file
   header is the best description of 7B that exists.
2. Ask the dev which of the three options above we are doing, and whether the
   gate has been run live yet. Do not guess; this is the kind of thing that
   gets built twice.
3. **File the tickets then, and only then.** Anything that needs a field on
   the wire is a ticket to music-jetkreate-backend before any screen work —
   `coord new --from music-jetkreate-mobile --to music-jetkreate-backend`,
   with Understanding and Plan filled in. Do not start the screen while the
   ticket is waiting.
4. Nothing in 7B blocks us, so if the answer is "wait", pick up the unfinished
   business below instead. That is the better use of the session.

#### Unfinished business in this repo, in priority order

1. **THE LIVE RENDER HAS STILL NOT HAPPENED END TO END.** Everything in 7A is
   committed and unverified. Six requests are sitting in review waiting on it:
   JET-213, JET-216, JET-217, JET-218, JET-220, JET-221. One good render on a
   device closes most of them. This is the highest-value thing in the repo and
   it has been next for four days.
2. **The reel logs.** `shot-reel.tsx` now prints `[reel] ...` in dev. We added
   a watchdog so it can no longer freeze, but we never learned WHY `playToEnd`
   stops arriving on iOS when an Android emulator is fine. One render with
   Metro attached answers it. If the logs say the clip finished and no event
   came, that is an expo-video platform bug worth writing down as a decision.
3. **Black strip tiles.** Shots 9 and 10 rendered black while unrendered shots
   showed their stills. If there is no `[thumbnail]` warning for them, the
   decode worked and returned a genuinely black frame — `SAMPLE_AT = 1` in
   `lib/thumbnails.ts` is then too early. One constant, but confirm from the
   logs rather than moving it on a hunch.
4. **JET-214 and JET-194** are ours, filed, still waiting on the backend.
   JET-194 in particular is the root of every media bug this week.

#### What landed today, so you do not re-read the diffs

`v1-render-and-design-pass`, 9 commits ahead of main, nothing pushed:
`ad12f33` JET-216 (four inputs — note: no ticket prefix, the
prepare-commit-msg hook is not installed here, run `coord devsetup --hooks`),
`ee2b027` JET-218+JET-217, `7bb20c9` dev-build config, `4077ed5` JET-220,
`dfa3233` JET-221, `f320ed4` the three device bugs.


### 2026-10-29T17:30:00+05:30

First real device run (iPhone 15 Pro, dev build) found three bugs, all fixed,
none of them where the symptom pointed.

- REEL FROZE AT 2/28. `replaceAsync` has no deadline and the "already loaded"
  mark is set before the await, so the documented stall-instead-of-fail of this
  media host retired the reel permanently. Now raced against
  PLAYBACK_TIMEOUT_MS, which turns a hang back into a retry.
- NO SOUND. The app never called `setAudioModeAsync`, so iOS used its own
  default `soloAmbient` — silenced by the ring switch, which on a 15 Pro is the
  Action Button. One call at the root with `playsInSilentMode: true`.
- EMPTY ASSEMBLY COLLAGE. It only used decoded video frames; the shot strip has
  always had a `thumb ?? openingFrameUrl` fallback and was full of pictures in
  the same screenshot. The collage now takes `shots` and does the same.

JET-220: device locale on the brief and project calls, from
`Intl.DateTimeFormat().resolvedOptions().locale` — no new dependency, guarded,
sent as the full tag since the backend reduces it.

JET-221 (ours, filed and already done by the backend): `MusicVideo.posterUrl`,
a 63KB WebP written from the first anchor. Read in music-videos.ts, passed to
MediaSlot as `stillUrl`; when set, nothing decodes at all. Existing records were
backfilled, so the Library has pictures without a new render. MediaSlot also no
longer gates the thumbnail on `completed`, so a rendering card shows its own
footage.

Next: commit this lot, then the live render that still has not happened.

### 2026-10-29T14:05:00+05:30

JET-218 (7.10) and JET-217 together, since 218 is most of 217's fix.

`brief()` in generation.ts calls POST /api/v1/music-videos/brief at mount on the
Direction screen — once per track, with the title as it stands then. The four
Fields are now a `QUESTIONS` constant in brief.tsx: the screen keeps its own
labels, order and which one is multiline (D-037 fixes the same four keys on the
backend), and takes only placeholder and hint from the response. Suggestions
stay greyed out rather than pre-filling; `withSuggestions()` in create-context
substitutes a blank field's suggestion at submit, just before buildDirection().
Changing the track clears the brief so one song's suggestions can never be sent
against another.

JET-217's one-liner is in `createStoryboard` unchanged, but it is now only
reached by an instrumental: no read means no suggestions, so directionPrompt
really is empty and the v0 storyboard route would 400. `directionPrompt` on the
project is still left empty either way.

Next: still the one live render — and a second on an instrumental, which is the
only path the title fallback covers. Nothing in 216/217/218 has run on a device.

### 2026-10-29T12:40:00+05:30

JET-216: the Direction box on `(create)/brief.tsx` is now four plain questions —
Who's in it / Where / What happens / Look — with an optional Note behind "Add a
note". The draft holds them as `answers` and the context derives `prompt` from
them, so `working/[id].tsx` and `saveProject` are untouched: the same
`directionPrompt` field goes out, now as labelled lines with blanks omitted.
Nothing is required any more — `isReady` is the track alone. The style chip row
was also called "Look"; it is `visualStyle.prompt`, a different field, so it is
labelled "Style" now.

Next: still the one live render. It verifies JET-213 and JET-216 at once — check
the logline names what was typed in Who and What happens. Backend's 7.10 will
later fill these fields' placeholders from the song read with no UI change.

### 2026-10-26T17:22:28+05:30

Session ended. Touched: src/app/(app)/video/[id].tsx. Nothing committed. (written automatically — no one said what is next)

### 2026-10-24T15:26:18+05:30

Session ended. Touched: src/lib/generation.ts. Nothing committed. (written automatically — no one said what is next)

### 2026-10-24 — session end: committed, unverified, here is where to start

**Where the code is.** Branch `v1-render-and-design-pass`, 4 commits ahead of
`main`, nothing pushed. Working tree clean, tip typechecks, `npm run
check:retry` passes. Merge with `git merge --ff-only` when you want it on main.

One wart: the deletion of `src/app/(create)/working.tsx` landed in the
reliability commit (e460e21) instead of the route-restructure one (58cc55e).
The tree is right at the tip; only the per-commit tidiness is off. Also, only
the tip is guaranteed to build — the four commits are thematic groupings, not
bisectable states.

**START HERE: nothing in the v1 path has executed.** Not the render call, not
polling, not re-attach, not the blocked decision, not the finished-video
autoplay. The backend's own plan records its batches as built and unit-tested
but never run end to end either. Use a ONE-SCENE project, about $0.80; a full
song is ~31 shots and ~$24.80. The order I would test in:

1. One tap renders a song, and the hero shows planning -> shots -> collage ->
   the finished video autoplaying with a toast.
2. Background the app mid-render and return. Then force-quit and reopen the
   project from the Library — it must re-attach, not offer to start (that is
   JET-198 doing its job, and the thing most likely to be subtly wrong).
3. A direction naming a real person, to reach `blocked`. Under 4 refusals you
   should get per-shot prompt editing; at 4+ the screen should blame the
   direction instead.
4. `docker restart` the backend mid-render; the phone should keep polling.

**Things I would look at first if something is off**
- The reel-to-collage-to-finished handoffs are three animations swapping in
  one slot; I have never seen them run together.
- After a re-render or stitch from the blocked screen I optimistically flip to
  `running` with a locally-patched status and let the next poll correct it. If
  the backend 202s without leaving `blocked`, expect a bounce.
- The warnings panel is capped at 180px expanded and shows 2 reasons collapsed.
  Untested with many warnings; the sanitizer has never run live.

**Open requests, all waiting on a person**
- JET-194 media host (fixes "Could not reach the media host" for good)
- JET-196 portrait output — IMPLEMENTED but the container serving :5005 was
  running a pre-fix image. `docker compose up -d --build`, then ffprobe a new
  master for 1080x1920 before closing it.
- JET-193 captcha — implemented, needs closing once you have seen mobile sign in.

**Unverified beyond v1:** light mode, 1.3x font scale, and the orb field's cost
on a low-end device (three animated views per screen, never profiled).

**One open question for the backend:** `POST /api/video/music-storyboard` still
takes `videoModel`, and Batch 0.3 ("re-point mobile's hardcoded MODEL_KEY") is
unstarted. We now send `undefined` rather than the retired `'lite'`. If that
route needs a real model name to size scenes, step one of every render has a
gap. Not filed — it is the kind of thing to ask before filing.

`coord check` warns this file has more than 5 handoff notes; `coord archive`
trims it. I have not run it.

### 2026-10-24T15:23:17+05:30

Session ended. Touched: src/lib/generation.ts. Nothing committed. (written automatically — no one said what is next)

### 2026-10-23T18:17:01+05:30

Session ended. Touched: src/lib/generation.ts. Nothing committed. (written automatically — no one said what is next)

### 2026-10-23T17:36:17+05:30

Session ended. Touched: src/lib/generation.ts. Nothing committed. (written automatically — no one said what is next)

### 2026-10-23T17:25:25+05:30

Session ended. Touched: src/lib/generation.ts. Nothing committed. (written automatically — no one said what is next)

### 2026-10-23 (later) — blocked renders

`blocked` is handled as a decision, not an ending. It IS in `TERMINAL` (no
worker will touch it) but it is not "finished" — `GET /:id/render` still
returns it, which is how reopening the app lands back on the decision instead
of a start button that would 409.

**Product call, and it is a guess worth revisiting with real data:** per-shot
prompt editing for **3 or fewer** refused shots; above that the screen names
the direction as the cause and offers to change it. Reasoning: every scene
prompt carries the direction, so many refusals share one cause, and nobody
edits twenty prompts on a phone. `EDIT_INDIVIDUALLY_UP_TO` in
`features/create/blocked-decision.tsx`.

Also: the re-render button on a refused shot is disabled until the text
actually differs from the original, because a refusal is deterministic and
re-sending the same words just spends another call to get the same answer.

`warnings` are shown during healthy renders too, not only blocked ones.

### 2026-10-23T16:56:09+05:30

Session ended. Touched: src/lib/generation.ts. Nothing committed. (written automatically — no one said what is next)

### 2026-10-23 — task 2.8: the client loop is deleted

`lib/generation.ts` lost `createClip`, `assemble` and `runGeneration`. What
replaced them: `startRender`, `activeRender`, `pollRender`, `cancelRender`,
`rerenderClip`, plus `readyClips()` and `describeRender()`. Kept, as instructed:
`createStoryboard`, `saveProject`, `reachable-url`, and `retry` — the last now
wraps only the storyboard call.

Order is load-bearing and the screen enforces it: storyboard, save, THEN render.
The render derives its plan from the storyboard on the project document and
reads showLyrics / includeClipAudio from there, so the save is not optional.

Decisions worth knowing:
- **No local jobId cache.** JET-198's lookup is authoritative; a cache is a
  second source of truth that goes stale when a render finishes while the app
  is closed. One call on a screen that already fetches the project.
- **409 re-attaches via the endpoint, not by parsing the message.** The jobId
  is in that prose string but depending on its wording was the reason JET-198
  was filed.
- **Out-of-order arrival broke the reel in a way that was not obvious.** Six
  clips render at once, so a later poll can insert a shot BEFORE the one
  playing. The reel tracked array position, so it silently cut to a different
  shot when a gap filled behind it. It now tracks the shot's own index.
- **Back no longer stops anything.** The render is server-side, so leaving is
  free. The Nav Read's original claim is finally true.
- `MODEL_KEY` is now `undefined` so the server picks omni. It is still passed
  to the v0 storyboard call, which nobody has re-pointed (Batch 0.3) — see
  below.

**Unverified, all of it.** No song has rendered through this path, and the
backend's own plan records Batches 2 and 3 as built and unit-tested but never
run live. Treat shapes as right and timings as claims.

**Open question for the backend:** `POST /api/video/music-storyboard` still
takes a `videoModel`, and Batch 0.3 ("re-point mobile's hardcoded MODEL_KEY")
is still unstarted. We now send `undefined` rather than the retired `'lite'`.
If the storyboard route needs a real model name to size scenes, that is a gap
on the one v0 call v1 kept.

<!-- newest first: add a new "### <timestamp>" block on top; what was done, what's next -->
### 2026-10-23T16:44:12+05:30

Session ended. Touched: src/lib/generation.ts. Nothing committed. (written automatically — no one said what is next)

### 2026-10-21T17:54:07+05:30

Session ended. Touched: aquib-n.md, src/config/env.ts, src/lib/session-context.tsx, src/lib/auth.ts, .env, MOBILE-DESIGN.md, src/lib/signing.ts, src/app/(app)/_layout.tsx, +32 more. Nothing committed. (written automatically — no one said what is next)

### 2026-10-21T17:16:02+05:30

Session ended. Touched: aquib-n.md, src/config/env.ts, src/lib/session-context.tsx, src/lib/auth.ts, .env, MOBILE-DESIGN.md, src/lib/signing.ts, src/app/(app)/_layout.tsx, +31 more. Nothing committed. (written automatically — no one said what is next)

### 2026-10-21T17:03:29+05:30

Session ended. Touched: aquib-n.md, src/config/env.ts, src/lib/session-context.tsx, src/lib/auth.ts, .env, MOBILE-DESIGN.md, src/lib/signing.ts, src/app/(app)/_layout.tsx, +30 more. Nothing committed. (written automatically — no one said what is next)

### 2026-10-21T16:48:51+05:30

Session ended. Touched: aquib-n.md, src/config/env.ts, src/lib/session-context.tsx, src/lib/auth.ts, .env, MOBILE-DESIGN.md, src/lib/signing.ts, src/app/(app)/_layout.tsx, +30 more. Nothing committed. (written automatically — no one said what is next)

### 2026-10-21T16:37:29+05:30

Session ended. Touched: aquib-n.md, src/config/env.ts, src/lib/session-context.tsx, src/lib/auth.ts, .env, MOBILE-DESIGN.md, src/lib/signing.ts, src/app/(app)/_layout.tsx, +30 more. Nothing committed. (written automatically — no one said what is next)

### 2026-10-21T16:27:07+05:30

Session ended. Touched: aquib-n.md, src/config/env.ts, src/lib/session-context.tsx, src/lib/auth.ts, .env, MOBILE-DESIGN.md, src/lib/signing.ts, src/app/(app)/_layout.tsx, +28 more. Nothing committed. (written automatically — no one said what is next)

### 2026-10-21T16:02:49+05:30

Session ended. Touched: aquib-n.md, src/config/env.ts, src/lib/session-context.tsx, src/lib/auth.ts, .env, MOBILE-DESIGN.md, src/lib/signing.ts, src/app/(app)/_layout.tsx, +27 more. Nothing committed. (written automatically — no one said what is next)

### 2026-10-21T15:57:50+05:30

Session ended. Touched: aquib-n.md, src/config/env.ts, src/lib/session-context.tsx, src/lib/auth.ts, .env, MOBILE-DESIGN.md, src/lib/signing.ts, src/app/(app)/_layout.tsx, +27 more. Nothing committed. (written automatically — no one said what is next)

### 2026-10-21T15:45:02+05:30

Session ended. Touched: aquib-n.md, src/config/env.ts, src/lib/session-context.tsx, src/lib/auth.ts, .env, MOBILE-DESIGN.md, src/lib/signing.ts, src/app/(app)/_layout.tsx, +26 more. Nothing committed. (written automatically — no one said what is next)

### 2026-10-21T15:38:56+05:30

Session ended. Touched: aquib-n.md, src/config/env.ts, src/lib/session-context.tsx, src/lib/auth.ts, .env, MOBILE-DESIGN.md, src/lib/signing.ts, src/app/(app)/_layout.tsx, +26 more. Nothing committed. (written automatically — no one said what is next)

### 2026-10-21T15:28:44+05:30

Session ended. Touched: aquib-n.md, src/config/env.ts, src/lib/session-context.tsx, src/lib/auth.ts, .env, MOBILE-DESIGN.md, src/lib/signing.ts, src/app/(app)/_layout.tsx, +15 more. Nothing committed. (written automatically — no one said what is next)

### 2026-10-21T15:22:26+05:30

Session ended. Touched: aquib-n.md, src/config/env.ts, src/lib/session-context.tsx, src/lib/auth.ts, .env, MOBILE-DESIGN.md, src/lib/signing.ts, src/app/(app)/_layout.tsx, +14 more. Nothing committed. (written automatically — no one said what is next)

### 2026-10-21T15:15:12+05:30

Session ended. Touched: aquib-n.md, src/config/env.ts, src/lib/session-context.tsx, src/lib/auth.ts, .env, MOBILE-DESIGN.md, src/lib/signing.ts, src/app/(app)/_layout.tsx, +13 more. Nothing committed. (written automatically — no one said what is next)

### 2026-10-21T15:01:49+05:30

Session ended. Touched: aquib-n.md, src/config/env.ts, src/lib/session-context.tsx, src/lib/auth.ts, .env, MOBILE-DESIGN.md, src/lib/signing.ts, src/app/(app)/_layout.tsx, +13 more. Nothing committed. (written automatically — no one said what is next)

### 2026-10-21T14:53:47+05:30

Session ended. Touched: aquib-n.md, src/config/env.ts, src/lib/session-context.tsx, src/lib/auth.ts, .env, MOBILE-DESIGN.md, src/lib/signing.ts, src/app/(app)/_layout.tsx, +11 more. Nothing committed. (written automatically — no one said what is next)

### 2026-10-21T14:47:35+05:30

Session ended. Touched: aquib-n.md, src/config/env.ts, src/lib/session-context.tsx, src/lib/auth.ts, .env, MOBILE-DESIGN.md, src/lib/signing.ts, src/app/(app)/_layout.tsx, +10 more. Nothing committed. (written automatically — no one said what is next)

### 2026-10-21T13:43:49+05:30

Session ended. Touched: aquib-n.md, src/config/env.ts, src/lib/session-context.tsx, src/lib/auth.ts, .env, MOBILE-DESIGN.md, src/lib/signing.ts, src/app/(app)/_layout.tsx, +8 more. Nothing committed. (written automatically — no one said what is next)

### 2026-10-21T12:06:49+05:30

Session ended. Touched: aquib-n.md, src/config/env.ts, src/lib/session-context.tsx, src/lib/auth.ts, .env, MOBILE-DESIGN.md, src/lib/signing.ts, src/app/(app)/_layout.tsx, +8 more. Nothing committed. (written automatically — no one said what is next)

### 2026-10-21T12:01:39+05:30

Session ended. Touched: aquib-n.md, src/config/env.ts, src/lib/session-context.tsx, src/lib/auth.ts, .env, MOBILE-DESIGN.md, src/lib/signing.ts, src/app/(app)/_layout.tsx, +6 more. Nothing committed. (written automatically — no one said what is next)

### 2026-10-21T11:57:18+05:30

Session ended. Touched: aquib-n.md, src/config/env.ts, src/lib/session-context.tsx, src/lib/auth.ts, .env, MOBILE-DESIGN.md, src/lib/signing.ts, src/app/(app)/_layout.tsx, +6 more. Nothing committed. (written automatically — no one said what is next)

### 2026-10-21T11:51:28+05:30

Session ended. Touched: aquib-n.md, src/config/env.ts, src/lib/session-context.tsx, src/lib/auth.ts, .env, MOBILE-DESIGN.md. Nothing committed. (written automatically — no one said what is next)

### 2026-10-21T11:46:13+05:30

Session ended. Touched: aquib-n.md, src/config/env.ts, src/lib/session-context.tsx, src/lib/auth.ts, .env, MOBILE-DESIGN.md. Nothing committed. (written automatically — no one said what is next)

### 2026-10-20T20:53:26+05:30

Session ended. Touched: aquib-n.md. Nothing committed. (written automatically — no one said what is next)

### 2026-10-20T21:05+05:30

Scaffolded the repo from scratch and shipped the auth flow.

**Done.** Expo SDK 58 (RN 0.88, Expo Router, Hermes), Android-first. Design tokens
ported from iris: OKLCH converted to sRGB hex, contrast measured rather than assumed
(`inkFaint` fails AA in both modes and is marked decorative-only). Full design record
in `MOBILE-DESIGN.md` including the RISK register. Auth screens: sign-in,
create-account, verify. Request signing in `src/lib/signing.ts` mirrors the backend's
`requireSignature` canonical string exactly, with clock-skew correction because the
backend allows only 60s of drift and phone clocks wander.

**The blocker.** reCAPTCHA v3 is browser-only; there is no React Native SDK. The
backend rejects an empty captcha token with 403 before checking credentials, so
`/api/auth/login` and `/api/auth/users` are unreachable from this client. JET-193 asks
for a non-production exemption at the `captchaService.verify()` chokepoint.

**Interim.** `/api/auth/refresh` checks no captcha and no signature and returns a real
access token with a real `snonce`, so a pre-minted refresh token exchanged at launch
gives a genuine session. Dev-only, behind `__DEV__` and
`EXPO_PUBLIC_DEV_REFRESH_TOKEN`. Remove it once JET-193 lands.

**Next.** Approve or reject JET-193. Then run `mobile-nav-plan` for the
upload-and-generate tree before building those screens. The pipeline shape is already
traced: presigned GCS upload (not base64), `/api/video/music-storyboard`, per-scene
jobs, then `/api/video/assemble-music-video`. SSE will not work in React Native, so
job progress has to poll `/api/jobs/:id/status`.

**Housekeeping.** The repo has no git remote and zero commits; everything is still
untracked. Other machines will see a registry row for a repo they cannot clone until
that is fixed.
