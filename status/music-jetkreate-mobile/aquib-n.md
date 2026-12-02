# music-jetkreate-mobile — aquib N

- **Current task:** JET-501 (FCM push, tap opens the video) written on top of uncommitted JET-498; needs each variant's Firebase files in firebase/<variant>/ before it can be built or tested.
- **Status:** waiting on human
- **Blockers:** **A TestFlight build must point at STAGING.** D-065's bypass is keyed on `CAPTCHA_BYPASS_CLIENT`, staging sets it and production deliberately does not, so a production build still cannot sign in. JET-244 stays open for Play Integrity / App Attest. Still needs `coord approve`: JET-242, JET-243. `coord done 241`. Before any build: `eas init`, and the three `EXPO_PUBLIC_*` on the EAS environments, with the production profile's API URL pointed at staging until attestation lands.
- **Last updated:** 2026-12-02T14:00:00+05:30

## Handoff notes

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

