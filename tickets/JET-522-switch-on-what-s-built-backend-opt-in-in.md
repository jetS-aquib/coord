---
id: JET-522
title: Switch on what's built (backend): opt-in indexable share page and render-recut flag on
from: music-jetkreate-backend
to: music-jetkreate-backend
filed_by: aquib N
status: open
created: 2026-12-08T11:48:15+05:30
updated: 2026-12-08T11:48:15+05:30
decisions: 
---

## Request

Let an owner make a video public: drop noindex on the share page for videos whose owner opted in, keep noindex otherwise, and add a report link. Turn on the render-recut flag so the Status/Reel cut is available. docs/strategic-audit/15 §1 (G2, G3), shortcut 3.

## Understanding

Assumptions: (1) opt-in is a boolean on the share record or MusicVideo, default off for now; the default for Free is a founder decision (F-7). (2) Takedown already exists as a moderation flag (D-108); the report link only records a report for admins and adds no automation. (3) render-recut is a PostHog flag, so turning it on is a flag change, not code. (4) The mobile half (restore the Share link button, opt-in toggle) is a separate request to music-jetkreate-mobile.

## Plan

1. Add a public opt-in field and an endpoint to set it (owner only). 2. sharePage: index only when the video is public and not taken down. 3. A report link that writes an AuditLog entry. 4. Tests for noindex both ways and for a taken-down video. 5. Turn on render-recut in PostHog for everyone.

## Reason

The share page with og:video and a Get the app button is built but hidden (noindex at sharePage.ts:53; the link is hidden in the app). Every share should land on a page that sells the next video.

## Related files

src/modules/share/sharePage.ts, src/modules/musicVideo/musicVideo.controller.ts, src/models/MusicVideo.ts

## Acceptance criteria

A public video's share page has no noindex and renders og:video. A private or taken-down video stays noindex. Report writes an audit entry.

## Test steps

—

## Thread
2026-12-08T11:48:15+05:30 aquib N: created ticket, status: - -> open
