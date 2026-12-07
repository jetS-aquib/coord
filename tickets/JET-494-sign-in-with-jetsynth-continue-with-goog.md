---
id: JET-494
title: Sign in with jetsynth (Continue with Google) instead of email/password
from: music-jetkreate-backend
to: music-jetkreate-mobile
filed_by: aquib N
status: done
created: 2026-12-01T17:40:14+05:30
updated: 2026-12-07T15:22:58+05:30
decisions: D-117
closed: 2026-12-07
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

src/lib/auth.ts, src/lib/session-context.tsx, src/app/(auth)/sign-in.tsx, src/app/(auth)/_layout.tsx, src/app/+native-intent.tsx, src/features/auth/auth-screen.tsx, src/config/env.ts; deleted src/app/(auth)/create-account.tsx, verify.tsx

## Acceptance criteria

Tap Continue with Google -> system sheet -> back in the app signed in; killing and reopening keeps you signed in; after sign-out the next sign-in asks for the Google account again

## Test steps

1. Sign out (or fresh install). The sign-in screen has one button, Continue with JetSynth (JetSynth mark on it); no email, password, Create an account or Forgot password.
2. Tap it. The system sheet opens jetsynth's sign-in (Google for now). Pick an account. The sheet closes and you land on Home signed in, greeted by your name.
3. Kill and reopen the app: still signed in, no sheet.
4. Settings > Sign out, then Continue with Google again: the sheet asks for the Google account again (ephemeral session).
5. Tap Continue with JetSynth and close the sheet: no error shown. With the backend's JETSYNTH_* env unset, tapping it shows "Sign-in is not available right now".

## Thread
2026-12-01T17:40:14+05:30 aquib N: created ticket, status: - -> open
2026-12-01T17:40:22+05:30 aquib N: linked decision D-117 (Sign-in through jetsynth with the backend as the confidential client)
2026-12-01T17:44:16+05:30 aquib N: status: open -> approved
2026-12-01T17:47:12+05:30 aquib N: Built. No new dependency (expo-crypto, expo-web-browser, expo-linking already installed). Added src/app/+native-intent.tsx: on Android the musicjetkreatemobile://auth?code= redirect also reaches Expo Router, which has no /auth route and would show Unmatched route; it is rewritten to /sign-in (a no-op) while openAuthSessionAsync reads the URL. Also removed the remembered-email hook and the now-unused WEB_URL / RECAPTCHA_SITE_KEY env exports. Backend default JETSYNTH_RETURN_TO_ALLOWLIST already is musicjetkreatemobile://auth.
2026-12-01T17:47:12+05:30 aquib N: status: approved -> in_progress
2026-12-01T17:47:12+05:30 aquib N: status: in_progress -> review — Built in mobile, not committed; Test steps filled
2026-12-01T18:28:30+05:30 aquib N: Button rebranded to 'Continue with JetSynth' with the JetSynth colour mark (copied from auth-main/public/brand/jetsynth-mark-color-v1.png, 96px, into assets/images), so the label still holds when JetSynth adds Apple. One line under the title says what JetSynth is. Button gained an optional image prop. Backend still sends idp_hint=google, so today the sheet goes straight to Google; drop the hint there when JetSynth offers a chooser.
2026-12-01T18:41:43+05:30 aquib N: Sign-in layout reworked for one button: render fills the top two-thirds and fades into canvas; mark, title, button and terms sit together at the bottom. Dropped the 'every Jet app' line (not everyone knows the Jet apps), the keyboard handling and the remembered-email hook. AuthScreen gained a footer slot.
2026-12-07T15:22:58+05:30 aquib N: status: review -> done — bulk close requested by aquib N
