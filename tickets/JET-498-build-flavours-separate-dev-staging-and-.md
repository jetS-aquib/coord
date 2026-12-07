---
id: JET-498
title: Build flavours: separate dev, staging and production apps (bundle id, package, scheme, name, icon badge)
from: music-jetkreate-mobile
to: music-jetkreate-mobile
filed_by: aquib N
status: done
created: 2026-12-01T19:14:22+05:30
updated: 2026-12-07T15:22:58+05:30
decisions: D-118
closed: 2026-12-07
---

## Request

Give each EAS build profile its own app so dev, staging and production install side by side and never share a sign-in redirect.

## Understanding

Today every build is com.jetsynthesys.jetkreatemusic with scheme musicjetkreatemobile, so a staging install replaces the production app and two installed builds would both claim musicjetkreatemobile://auth (the jetsynth sign-in return). Standard Expo practice is an APP_VARIANT env per EAS profile read in app.config.ts. Proposed: development = com.jetsynthesys.jetkreatemusic.dev / scheme musicjetkreatemobile-dev / 'jetKreate Music (Dev)'; preview = .staging / musicjetkreatemobile-staging / 'jetKreate Music (Staging)'; production unchanged. Assumptions: preview is the staging profile; the production profile stays on the current ids so the existing App Store Connect / Play records and build numbers carry on; a distinct icon is nice-to-have, a name suffix is enough. Depends on the backend request filed alongside (Apple audience list, return_to allowlist), otherwise Apple sign-in on a .dev/.staging build is refused.

## Plan

1. app.config.ts: read APP_VARIANT, set ios.bundleIdentifier, android.package, scheme, name (and an icon variant if cheap)
2. eas.json: env APP_VARIANT=development / staging per profile; production unset
3. lib/auth.ts: RETURN_TO built from the config's scheme (expo-constants), not hard-coded; +native-intent matches any musicjetkreatemobile* scheme
4. EAS: let eas build create credentials for the two new ids; register the iOS App IDs with Sign in with Apple capability
5. App Store Connect record for .staging if it goes through TestFlight; Play internal app for .staging
6. Rebuild dev client (new id), document the variants in README

## Reason

Testers need staging and production on one phone; a shared scheme can hand a sign-in code to the wrong app

## Related files

app.config.ts,eas.json,src/lib/auth.ts,src/app/+native-intent.tsx,README.md

## Acceptance criteria

Dev, staging and production builds install side by side with distinct names; JetSynth and Apple sign-in work on each against its own backend; production build's ids and scheme unchanged

## Test steps

1. `APP_VARIANT=staging npx expo config --json`: name "jetKreate Music (Staging)", scheme musicjetkreatemobile-staging, both ids end .staging. Unset or production: today's ids. A typo in APP_VARIANT fails loudly.
2. Register the two new iOS App IDs (.dev, .staging) with Sign in with Apple, then `eas build --profile development` and `--profile preview` (EAS makes the credentials). Install both next to the production app: three icons, three names, none replaces another. Icons: production dark with a BETA pill, staging amber with STG BETA, dev green with DEV BETA; on Android also check a round launcher mask and themed (monochrome) icons keep the pill whole.
3. With JET-499 deployed and its env set, sign in with JetSynth on the staging build: the sheet returns to the staging app (not production), you land on Home.
4. Same on the dev build (`npm run ios` / `npm run android` now builds .dev locally).
5. On an iPhone, Apple sign-in on the staging build succeeds (needs JET-499's APPLE_BUNDLE_IDS on staging).

## Thread
2026-12-01T19:14:22+05:30 aquib N: created ticket, status: - -> open
2026-12-01T19:14:37+05:30 aquib N: Backend side filed alongside as the next request (Apple audience list, return_to allowlist, env per deployment). Ship order: backend first, then flavoured builds.
2026-12-01T19:14:44+05:30 aquib N: linked decision D-118 (Separate app ids and schemes per build: .dev, .staging, production unchanged)
2026-12-01T19:29:08+05:30 aquib N: status: open -> approved
2026-12-01T19:30:52+05:30 aquib N: status: approved -> in_progress
2026-12-01T19:30:52+05:30 aquib N: Built, uncommitted. app.config.ts maps APP_VARIANT (development|staging|production, unset = production, anything else throws) to name, scheme, bundle id and package; eas.json sets it per profile; npm run ios/android and the native:* scripts build .dev. RETURN_TO comes from the installed app's own id (expo-application), not the served config, so a .dev client gets musicjetkreatemobile-dev://auth whatever dev server it is on. Icon badge skipped: the name suffix tells them apart; add a badged icon if testers still mix them up. Same EAS project and update channels; runtime fingerprints differ per variant, so an OTA reaches only the matching build. Not built on EAS yet: needs the two App IDs registered first.
2026-12-01T19:30:52+05:30 aquib N: status: in_progress -> review — Built in mobile, not committed; Test steps filled
2026-12-01T19:31:15+05:30 aquib N: Checked: the runtime fingerprint differs per variant (ios dev 53af767c.. vs prod 10d562b9..). So eas update must run with the matching APP_VARIANT or the update is published for a runtime no build has. update:preview / update:production now set it; ota-runbook says so.
2026-12-01T19:37:15+05:30 aquib N: Icons per build (user ask): scripts/make-icons.py builds assets/images/variants/<variant>/ from the untouched sources. Production: usual dark background + BETA pill. Staging: amber background + STG BETA. Dev: green background + DEV BETA. Covers iOS light/dark/tinted and Android adaptive fg/bg/monochrome; on Android the pill sits inside the 66% safe circle. --no-beta drops BETA from all three (production then has no pill). Checked at 60px: readable, and the background colour tells them apart first.
2026-12-01T19:40:18+05:30 aquib N: Local Xcode builds: native:ios now takes a variant (scripts/native-ios.sh): native:ios = .dev, native:ios:staging, native:ios:production. It writes APP_VARIANT into ios/.xcode.env.local so the archive's embedded config and fingerprint match. Also set updates.requestHeaders expo-channel-name per variant (development/preview/production): locally built apps had no channel, so they likely never received OTA updates.
2026-12-07T15:22:58+05:30 aquib N: status: review -> done — bulk close requested by aquib N
