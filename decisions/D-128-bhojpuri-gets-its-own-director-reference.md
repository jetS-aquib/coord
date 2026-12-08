---
id: D-128
title: Bhojpuri gets its own director; reference images are QA'd; the special request is never baked raw
date: 2026-12-08
status: active
superseded_by: 
repos: music-jetkreate-backend
tickets: JET-527
---

## Context

No director matched Bhojpuri, so Mira (quiet romance) was pre-selected. The plate, cast portraits and location plates had no QA, though every still is drawn against them. The raw special request reached script, treatment and shot list prompts whenever the app skipped /special/understand.

## Options considered

Bhojpuri: extend Dev/Rohan regexes, or a dedicated director. QA: docs only, or one registry plus checks on reference images. Special request: trust the app's refine call, or refine server-side once per project.

## Decision

A dedicated regional director 'bhojpuri' (Suraj), matched on genre (3) or place/language (2). Chhath goes to devotional. General directors are ordered by tempo/energy but never pre-selected (D-033's reason for the default still holds). qaRegistryV1 holds every redraw rule; the plate, portraits and location/vehicle plates get the frame gate with one redraw. refineSpecialV1 runs once per project at render start and is stored as direction.refined. bakeDirectionV1 only ever bakes cleaned text, capped at 400 characters, framed as a wish. Shot craft (longer shot lines, clip motion line) sits behind flags.render.shotCraft, default off.

## Reason

Ranking was the visible bug, and a borrowed director gives the wrong voice. Reference-image QA is the cheapest check in the pipeline relative to what it protects. Refining server-side covers every entry path without a mobile change.

## Consequences

One more director card (mobile has no bundled fallback art for it until its avatar is generated). Up to 2 extra vision calls per reference image. One small text call per project that has a special request. The baked request line changed wording for every project (not flagged). Pinned clips get only a ~12-word motion phrase, so the pin budget in renderV1.test.ts holds.
