---
owner: music-jetkreate-backend
status: draft
---

# /api/auth

Source: `src/modules/auth/auth.routes.ts`, `src/modules/auth/jetsynth.ts`. All public (no `requireAuth`,
no request signature). Sign-in is through jetsynth (D-117, JET-493).

## Sign-in (app and admin console)

1. `GET /api/auth/jetsynth/start?return_to=<url>&challenge=<S256>` — opened in a browser / system auth
   sheet. `return_to` must exactly match an entry in `JETSYNTH_RETURN_TO_ALLOWLIST` (400 otherwise).
   `challenge` = base64url(sha256(verifier)), 43 chars; the client keeps `verifier`. Redirects to jetsynth
   (Google only).
2. jetsynth comes back to `GET /api/auth/jetsynth/callback` (backend only), which redirects to
   `<return_to>?code=<one-time code>` or `<return_to>?error=<code>`.
   Errors: `signups_closed`, `account_unavailable` (suspended/banned), `sign_in_unavailable` (not
   configured), `sign_in_failed`, and jetsynth's own (`access_denied`, ...).
   With `signups_closed` the redirect also carries `message`: the words to show, set in PostHog
   `launch-limits.signupClosedMessage` (JET-508). Use the app's own wording when it is missing.
3. `POST /api/auth/jetsynth/exchange` `{ code, verifier }` → `200 { user, accessToken, refreshToken }`
   (same token pair as before). `400 { error: 'invalid_code' }` if the code is unknown, used, older than
   10 minutes or the verifier does not match. A code works once.

Existing accounts are linked by verified email on first jetsynth sign-in and keep their `id`.

## Sign in with Apple (iOS app only)

`POST /api/auth/apple` `{ identityToken, rawNonce, authorizationCode?, name? }`
→ `200 { user, accessToken, refreshToken }` (same pair as everything else).

- `rawNonce`: 32+ random chars made by the app. The app passes `sha256hex(rawNonce)` (lowercase hex)
  as `nonce` to `AppleAuthentication.signInAsync`, and sends the *raw* value here.
- `identityToken`, `authorizationCode`: straight from the credential Apple returns.
- `name`: `fullName.givenName + ' ' + fullName.familyName`. Apple gives it only on the first
  sign-in; send it whenever present. New accounts are named "Creator" without it.
- Errors: `400` missing fields; `401 { error: 'apple_token_invalid' }`; `401` account not active or
  email not verified; `403 { code: 'signups_closed', message }` (`message` as above, JET-508).
- Accounts link by verified email like jetsynth. A hidden-email Apple user gets a private relay address,
  so it will not link to their Google account.
- `DELETE /api/users/me` revokes the Apple grant (needs `APPLE_TEAM_ID`/`APPLE_KEY_ID`/`APPLE_PRIVATE_KEY`).

## Session

- `POST /api/auth/refresh` `{ refreshToken }` → `{ accessToken, refreshToken }`. Unchanged.

## Email/password (creator web only, until it moves to jetsynth)

`POST /api/auth/login`, `/users` (register; also `POST /api/users`), `/verify-email`, `/firebase-verify`,
`/forgot-password`, `/reset-password`, `/change-password`.

## Removed

`POST /api/auth/google`, `GET /api/auth/users/one`, `PUT /api/auth/users/:id`. Use `GET /api/users/one`
and `PUT /api/users/:id` (authenticated and signed; `:id` must be the caller).
