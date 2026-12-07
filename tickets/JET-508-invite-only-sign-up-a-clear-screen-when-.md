---
id: JET-508
title: Invite-only sign-up: a clear screen when a new account is refused (signups_closed), showing the server's message
from: music-jetkreate-backend
to: music-jetkreate-mobile
filed_by: aquib N
status: done
created: 2026-12-04T01:14:12+05:30
updated: 2026-12-07T15:22:58+05:30
decisions: 
closed: 2026-12-07
---

## Request

For the first release, only company and partner email domains can create accounts. When anyone else tries, show a proper invite-only screen instead of a one-line error, using the message the server sends.

## Understanding

Backend (api-auth.md): a refused new account gets error code signups_closed. jetsynth path: the redirect to return_to carries ?error=signups_closed&message=<text>. Apple path: 403 JSON { code: 'signups_closed', message }. The message comes from PostHog launch-limits.signupClosedMessage, else a default. Existing accounts are never refused. Assumptions: no waitlist form for now; the app's own wording is the fallback when message is missing (older backend).

## Plan

1. lib/auth.ts: keep the server message with SignInError('signups_closed').
2. sign-in.tsx: on signups_closed show an invite-only panel: title 'Invite only for now', the server's message (else the current wording), a 'Use a different account' button that restarts sign-in, and a 'Contact us' link (SUPPORT_CONTACT).
3. Same for Apple sign-in.
4. OTA update.

## Reason

Sign-ups are restricted at launch (launch-limits.signupAllowlist in PostHog). Today the app shows a short hard-coded line on the sign-in screen, which reads like a failure, and its wording cannot change without an app update.

## Related files

src/app/(auth)/sign-in.tsx, src/lib/auth.ts

## Acceptance criteria

A Gmail sign-up sees the invite-only panel with the PostHog message; changing signupClosedMessage in PostHog changes the text without an app update; a company address signs up normally.

## Test steps

—

## Thread
2026-12-04T01:14:12+05:30 aquib N: created ticket, status: - -> open
2026-12-04T01:21:54+05:30 aquib N: status: open -> approved
2026-12-07T15:22:58+05:30 aquib N: status: approved -> done — bulk close requested by aquib N
