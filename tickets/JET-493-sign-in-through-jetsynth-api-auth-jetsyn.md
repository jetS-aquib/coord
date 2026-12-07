---
id: JET-493
title: Sign-in through jetsynth: /api/auth/jetsynth start, callback, exchange; remove /google and the unauthenticated /api/auth/users copies
from: music-jetkreate-backend
to: music-jetkreate-backend
filed_by: aquib N
status: done
created: 2026-12-01T17:39:59+05:30
updated: 2026-12-07T15:22:58+05:30
decisions: D-117
closed: 2026-12-07
---

## Request

—

## Understanding

Replace our own sign-in with jetsynth (auth.jetstudio.app, an OIDC provider) for the app and admin console. jetsynth only redirects to http(s), so the backend is the confidential client and hands the app a one-time code guarded by the app's own PKCE pair. After sign-in we issue our existing JWT pair; requireAuth, signing and refresh are unchanged. Existing users are linked by verified email on first jetsynth sign-in and keep their id. Google only (idp_hint=google). Creator web keeps email/password until it moves.

## Plan

1. AuthFlowV1 model (state + handoff rows, 10 min TTL, read once)
2. modules/auth/jetsynth.ts: GET /start, GET /callback, POST /exchange
3. User.jetsynthSub + authProvider jetsynth; AuthService.jetsynthUserId finds/links/creates
4. Delete POST /google and the unauthenticated GET /api/auth/users/one and PUT /api/auth/users/:id; PUT /api/users/:id only updates yourself
5. Escape the email regex in UserRepository (a+b@x.com matched aab@x.com)
6. JETSYNTH_* env vars; contract api-auth rewritten
7. Self-check test for return_to allowlist, PKCE verifier and exact email match

## Reason

—

## Related files

src/modules/auth/jetsynth.ts,src/models/AuthFlowV1.ts,src/models/User.ts,src/modules/auth/auth.*.ts,src/config/env.ts

## Acceptance criteria

A Google account signs in through jetsynth and gets our tokens; an existing account keeps its id and data; a handoff code works once and only with its verifier; POST /api/auth/google is 404

## Test steps

—

## Thread
2026-12-01T17:39:59+05:30 aquib N: created ticket, status: - -> open
2026-12-01T17:40:22+05:30 aquib N: linked decision D-117 (Sign-in through jetsynth with the backend as the confidential client)
2026-12-01T17:44:13+05:30 aquib N: status: open -> approved
2026-12-07T15:22:58+05:30 aquib N: status: approved -> done — bulk close requested by aquib N
