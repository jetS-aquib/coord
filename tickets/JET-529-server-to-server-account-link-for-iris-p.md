---
id: JET-529
title: Server-to-server account link for iris (POST /api/auth/partner/iris)
from: iris
to: music-jetkreate-backend
filed_by: aquib N
status: approved
created: 2026-12-09T15:28:28+05:30
updated: 2026-12-09T16:48:46+05:30
decisions: D-131
---

## Request

iris embeds jetKreate Music at /music-video. Today every iris user must click 'Connect music account', which runs a second interactive jetsynth login (prompt=login) through this backend. We need iris to link the already-signed-in user silently, server-to-server.

## Understanding

Add one new public auth route that trusts iris to vouch for a verified email. Assumptions: (a) iris's jetsynth sign-in verifies email (Google idp), so email is the link key, same fallback externalUserId already uses; (b) jetsynth sub may differ between the iris and music clients, so sub is optional and must never overwrite an existing user's jetsynthSub (would break mobile login); (c) signups_closed and inactive-account rules apply exactly as for jetsynth sign-in; (d) response shape identical to /api/auth/jetsynth/exchange so iris reuses its existing token handling and /api/auth/refresh. Guess: a new optional env IRIS_PARTNER_SECRET (server-only, >=32 chars) shared with iris; unset = route returns 404, so nothing changes until both sides set it.

## Plan

1. env.ts: add optional IRIS_PARTNER_SECRET.
2. models/AuthFlowV1.ts: add kind 'partner_nonce' (reuses unique key + 10-min TTL as replay store).
3. auth.service.ts: add partnerUserId({email, sub?, name?}) - find by email, else by jetsynthSub, else assertSignupAllowedV1 + create (mirrors externalUserId); never rewrites jetsynthSub; rejects non-active.
4. New modules/auth/partner.ts: POST /iris - verify x-partner-signature = hex HMAC-SHA256(secret, req.rawBody) with timingSafeEqual, |now-ts|<=60s, burn nonce, then return {user, accessToken, refreshToken}. 401 bad sig/ts/replay, 403 signups_closed with message.
5. Mount in auth.routes.ts as router.use('/partner', ...).
6. Vitest: bad signature, stale ts, replayed nonce, link-existing-by-email, create-new, sub untouched.

## Reason

Both apps sign in through jetsynth but as separate clients, so an iris jetsynth token can't be verified here (HS256 with music's client secret, music's audience). There is no trusted server path today; REQUEST_SIGNING_SECRET ships to clients so it can't vouch for identity.

## Related files

src/config/env.ts, src/models/AuthFlowV1.ts, src/modules/auth/auth.service.ts, src/modules/auth/partner.ts (new), src/modules/auth/auth.routes.ts, src/modules/auth/partner.test.ts (new)

## Acceptance criteria

With IRIS_PARTNER_SECRET set on both sides, opening /music-video in iris links the account with no click and no jetsynth redirect. Unset = 404 and the old connect flow is unchanged. Replayed or unsigned requests get 401. Existing mobile jetsynth login still works for a linked user.

## Test steps

—

## Thread
2026-12-09T15:28:28+05:30 aquib N: created ticket, status: - -> open
2026-12-09T15:29:58+05:30 aquib N: status: open -> approved
2026-12-09T15:32:42+05:30 aquib N: Built (uncommitted). Wire format iris must send: POST /api/auth/partner/iris, JSON body {email, sub?, name?, ts: unix seconds, nonce: 16-128 chars [A-Za-z0-9_-]}, header x-partner-signature = hex HMAC-SHA256(IRIS_PARTNER_SECRET, exact raw body bytes). Sign the exact string you send. Response = jetsynth/exchange shape {user, accessToken, refreshToken}. 404 if secret unset; 401 invalid_signature for bad sig, ts off by >60s, bad/replayed nonce; 400 no email; 403 signups_closed; 401 inactive account. Existing user found by email keeps its jetsynthSub; new users get id jet_<sub> (or iris_<uuid> without sub). TEST STEPS: 1) Without IRIS_PARTNER_SECRET: POST /api/auth/partner/iris -> 404. 2) Set it (>=32 chars), restart, send a signed body for an existing mobile user's email -> 200, same user id as their mobile login; sign in on mobile again -> still works. 3) Resend the identical request -> 401. 4) Change one byte of the body without re-signing -> 401. 5) Signed body with a new email -> 200, new user in Mongo.
2026-12-09T15:44:35+05:30 aquib N: iris side done (uncommitted): linkMusicAccount in lib/music-studio/server.ts calls POST /api/auth/partner/iris from GET /api/music-studio/session; falls back to the old connect flow when IRIS_PARTNER_SECRET is unset or the link fails. Signs the raw body, ts in seconds, 24-byte base64url nonce. Tests: pnpm test:music-studio, 29/29 pass. Backend tests partner+jetsynth 10/10 pass. Needs a backend restart with IRIS_PARTNER_SECRET set before end-to-end check.
2026-12-09T16:48:46+05:30 aquib N: linked decision D-131 (Music render lifecycle is one typed function in iris (render-phase))
