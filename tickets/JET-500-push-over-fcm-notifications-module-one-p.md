---
id: JET-500
title: Push over FCM: notifications module; one push when the final video is ready
from: music-jetkreate-backend
to: music-jetkreate-backend
filed_by: aquib N
status: done
created: 2026-12-01T19:55:19+05:30
updated: 2026-12-07T15:22:58+05:30
decisions: D-119
closed: 2026-12-07
---

## Request

Send one push notification over FCM, using our Firebase Admin creds, when a render's final stitched video is ready. Build it as a self-contained notifications module inside this app that can later be lifted out into its own service and driven from admin (marketing, broadcast).

## Understanding

ASSUMPTIONS: (1) 'Video ready' = RenderPlanV1 status flips to completed with finalVideoUrl, which only happens after the stitch returns (renderOrchestratorV1.ts ~2736); the existing pushRenderV1 status hook is the trigger, no new hook. (2) FCM via firebase-admin@13 already installed and initialised in src/config/firebaseAdmin.ts from FIREBASE_PROJECT_ID/CLIENT_EMAIL/PRIVATE_KEY: no new dependency, no new creds. (3) The Firebase project in FIREBASE_PROJECT_ID is the same one the iOS/Android apps get registered in, and someone uploads an APNs auth key to it for iOS; if not, iOS pushes silently never arrive. (4) 'Just one push for now' means failed/blocked/review pushes from JET-393 are dropped; easy to re-add. (5) Separate module = module owns its data (own DeviceToken collection, not User.pushTokens) and the rest of the app only calls notifyUser(); extracting later means replacing notifyUser's body with an HTTP/queue call. (6) Admin control (campaigns, broadcast, FCM topics, send log) is the NEXT step and is not scaffolded here. (7) Existing pushTokens data is Expo tokens nobody registered in practice; dropped without migration.

## Plan

1. New src/modules/notifications/: index.ts (exports notifyUser + router only), deviceToken.model.ts {userId, token unique, platform, createdAt, lastSeenAt}, fcm.ts (admin.messaging().sendEachForMulticast, <=500/call, drop tokens on registration-token-not-registered / invalid-registration-token), messages.ts (renderReadyMessage), notifications.routes.ts.
2. Keep POST/DELETE /api/users/me/push-tokens {token, platform}; token is now an FCM registration token (non-empty string <=4096).
3. Export the firebase app from config/firebaseAdmin.ts; no-op when unconfigured.
4. pushRenderV1 sends only on completed via notifyUser, data {type:'render_ready', projectId, jobId} (strings); keep push-enabled kill switch; never throws.
5. Delete src/shared/push.ts + test, drop User.pushTokens; admin user detail devices and account delete read/remove from DeviceToken.
6. Update contract api-users.md (token format, push payload); note JET-393 superseded.
7. Tests: fcm dead-token pruning, message text, completed-only trigger.

## Reason

People leave the app during a render and nothing calls them back. JET-393 built push over Expo's push service, but no phone has ever registered a token (mobile has no notifications code), so switching to FCM now breaks nobody and keeps us on the Firebase project we already hold creds for.

## Related files

new src/modules/notifications/*, src/config/firebaseAdmin.ts, src/services/render/renderOrchestratorV1.ts, src/routes/index.ts, src/routes/admin.ts, src/modules/auth/deleteAccount.ts, src/models/User.ts, delete src/shared/push.ts(+test), .coord/contracts/api-users.md

## Acceptance criteria

With a dev build registered (mobile request), start a short render and background the app: when the final video is stitched, '<title> is ready / Tap to watch it.' arrives once on that device, and nothing arrives for failed/review. A token FCM reports unregistered is removed from DeviceToken. With push-enabled off, nothing is sent. Render code imports only notifyUser from the notifications module.

## Test steps

1. Staging env: FIREBASE_PROJECT_ID/CLIENT_EMAIL/PRIVATE_KEY from the Firebase project the apps are registered in; APNs key uploaded there for iOS.
2. From a JET-501 dev build (or any FCM token from that project): POST /api/users/me/push-tokens {token, platform} -> 200; the token is in your user's pushTokens.
3. Start a short render and background the app. When the final video is stitched (status completed), exactly one '<title> is ready / Tap to watch it.' arrives; data = {type:'render_ready', projectId, jobId}. A failed or review render sends nothing.
4. Admin user page shows the device under devices. DELETE the token -> no push on the next render.
5. Turn PostHog push-enabled off -> nothing is sent.

## Thread
2026-12-01T19:55:19+05:30 aquib N: created ticket, status: - -> open
2026-12-01T19:55:36+05:30 aquib N: linked decision D-119 (Push over FCM via firebase-admin, replacing Expo push)
2026-12-02T11:46:48+05:30 aquib N: status: open -> approved
2026-12-02T11:50:28+05:30 aquib N: Built, not committed. src/modules/notifications/ (index.ts is the only door: notifyUser, renderReadyMessage, devicesOf, forgetDevices, pushTokensRouter; DeviceToken collection; FCM via messagingV1() in config/firebaseAdmin.ts, sendEachForMulticast, drops not-registered/invalid tokens). fcm.ts and messages.ts from the plan folded into notifications.ts (one small file). Render hook sends only on render_completed, data {type:'render_ready', projectId, jobId}. src/shared/push.ts(+test) and User.pushTokens removed; admin devices and account delete go through the module. Contract api-users.md updated. firebaseAdmin.ts tolerates a missing private key (tests mocking env). tsc clean; suite equals baseline (13 pre-existing posthog/captcha failures).
2026-12-02T11:54:57+05:30 aquib N: Changed at the dev's request: no new collection. Tokens stay on User.pushTokens [{token, platform, createdAt}], newest last, $slice -10; new non-unique index on pushTokens.token. Registering $pulls the token from every user first (a phone moves accounts), then $push. DeviceToken model removed; admin devices and account delete are back to the committed code (the token goes with the user row). Only modules/notifications writes pushTokens. Splitting into a service later means moving the tokens across then. Suite equals baseline.
2026-12-02T11:58:31+05:30 aquib N: Added at the dev's request: the push is personalised and carries an image. Title '🎬 <song> is ready', body '<first name>, your music video just finished. Tap to watch it.' (fallbacks when either is missing). Image = MusicVideo.posterUrl (first still, public https, same URL the share page uses) as notification.imageUrl; iOS gets mutable-content + fcm_options.image, so it only shows once the app has a notification service extension (JET-501). notifyUser also accepts a function of the user, so callers can personalise without loading the user twice. Contract updated.
2026-12-02T13:43:16+05:30 aquib N: status: approved -> in_progress
2026-12-02T13:43:16+05:30 aquib N: status: in_progress -> review — Committed eb075a8 on feat/director-rnd, not pushed.
2026-12-07T15:22:58+05:30 aquib N: status: review -> done — bulk close requested by aquib N
