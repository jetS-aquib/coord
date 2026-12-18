---
id: JET-574
title: Atlas Music section: QA lab, location library, director studio screens
from: music-jetkreate-backend
to: iris
filed_by: aquib N
status: open
created: 2026-12-18T13:15:18+05:30
updated: 2026-12-18T13:15:18+05:30
decisions: 
---

## Request

Admin screens in Atlas for tuning QA, uploading real places, and tuning directors.

## Understanding

New /atlas/music/* group in Atlas (admin screens go in Atlas, not music-jetkreate-web/apps/admin). Each screen waits for its backend API: qa (JET-533), locations (JET-571), directors (JET-572). Calls the music backend's /api/admin/* through the existing signed server client (lib/music-studio/server.ts), admin-gated like the rest of Atlas. No user-facing change.

## Plan

1. Atlas nav: Music group.
2. /atlas/music/qa: inbox (mark verdicts right/wrong), cases, rules (edit, test, activate, roll back), runs scoreboard.
3. /atlas/music/locations: upload, tag, licence, preview, usage.
4. /atlas/music/directors: versions, reference videos, proposals, scores.
5. Each screen ships after its backend API is in.

## Reason

—

## Related files

—

## Acceptance criteria

An admin labels a verdict, runs the rules, and sees the per-kind scoreboard in Atlas; non-admins get Atlas's 404.

## Test steps

—

## Thread
2026-12-18T13:15:18+05:30 aquib N: created ticket, status: - -> open
2026-12-18T13:15:24+05:30 aquib N: Linked: D-142.
2026-12-18T13:15:55+05:30 aquib N: Replaced by JET-575: the dev wants these screens in our own admin console (music-jetkreate-web/apps/admin), not Atlas. Please drop this one.
