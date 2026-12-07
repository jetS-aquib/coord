---
id: JET-450
title: Console v2: global search, meta endpoint, uniform paging, user labels on references
from: music-jetkreate-web
to: music-jetkreate-backend
filed_by: aquib N
status: done
created: 2026-11-26T15:07:26+05:30
updated: 2026-12-07T15:22:58+05:30
decisions: D-109
closed: 2026-12-07
---

## Request

(1) GET /admin/search?q= returns typed hits across users (email, id, name), renders (jobId), music videos/podcasts (id, title), ledger (idempotency key, paymentId later). (2) GET /admin/meta returns enums: render statuses in pipeline order and stages, ledger types, audit actions, config bundles, kill switches with labels, plan ids/names, and the JSON schema of rate card, plans, settings, launch-limits and each config bundle (zod -> JSON schema) for form editors. (3) Cursor paging on /users and /renders too (keep total where cheap). (4) Every row that references a user includes userEmail.

Full 15-field spec: music-jetkreate-web/planning/ui-ux-audit/09-backend-feasibility-tickets.md#b3. Suggested priority: P1.

## Understanding

The console hard-codes bundles, kill switches, audit actions, ledger kinds, render statuses and stages; has no search; and shows raw userIds on renders, audit, ledger and frozen accounts. Paging is skip on /users and /renders, cursor elsewhere. Support needs 6+ steps to find a render from an email; lists drift from the backend; ids instead of people. Assumptions: this is a feasibility request from the console v2 audit; the backend team decides the approach and may split or reject parts. Data: No new collections; an index for search (users.email exists; jobId/title indexes to verify). Schema: Possibly text index on MusicVideo.title; verify existing indexes. Events: None. Security: Search results respect B1 permissions; no PII beyond what list endpoints already return.

## Plan

1. Confirm feasibility and answer the open questions: Is zod-to-json-schema an acceptable new backend dependency (decision record)? Keep skip paging for back-compat during transition?
2. Propose the API shape (GET /admin/search, GET /admin/meta; /users and /renders accept cursor; userEmail on renders, ledger, audit, frozen, topSpenders rows.) and update the owned contract.
3. Build behind the existing admin guard; expected behaviour: Pasting a jobId returns exactly that render as the first hit in < 300 ms on current data.
4. Fill Test steps.
Risks: Regex search on large collections without indexes; cap and index. Dependencies: None.

## Reason

Console v2 UI/UX audit (planning/ui-ux-audit). The web console will not start this work until these APIs are final.

## Related files

—

## Acceptance criteria

Search finds a user by partial email, a render by full jobId, a video by title word; /meta lists every value the console currently hard-codes; schema output validates the live rate card; /users?cursor= works.

## Test steps

1. `GET /api/admin/search?q=<part of an email>` returns that user; `?q=<full jobId>` returns the render first; `?q=<a word of a video title>` returns the video. 2. `GET /api/admin/meta`: render statuses, stages, ledger types, audit actions, bundles, kill switches, plans and JSON schemas are all there. 3. `GET /api/admin/users?limit=2` then `?limit=2&cursor=<nextCursor>`: next two users, no repeats. 4. `GET /api/admin/renders` and `/billing/ledger`: every row has userEmail.

## Thread
2026-11-26T15:07:26+05:30 aquib N: created ticket, status: - -> open
2026-11-26T15:11:59+05:30 aquib N: status: open -> approved
2026-11-26T15:35:33+05:30 aquib N: linked decision D-109 (Console v2 backend: admin roles, re-auth, audit hardening, metrics store, finance store and the business defaults behind them)
2026-11-26T15:38:09+05:30 aquib N: BUILT. Contract 'Me, search, meta' and 'Access › User labels'. GET /search?q= returns typed hits with exact matches first, filtered by role. GET /meta returns every enum the console hard-codes, plus JSON Schemas (input shape) of the rate card, plans, settings and each config bundle. That uses zod 4's own z.toJSONSchema, so no new dependency. The launch-limits payload has no zod schema yet, so it isn't in /meta. /users (sort=newest) and /renders take ?cursor= and return nextCursor plus total; skip still works. userEmail is on renders, content, feedback, assets, elements, ledger, reports frozen/topSpenders, search, ops stuck. Search uses unanchored regex with maxTimeMS 2s and limit 10, fine at today's size; an index or Atlas Search is the upgrade.
2026-11-26T15:38:11+05:30 aquib N: status: approved -> in_progress
2026-11-26T15:38:11+05:30 aquib N: status: in_progress -> review — built; see the BUILT note and Test steps
2026-12-07T15:22:58+05:30 aquib N: status: review -> done — bulk close requested by aquib N
