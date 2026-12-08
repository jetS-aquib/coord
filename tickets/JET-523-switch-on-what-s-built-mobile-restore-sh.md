---
id: JET-523
title: Switch on what's built (mobile): restore Share link with a Public toggle
from: music-jetkreate-backend
to: music-jetkreate-mobile
filed_by: aquib N
status: open
created: 2026-12-08T11:48:17+05:30
updated: 2026-12-08T11:48:17+05:30
decisions: 
---

## Request

Restore the hidden 'share-link' item on the video page (video/[id]/index.tsx:422) and add a 'Public on jetKreate' toggle that calls the backend opt-in, depending on the backend request above. WhatsApp should get the link, so the og:video preview shows. docs/strategic-audit/15 shortcut 3.

## Understanding

Assumptions: (1) the share-link code path still works and was only hidden for the store release. (2) The toggle defaults off until the founder decides F-7. (3) App Links are out of scope for now; the link opens the web page.

## Plan

1. Restore 'share-link' in the menu. 2. Add the Public toggle wired to the backend opt-in. 3. Log share_link_created with public true/false. 4. OTA.

## Reason

Links travel further on WhatsApp than 20 MB files, and every link lands on a page with a Make yours button.

## Related files

src/app/(app)/video/[id]/index.tsx, src/lib/share.ts, src/lib/analytics.ts

## Acceptance criteria

Share link opens the share page; a public link shows the video preview in WhatsApp; the toggle round-trips.

## Test steps

—

## Thread
2026-12-08T11:48:17+05:30 aquib N: created ticket, status: - -> open
