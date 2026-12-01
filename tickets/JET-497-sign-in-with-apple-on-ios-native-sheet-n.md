---
id: JET-497
title: Sign in with Apple on iOS (native sheet) next to Continue with Google
from: music-jetkreate-backend
to: music-jetkreate-mobile
filed_by: aquib N
status: open
created: 2026-12-01T18:51:02+05:30
updated: 2026-12-01T18:51:02+05:30
decisions: 
---

## Request

Contract: .coord/contracts/api-auth.md, section "Sign in with Apple". Backend: music-jetkreate-backend src/modules/auth/apple.ts (appleSignIn), mounted in src/modules/auth/auth.routes.ts.
1. npx expo install expo-apple-authentication; app.json ios.usesAppleSignIn: true; rebuild the dev client
2. Show AppleAuthentication.AppleAuthenticationButton only when Platform.OS === 'ios' && await AppleAuthentication.isAvailableAsync(), under Continue with Google (Apple HIG: same size and prominence)
3. rawNonce = 32 random bytes as hex (expo-crypto getRandomBytes); hashed = await Crypto.digestStringAsync(SHA256, rawNonce) (lowercase hex)
4. signInAsync({ requestedScopes: [FULL_NAME, EMAIL], nonce: hashed })
5. POST /api/auth/apple { identityToken, rawNonce, authorizationCode, name } as a publicRoute; name = [givenName, familyName].filter(Boolean).join(' ') or omit
6. Store the returned pair with session.ts setTokens, same as the jetsynth path
7. ERR_REQUEST_CANCELED = user closed the sheet: no error message. 401 apple_token_invalid / 403 signups_closed: show the message from the body

## Understanding

App Store guideline 4.8: an app offering Google sign-in must also offer an equivalent privacy-friendly option, and Sign in with Apple is the one reviewers accept without argument. jetsynth has no Apple provider, so Apple goes straight to our backend, which is already built (POST /api/auth/apple, D-117 for the rest of sign-in). iOS only; Android stays Google-only. Assumes expo-apple-authentication (Expo's own module) is an acceptable new dependency and that the App ID can get the Sign in with Apple capability.

## Plan

1. Add expo-apple-authentication and the usesAppleSignIn flag
2. lib/auth.ts signInWithApple() doing steps 3-6
3. sign-in.tsx: Apple button on iOS under the Google one, error handling
4. Rebuild the dev client; test on a real iPhone (the simulator needs an Apple ID signed in)

## Reason

App Store review (guideline 4.8) for a Google-only sign-in

## Related files

app.json,package.json,src/lib/auth.ts,src/app/(auth)/sign-in.tsx

## Acceptance criteria

On an iPhone: tap Sign in with Apple, Face ID, back in the app signed in; a second sign-in lands on the same account; cancelling the sheet shows no error; Android shows no Apple button

## Test steps

—

## Thread
2026-12-01T18:51:02+05:30 aquib N: created ticket, status: - -> open
2026-12-01T18:51:14+05:30 aquib N: Backend side is built in music-jetkreate-backend (uncommitted with JET-493): src/modules/auth/apple.ts, route in auth.routes.ts, Apple grant revoked in deleteAccount.ts. Checked by src/modules/auth/apple.test.ts (good token, wrong nonce, wrong audience, wrong signer). Sign-in needs no Apple keys; revoke-on-delete needs APPLE_TEAM_ID, APPLE_KEY_ID, APPLE_PRIVATE_KEY on the server.
