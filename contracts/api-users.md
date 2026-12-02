---
owner: music-jetkreate-backend
status: stub
---

# /api/users

**stub: needs review** — generated during onboarding by reading `src/routes/index.ts` and the
mounts in `src/routes/index.ts`. This is a *description*, not a source of truth:
the routes validate with zod schemas that are not yet published as a machine-readable
artifact. Prefer generating one (see contracts/README.md) over growing this file.

## Endpoints

- `GET /api/users/one`
- `POST /api/users`
- `PUT /api/users/:id`
- `DELETE /api/users/me` (JET-364) — deletes the signed-in account and everything it owns. Auth + signature, no body.
  The access token must be under 5 minutes old: refresh first (`POST /api/auth/refresh`), then call.
  - `200 { success: true }` — gone; every token for it now gets 401. Sign out locally.
  - `401 { code: 'REAUTH_REQUIRED' }` — token older than 5 minutes; refresh and retry once.
  - `401 { code: 'INVALID_TOKEN' }` — already deleted, or a bad token.

- `POST /api/users/me/push-tokens { token: '<FCM registration token>', platform?: 'ios'|'android' }`:
  saves this device's FCM token (messaging().getToken(); up to 10 devices, the least
  recently registered drop off). Registering again refreshes it; a token registered by
  another account moves to this one. `DELETE` with `{ token }` removes it; call it on
  sign-out. Both `200 { success: true }`; a missing/empty token is `400`.
  One push is sent, over FCM, when a render's final video is ready:
  notification `{ title: '🎬 <title> is ready', body: '<First name>, your music video just finished. Tap to watch it.', image: <poster still, https> }`
  (iOS sends `mutable-content: 1` and `fcm_options.image`; the app's notification service extension attaches it),
  `data: { type: 'render_ready', projectId, jobId }` (all strings) — open `/video/{projectId}`.
  The PostHog `push-enabled` flag is the kill switch. JET-393, JET-500, D-119.

## Notes

Same handlers as `/api/auth/users/*`, mounted twice for backward compat. `POST /api/users` is public registration; the rest need auth + signature.

Request and response shapes are not documented yet. All paths mount under `/api`
(`src/index.ts`). Unless noted above, each requires a valid JWT (`requireAuth`) and a
valid HMAC-SHA256 request signature (`requireSignature`).
