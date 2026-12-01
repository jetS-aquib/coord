---
id: JET-498
title: Build flavours: separate dev, staging and production apps (bundle id, package, scheme, name, icon badge)
from: music-jetkreate-mobile
to: music-jetkreate-mobile
filed_by: aquib N
status: approved
created: 2026-12-01T19:14:22+05:30
updated: 2026-12-01T19:29:08+05:30
decisions: D-118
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

—

## Thread
2026-12-01T19:14:22+05:30 aquib N: created ticket, status: - -> open
2026-12-01T19:14:37+05:30 aquib N: Backend side filed alongside as the next request (Apple audience list, return_to allowlist, env per deployment). Ship order: backend first, then flavoured builds.
2026-12-01T19:14:44+05:30 aquib N: linked decision D-118 (Separate app ids and schemes per build: .dev, .staging, production unchanged)
2026-12-01T19:29:08+05:30 aquib N: status: open -> approved
