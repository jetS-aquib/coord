---
id: JET-494
title: Sign in with jetsynth (Continue with Google) instead of email/password
from: music-jetkreate-backend
to: music-jetkreate-mobile
filed_by: aquib N
status: approved
created: 2026-12-01T17:40:14+05:30
updated: 2026-12-01T17:44:16+05:30
decisions: D-117
---

## Request

1. verifier = 43+ random url-safe chars; challenge = base64url(sha256(verifier))
2. WebBrowser.openAuthSessionAsync(`${API}/api/auth/jetsynth/start?return_to=musicjetkreatemobile://auth&challenge=${challenge}`, 'musicjetkreatemobile://auth', { preferEphemeralSession: true })
3. On success read `code` (or `error`: signups_closed, account_unavailable, sign_in_unavailable, sign_in_failed, access_denied) from the returned URL
4. POST /api/auth/jetsynth/exchange {code, verifier} as a publicRoute -> {user, accessToken, refreshToken}; store with the existing session.ts setTokens
5. fetchProfile: use GET /api/users/one?id= (signed, authed); /api/auth/users/one is gone
6. Remove create-account, verify, forgot-password link; sign-out stays local-only

## Understanding

Backend JET-493 adds jetsynth sign-in. The app replaces sign-in, create-account and verify screens with one 'Continue with Google' button that runs the system auth sheet (not a WebView: Google blocks embedded webviews). No new dependency: expo-web-browser and expo-crypto/crypto are enough. Tokens, refresh and request signing stay exactly as they are. Assumes the release that ships this is the first App Store build, so no old builds need the removed /api/auth/users/one.

## Plan

1. lib/auth.ts: signInWithJetsynth() doing steps 1-4
2. sign-in.tsx: one button, error messages per error code
3. Delete create-account.tsx, verify.tsx and their routes
4. fetchProfile path change

## Reason

One account across jetKreate products; removes our password handling

## Related files

—

## Acceptance criteria

Tap Continue with Google -> system sheet -> back in the app signed in; killing and reopening keeps you signed in; after sign-out the next sign-in asks for the Google account again

## Test steps

—

## Thread
2026-12-01T17:40:14+05:30 aquib N: created ticket, status: - -> open
2026-12-01T17:40:22+05:30 aquib N: linked decision D-117 (Sign-in through jetsynth with the backend as the confidential client)
2026-12-01T17:44:16+05:30 aquib N: status: open -> approved
