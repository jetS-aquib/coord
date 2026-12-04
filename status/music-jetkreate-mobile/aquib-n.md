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

