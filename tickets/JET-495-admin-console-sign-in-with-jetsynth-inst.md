---
id: JET-495
title: Admin console: sign in with jetsynth instead of Firebase Google and email/password
from: music-jetkreate-backend
to: music-jetkreate-web
filed_by: aquib N
status: open
created: 2026-12-01T17:40:15+05:30
updated: 2026-12-01T17:40:22+05:30
decisions: D-117
---

## Request

1. Server action: make verifier, store it in an httpOnly cookie (10 min), redirect to ${BACKEND}/api/auth/jetsynth/start?return_to=<admin origin>/auth/callback&challenge=<S256>
2. app/auth/callback/route.ts: read code or error, POST ${BACKEND}/api/auth/jetsynth/exchange {code, verifier}, set mjk_at/mjk_rt as today, clear the verifier cookie, redirect to /
3. Remove the Firebase client sign-in and the email/password form

## Understanding

Backend JET-493 adds jetsynth sign-in. apps/admin replaces its Firebase Google sign-in and email/password form with a redirect through the backend's /api/auth/jetsynth/start, and a callback route that trades the code server-side and sets the existing mjk_at/mjk_rt cookies. Assumes the admin's public URL is added to the backend's JETSYNTH_RETURN_TO_ALLOWLIST.

## Plan

1. lib/actions.ts signInWithJetsynth
2. app/auth/callback/route.ts
3. login page: one button, show ?error
4. Drop firebase client config if nothing else uses it

## Reason

—

## Related files

—

## Acceptance criteria

Sign in on the admin login page -> Google -> back on the console signed in as the same admin as before

## Test steps

—

## Thread
2026-12-01T17:40:15+05:30 aquib N: created ticket, status: - -> open
2026-12-01T17:40:22+05:30 aquib N: linked decision D-117 (Sign-in through jetsynth with the backend as the confidential client)
