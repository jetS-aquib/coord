---
id: JET-575
title: Admin console: QA lab, location library, director studio screens
from: music-jetkreate-backend
to: music-jetkreate-web
filed_by: aquib N
status: in_progress
created: 2026-12-18T13:15:52+05:30
updated: 2026-12-18T16:17:19+05:30
decisions: D-143
---

## Request

Admin screens for tuning QA, uploading real places, and tuning directors, in our own admin console.

## Understanding

In music-jetkreate-web/apps/admin (the dev's call: our own admin panel, not Iris Atlas), next to the existing system/models screen whose save-test-activate flow these copy. Each screen waits for its backend API: qa (JET-533), locations (JET-571), directors (JET-572). Uses the console's existing admin auth and backend client. No user-facing change. Replaces JET-574.

## Plan

1. Nav: a Tuning group.
2. /tuning/qa: inbox (mark verdicts right/wrong), cases, rules (edit, test, activate, roll back), runs scoreboard.
3. /tuning/locations: upload, tag, licence, preview, usage.
4. /tuning/directors: versions, reference videos, proposals, scores.
5. Each screen ships after its backend API is in.

## Reason

—

## Related files

—

## Acceptance criteria

An admin labels a verdict, runs the rules and sees the per-kind scoreboard in the console; non-admins are refused like the rest of the console.

## Test steps

—

## Thread
2026-12-18T13:15:52+05:30 aquib N: created ticket, status: - -> open
2026-12-18T13:15:55+05:30 aquib N: linked decision D-143 (QA rules and directors become versioned config bundles, edited in our admin console (music-jetkreate-web); real places only from team-uploaded licensed photos)
2026-12-18T13:18:52+05:30 aquib N: status: open -> approved
2026-12-18T13:45:43+05:30 aquib N: Backend for the QA screens is built (JET-533, uncommitted at time of writing): /api/admin/qa — GET verdicts?jobId&target&verdict&kind&labelled&limit&before; POST verdicts/:id/label {expected:{kind:bool}, note}; GET/POST cases, PATCH cases/:id {expected, note, archived}; GET rules (live, versions, seed acts/criteria/cut/kinds), GET rules/:v, POST rules {payload:{asks, acts, note}}, POST rules/:v/activate (C2 re-auth); POST runs {rulesVersion: n|'seed'|'live', caseIds?} -> 202 {runId}; GET runs, GET runs/:id (run + baseline + per-kind delta). Permissions qa.read / qa.write / qa.activate. Case uploads use the existing presign; only our bucket URLs are accepted.
2026-12-18T14:32:25+05:30 aquib N: Backend for the QA and locations screens is committed on music-jetkreate-backend feat/director-rnd (JET-533: 1c2983a, 24b7e55; JET-571: a70aef1), not pushed or deployed yet. Locations API: /api/admin/library/places — GET ?tag=director:bhojpuri&limit (each row: id, name, description, imageUrl, tags[], licence, credit{author,sourceUrl,licenceUrl}, uses); POST {imageUrl (our bucket only: upload through the existing presign first), tags[] (director:<id>|place:<kebab>|region:<slug>|time:dawn|day|golden|dusk|night, at least one director: tag, director:any for all), licence (required), credit{author,sourceUrl,licenceUrl}, name?, description? (read from the photo when missing)} -> 201 {place}; PATCH /places/:id (same fields, partial); DELETE /places/:id -> 204. Permissions content.read / content.write. Director ids: stays-close, fills-floor, holds-frame, punjabi-pop, bollywood, devotional, indie-hindi, bhojpuri, street-pulse, coastal-getaway, neon-chase. Director screens wait on JET-572.
2026-12-18T16:17:19+05:30 aquib N: status: approved -> in_progress — work started in music-jetkreate-web
