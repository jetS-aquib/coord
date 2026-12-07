---
id: JET-505
title: Send X-Timezone and X-Device-Id on every API request
from: music-jetkreate-backend
to: music-jetkreate-mobile
filed_by: aquib N
status: done
created: 2026-12-02T17:41:20+05:30
updated: 2026-12-07T15:22:58+05:30
decisions: D-122
closed: 2026-12-07
---

## Request

Add two headers to every backend request from the app: X-Timezone (the device's IANA zone, Intl.DateTimeFormat().resolvedOptions().timeZone) and X-Device-Id (a stable per-install id).

## Understanding

Both headers go next to X-Client in src/lib/api.ts (and uploads). X-Timezone: IANA string, e.g. Asia/Kolkata. X-Device-Id: stable across launches; the server stores only a hash. No UI change. OTA-shippable. Assumption: a per-install id (e.g. expo-application's iOS vendor id / Android id, or a UUID kept in secure storage) is acceptable for privacy.

## Plan

1. Read the zone once at startup.
2. Get or create a stable install id.
3. Add both headers in the shared request helper (and uploads).
4. Check one request in the network log.

## Reason

Credits now refill and reset at the user's own midnight (JET-503); the server learns the zone only from X-Timezone. The free signup grant is one per device, and that check is inactive while the app sends no X-Device-Id.

## Related files

src/lib/api.ts, src/lib/uploads.ts

## Acceptance criteria

Every request carries X-Timezone and X-Device-Id; a new account's credit account shows the device's timezone.

## Test steps

—

## Thread
2026-12-02T17:41:20+05:30 aquib N: created ticket, status: - -> open
2026-12-02T17:41:33+05:30 aquib N: linked decision D-122 (Public launch: credits enforced; Free 2000/week and 1500/day; Team plan by verified company domain; windows in each user's timezone)
2026-12-02T17:44:24+05:30 aquib N: status: open -> approved
2026-12-02T17:48:11+05:30 aquib N: App side done, uncommitted: new src/lib/device.ts; api.ts adds X-Timezone (Intl IANA zone, per request) and X-Device-Id (iOS: random UUID in the Keychain, kept across reinstalls; Android: ANDROID_ID) to every api() call and the token refresh. uploads.ts unchanged on purpose: step 1 is api(), step 2 is a pre-signed storage PUT that must not get extra headers. Test: sign in with a fresh account on a device, check the backend log/request headers for both, and the new credit account's timezone = the device's (e.g. Asia/Kolkata). Reinstall and sign up with another email on the same device: no second grant (duplicate_device).
2026-12-07T15:22:58+05:30 aquib N: status: approved -> done — bulk close requested by aquib N
