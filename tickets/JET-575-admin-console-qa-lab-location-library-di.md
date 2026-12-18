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
2026-12-18T16:21:42+05:30 aquib N: Built in music-jetkreate-web/apps/admin, uncommitted: Tuning nav group (QA lab, Places, Directors). /tuning/qa inbox shows each check's picture/clip with its failures; tap chips to say what is really wrong, save -> case. Cases grid, Rules (chips per asset, advanced wording JSON, score on cases, make live/roll back with re-auth), Runs (caught / right-when-flagged per kind with delta vs live). /tuning/places: photo grid, add/edit with director/time chips and plain place/region fields (tags built for you), licence + credit, delete. /tuning/directors: versions + each director in words, test-render, make live/roll back; Reference videos (upload, grammar chips, propose -> edit -> save as version); Test renders (score: QA fails, cuts, median shot). Uploads go through a server route /api/upload (signed /api/ai/gcs-presign + PUT), so tokens/key stay server-side. No contract change. Typecheck + tests green; all screens load against local backend; writes not clicked through (no local verdicts, uploads hit the real bucket). TEST STEPS (no coord command to set them): 1) /tuning/places > Add a photo, pick an image, tick a director, fill licence, Add -> card appears with the picture, name read from it. 2) /tuning/qa after a render: label a flagged check -> appears in Cases. 3) Rules > Score it on the cases -> Runs shows per-kind scores. 4) Directors > Reference videos: upload an mp4 -> done in ~30s with chips; Propose -> Save -> new version in Versions; Make live then roll back to built-in. 5) Sign in as a viewer: buttons hidden; direct calls 403.
