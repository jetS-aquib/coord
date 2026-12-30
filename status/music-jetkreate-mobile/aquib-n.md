# music-jetkreate-mobile — aquib N

- **Current task:** JET-609 (the five steps, without editing by timestamp) is committed (5d0b340), not pushed, and waits for your check. JET-614 (saved drafts, and what the checks caught) is committed (266c307), not pushed, and waits for your check. JET-613 is committed (017792c), not pushed, and waits for your check. JET-608 is committed (9391e00), not pushed. JET-660 (e9ef901) and JET-634, JET-645, JET-646 (bc45616, 6e1ec9f) are committed, not pushed; JET-646 still needs an iPhone build and a real Android phone. JET-660, JET-634 and JET-645 wait for your check, with JET-637, JET-627, JET-612, JET-621, JET-619, JET-610, JET-599 and JET-611.
- **Status:** waiting on human
- **Blockers:** **A TestFlight build must point at STAGING.** D-065's bypass is keyed on `CAPTCHA_BYPASS_CLIENT`, staging sets it and production deliberately does not, so a production build still cannot sign in. JET-244 stays open for Play Integrity / App Attest. Still needs `coord approve`: JET-242, JET-243. `coord done 241`. Before any build: `eas init`, and the three `EXPO_PUBLIC_*` on the EAS environments, with the production profile's API URL pointed at staging until attestation lands.
- **Last updated:** 2026-12-31T00:53:09+05:30

## Handoff notes

### 2026-12-31T00:53:09+05:30
**Done, committed as 5d0b340, not pushed:** JET-609, following web's JET-607. New story.tsx replaces director, brief and ready; rules in ideas.ts (scripts/ideas-check.mts), loading in use-story.ts, everything else in story-control.tsx. Every start stops at the plan. Lyrics opens by itself only when unsure. Timestamp editing stays in batch 9.
**Checked:** tsc, all checks; an iPhone simulator with a made-up server: old draft, new song, three ideas, a true story, no ideas, restart, start body, plan. Not Android, the real backend, a real film, light theme, large text, a starter look, or beside Iris.
**Next:** the person checks it; the tracker's batch 7 row still needs updating (the new copy could not be opened from here).

### 2026-12-30T14:36:03+05:30
**Done, committed as 266c307, not pushed:** JET-614. Drafts: drafts.ts (rules, scripts/drafts-check.mts), lib/draft-store.ts (phone storage, wiped when someone else signs in), wiring in create-context.tsx, "Keep creating" on Home; LeaveGuard is gone. Fixed tab on a finished film: lib/quality.ts, CatchRow in video-assets.tsx. Also fixed: Direction forgot the person's place, and Director re-picked its own suggestion, each time they were opened again.
**Checked:** tsc, all 21 checks; an iPhone simulator with a made-up server, with real app restarts. Not Android, the real backend, a real film, light theme, or changing accounts.
**Next:** the person checks JET-613 and JET-614; push only on a yes. To test in a simulator, hard-code API_URL and the session for the test: Metro keeps the address from .env.local.

### 2026-12-30T14:16:34+05:30
**Done:** JET-613 is committed (017792c), not pushed. Still not checked on Android, the real backend, beside Iris, or the locked state.
**Next:** JET-614, from the 14:04 note below.

### 2026-12-30T14:14:24+05:30
**Done, not committed:** JET-613: writers-room.tsx (the More control section on the call sheet), story.ts (rules, with scripts/story-check.mts), calls in lib/generation.ts, story proposals in edit-bar.tsx. Differs from web on purpose: names go back to tags only as whole words, typed text survives a reload, and the proposal says "Part 3" where the server says "chorus 2".
**Checked:** tsc, all 20 checks; an iPhone simulator with a made-up server: chat proposal, card edit, motif only, apply, undo, a refused message. Not Android, not the real backend, not beside Iris, not the locked state.
**Next:** commit yes, then coord review 613 and the tracker row, then JET-614 (details in the 14:04 note below).

### 2026-12-30T14:04:47+05:30 (start here for JET-613 and JET-614)
**Done:** JET-608 is committed (9391e00), not pushed. It stays on go: lip sync cannot be tried in a film until JET-568. Not yet checked on Android, the real backend, the singer choices on Lyrics, or a real film.
**Next:** JET-613, then JET-614. Both are approved; no code is written for either. Read each with `coord show`. JS only, no backend change. Tracker: https://claude.ai/artifact/3fdmLJVVdUfGRbxAQhN7gL#batch-7 (update each row when it is written, and again when it is committed).

**JET-613, the story and the director chat. Copy web:** `iris/apps/iris/components/music-studio/writers-room.tsx` (90 lines), `storyPatch` and `castNames` in `lib/music-studio/director-v2.ts`, types at `lib/music-studio/types.ts:194`.
- Backend: `changeRoutesV1.ts:119-145`, `coDirectV1.ts`. GET treatment gives `{ treatment: { logline, motif, sections: [{ index, label, beat, place, timeOfDay }], editable } }`. PATCH takes only changed fields and gives `{ edit }`. GET messages gives `{ messages }`; POST `{ text }` gives `{ messages, edit | null, notDone }`. 404 = not offered, so hide it. The flag (`coDirect`) is on by default.
- Limits: logline 300, motif 200, beat 500, place 200, timeOfDay 120, message 1000. Leave emptied fields out of the patch, except motif, which may be empty.
- The story names people by tag (@image1). Show names, send tags back (`castNames`).
- Mobile: `edit` is the same shape as `EditProposal`, so hand it to `setProposal` in `plan.tsx`; `ProposalSheet`, `confirm` and undo already work from there. `confirm` logs `asked.current`, so set that first. A story-only change can have no shots in `diffs`: check the sheet reads well then. Load the story again after an apply or undo (web remounts it).
- On the phone it sits behind "More control", closed at first. That does not exist yet. `editable: false` = show it, locked.

**JET-614, drafts and what the checks caught. Two separate halves.**
- Drafts, copy the rules in web's `lib/music-studio/drafts.ts`: 5 at most counting the open one, dropped after 7 days untouched, only with a song and no film started. AsyncStorage is already used (`use-pictures.ts`, `edit-log.ts`).
- The draft is `CreateDraft` in `create-context.tsx`. `reset()` and `EMPTY` are there; `LeaveGuard` in `(create)/_layout.tsx` says choices are not saved, so its words must change. Do not save what is only passing (`reading`, `readingNote`). `audioLocalUri` may be gone after a restart; fall back to `audioUrl`. Picture sets are stored under the one key `pictures:draft`, so several drafts would share them: that needs a key per draft.
- Home: "Keep creating" belongs beside "In progress" in the list header of `(app)/index.tsx`.
- Step 3 of its plan (Android closing the app in the file picker): at the first song pick there is no song yet, so there is no draft to restore. Saved drafts help when a song is already chosen, for example while picking photos on People.
- Quality: WEB HAS NO BEFORE-AND-AFTER VIEW to copy; it only shows counts and "Fixed". Use GET `render/:id/quality`: `{ catches: [{ what: clip|still, index, kind, reason, before, after, at }] }`, 404 = hide, `[]` = nothing caught, flag (`qaShowcase`) on by default. `reason` is ready to show.
- Do not read `rejectedTakes` from the poll, though the request and the contract mention it: the backend now moves a shot's rejected takes elsewhere, and `planViewV1.ts` has no such field.
- "After" clips: find the shot whose url equals `after` and pass its `goodSeconds` to `ClipPlayer`, as `working/[id].tsx:1021` does. "Before" plays whole. Never autoplay a catch whose `kind` is `photo`: it shows the person's own photo.

**Checking:** `npx tsc --noEmit` and every `scripts/*-check.mts` with node (19 pass). The screens need sign-in: a temporary route outside `(app)` and `(create)` with a faked `fetch` worked on the iPhone 17 Pro Max simulator. Remove it afterwards. In the simulator the dev Tools button covers taps at the top right. The Pixel_9 emulator is frozen and needs the dev to restart it.
**Leave alone:** README.md, app.config.ts, app.json and package.json hold the dev's own changes; never stage them. Ask before every commit and push. Nothing on this branch since JET-634 is pushed.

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

