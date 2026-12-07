---
id: JET-501
title: Register for FCM push and open the video when 'your video is ready' is tapped
from: music-jetkreate-backend
to: music-jetkreate-mobile
filed_by: aquib N
status: done
created: 2026-12-01T19:55:36+05:30
updated: 2026-12-07T15:22:58+05:30
decisions: 
closed: 2026-12-07
---

## Request

Register the device for FCM push after sign-in, send the token to the backend, and when the 'your video is ready' notification is tapped, open that video's screen — whether the app was killed, in the background or open.

## Understanding

ASSUMPTIONS: (1) Transport is FCM for both platforms (D- decision filed with this), so the app needs @react-native-firebase/app + /messaging with config plugins; expo-dev-client is already used so native modules are fine. expo-notifications getDevicePushTokenAsync alone is not enough: on iOS it returns a raw APNs token FCM cannot address. (2) Each variant (dev/staging/prod) needs google-services.json and GoogleService-Info.plist from the same Firebase project as the backend's FIREBASE_PROJECT_ID, plus the iOS push entitlement and an APNs key uploaded to Firebase — someone with the Firebase/Apple accounts must provide these. (3) Token API: POST /api/users/me/push-tokens {token, platform:'ios'|'android'} after sign-in and on onTokenRefresh; DELETE same path {token} on sign-out (contract api-users.md, updated under JET-500). (4) Payload data: {type:'render_ready', projectId, jobId}; route is /video/{projectId} (src/app/(app)/video/[id]/index.tsx). (5) If the tap arrives while signed out, go to sign-in and land on the video after. (6) Foreground: show it as a banner (or in-app toast) — your call. (7) Ask permission at a sensible moment (e.g. after starting the first render), not at launch; Android 13+ needs POST_NOTIFICATIONS.

## Plan

1. Add @react-native-firebase/app + messaging, config plugins, per-variant Firebase config files, iOS push entitlement / background mode.
2. Permission request + getToken() + POST push-tokens after sign-in; onTokenRefresh re-posts; DELETE on sign-out.
3. Tap handling: getInitialNotification (killed), onNotificationOpenedApp (background), onMessage (foreground) -> type render_ready -> router to /video/{projectId}; defer until signed in.
4. Dev build on a real iOS and Android device; test end to end against JET-500.

## Reason

Renders take minutes and people leave the app. The backend (JET-500) will send one FCM push when the final video is stitched; the app has no notifications code today, so nothing can receive it.

## Related files

package.json, app.json/app.config.ts (plugins, entitlements), firebase config files per variant, src/app/_layout.tsx (tap listeners), auth sign-in/sign-out (token register/remove), new src/lib/push.ts

## Acceptance criteria

On a dev build (iOS and Android), sign in, allow notifications, start a short render, background or kill the app: '<title> is ready' arrives when the final video is stitched; tapping it opens that video's screen in all three states (killed, background, foreground). Signing out removes the token: no push arrives for that account afterwards. Depends on JET-500.

## Test steps

—

## Thread
2026-12-01T19:55:36+05:30 aquib N: created ticket, status: - -> open
2026-12-01T19:55:40+05:30 aquib N: Transport decision is D-119 (FCM via firebase-admin, replacing Expo push). Backend half is JET-500.
2026-12-02T11:58:31+05:30 aquib N: Backend now sends an image (the video's first still) and the person's first name: see contract api-users.md. Android shows the image with no app work. iOS needs a Notification Service Extension target (e.g. via @react-native-firebase/messaging's NSE helper / an Expo config plugin), its own bundle id per variant (<app id>[.dev|.staging].NotificationService) and provisioning through EAS. Firebase: register all three bundle ids (com.jetsynthesys.jetkreatemusic, .dev, .staging) as iOS apps in the Firebase project and ship each variant's GoogleService-Info.plist; one APNs auth key (.p8) uploaded once covers all three. Android is out of scope for release but its google-services.json comes from the same place.
2026-12-02T12:17:08+05:30 aquib N: status: open -> approved
2026-12-02T12:21:58+05:30 aquib N: App side written, not built: RNFirebase v27 (+ expo-build-properties dynamic frameworks, which v27 requires), own NSE (native/nse, attaches fcm_options.image, no Firebase in the extension) via expo-nse-plugin as <app id>.NotificationService, token POST/DELETE in session, tap routing in root layout (held until signed in and inside the app), permission asked when a render starts, Android foreground = Alert with Watch. Blocked on firebase/<variant>/GoogleService-Info.plist + google-services.json; without them the build has no push and prebuild warns. Shares app.config.ts/package.json/README with uncommitted JET-498.
2026-12-07T15:22:58+05:30 aquib N: status: approved -> done — bulk close requested by aquib N
