---
id: JET-499
title: Accept the app's dev and staging builds: Apple audience list, per-variant sign-in return_to, env per deployment
from: music-jetkreate-mobile
to: music-jetkreate-backend
filed_by: aquib N
status: open
created: 2026-12-01T19:14:37+05:30
updated: 2026-12-01T19:14:44+05:30
decisions: D-118
---

## Request

The app is splitting into three builds (JET-498): com.jetsynthesys.jetkreatemusic(.dev|.staging), schemes musicjetkreatemobile(-dev|-staging). Sign-in must work from each against the backend it points at.

## Understanding

Two things break when the bundle id / scheme differ per build. (1) Apple: apple.ts verifies identityToken with audience = env.APPLE_BUNDLE_ID (one value), so a .dev or .staging token gets 401 apple_token_invalid. Revoke on account delete also sends client_id = APPLE_BUNDLE_ID, and Apple only revokes with the client_id the grant was issued to. (2) JetSynth: /start refuses a return_to not in JETSYNTH_RETURN_TO_ALLOWLIST, so musicjetkreatemobile-staging://auth gets 400. Assumption: a deployment can legitimately serve more than one app build (a dev client is often pointed at staging), so both settings become lists rather than one value per server. JETSYNTH_REDIRECT_URI (the backend's own callback) and the jetsynth client do not change. No contract shape changes; api-auth.md gains a note on the lists.

## Plan

1. env.ts: APPLE_BUNDLE_IDS comma list (default com.jetsynthesys.jetkreatemusic); keep APPLE_BUNDLE_ID read as a fallback for one release
2. apple.ts: jwt.verify audience = the list; store the token's aud on the user (appleClientId) at sign-in
3. deleteAccount revoke: client_id = user.appleClientId ?? first of the list
4. apple.test.ts: a token for a second listed id passes, an unlisted id fails
5. Env per deployment, set by whoever owns infra:
   - production: APPLE_BUNDLE_IDS=com.jetsynthesys.jetkreatemusic; JETSYNTH_RETURN_TO_ALLOWLIST=musicjetkreatemobile://auth,<admin callback>
   - staging: APPLE_BUNDLE_IDS=com.jetsynthesys.jetkreatemusic.staging,com.jetsynthesys.jetkreatemusic.dev,com.jetsynthesys.jetkreatemusic; JETSYNTH_RETURN_TO_ALLOWLIST=musicjetkreatemobile-staging://auth,musicjetkreatemobile-dev://auth,musicjetkreatemobile://auth,<admin callback>
   - local .env.example: the .dev values
   - APPLE_TEAM_ID / APPLE_KEY_ID / APPLE_PRIVATE_KEY: one Sign in with Apple key covers every App ID in the team, so the same three values on every deployment
6. api-auth.md: note both lists

## Reason

Without it Apple and JetSynth sign-in fail on every non-production build once JET-498 lands

## Related files

src/config/env.ts,src/modules/auth/apple.ts,src/modules/auth/apple.test.ts,src/modules/users/deleteAccount.ts,src/models/User.ts,.env.example,.coord/contracts/api-auth.md

## Acceptance criteria

Staging backend: Apple sign-in from a .staging build succeeds; a token for an unlisted bundle id is 401; jetsynth /start accepts musicjetkreatemobile-staging://auth and still refuses anything not listed; deleting an Apple account made on .staging revokes the grant

## Test steps

—

## Thread
2026-12-01T19:14:37+05:30 aquib N: created ticket, status: - -> open
2026-12-01T19:14:44+05:30 aquib N: linked decision D-118 (Separate app ids and schemes per build: .dev, .staging, production unchanged)
