---
id: D-119
title: Push over FCM via firebase-admin, replacing Expo push
date: 2026-12-01
status: active
superseded_by: 
repos: music-jetkreate-backend, music-jetkreate-mobile
tickets: JET-500
---

## Context

JET-393 built push over Expo's push service; no device ever registered (mobile has no notifications code). The product wants FCM with our Firebase creds and a notifications module that can later be a separate service with admin-driven broadcasts.

## Options considered

A) keep Expo push (FCM/APNs creds on EAS); B) FCM direct via firebase-admin (already installed and initialised) + @react-native-firebase/messaging on mobile

## Decision

B. Backend sends through admin.messaging() from a self-contained src/modules/notifications module with its own DeviceToken collection; the rest of the app calls only notifyUser().

## Reason

No new backend dependency or creds; FCM topics/multicast fit future admin broadcasts; one Firebase project for auth and push; switching now costs nothing since no tokens exist.

## Consequences

Mobile adds @react-native-firebase (native module, per-variant Firebase config files, APNs key in Firebase). src/shared/push.ts and User.pushTokens are removed. Only the render-ready push is sent; failed/review pushes are dropped until asked for.
