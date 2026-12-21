---
id: D-154
title: Omni is music's floor: music uses gemini-omni-1.2-flash even when Access locks it, never refuses a render for a locked model
date: 2026-12-21
status: active
superseded_by: 
repos: iris, music-jetkreate-backend
tickets: JET-585, JET-587
---

## Context

D-152 put music models under Iris Access. The JET-585 contract said music must refuse if every candidate model is locked; JET-587 said music never refuses and ends its fallback at Omni. Omni is in Iris's catalog and lockable.

## Options considered

(a) Refuse with a reason when every candidate is locked. (b) Omni is the floor: music uses it even if Access locks it.

## Decision

(b). Music walks its fallback chain past locked models and ends at gemini-omni-1.2-flash regardless of its Access lock. Never refuse a render for a locked model or quality. To stop music for a plan or person, use music_limits (0 renders a day, or freeze).

## Reason

Every plan must render a 3-minute song (JET-587 done-when). Mobile builds already out, including the Apple review build, have no error code for 'model locked', so a refusal shows up as a broken render. Omni is open on every plan today anyway.

## Consequences

Locking Omni in Access still gates Studio but not music. Admins who want music off must use music_limits. The contract api-music-wallet.md says so.
