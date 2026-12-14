---
id: JET-536
title: Optional pagination for the project list (GET /api/music-videos), fully backward compatible
from: iris
to: music-jetkreate-backend
filed_by: aquib N
status: review
created: 2026-12-14T13:02:46+05:30
updated: 2026-12-14T13:11:16+05:30
decisions: D-132
---

## Request

Add optional paging to GET /api/music-videos (and /api/v1/music-videos). With no paging params the endpoint must behave exactly as today — same plain array, same order, every project — so the mobile app needs no change. Iris will opt in by passing the params.

## Understanding

Today: the list returns a JSON array of every project, newest-updated first, each with renderStatus/resumable/stalled/thumbnailUrl/videoDurationSeconds from latestRenderStatesV1. Assumptions: (1) the mobile app calls this endpoint without query params and parses the body as an array, so the no-param response must stay byte-compatible; (2) when params ARE passed, the body should ideally still be a plain array (so a shared client parser never breaks), with the next-page cursor returned out-of-band — I suggest an X-Next-Cursor response header (added to Access-Control-Expose-Headers) and absent/empty when there is no next page; if the backend team prefers an envelope { items, nextCursor } only when params are passed, that also keeps mobile safe — your call, record it in a decision; (3) cursor should be opaque and stable under updates (e.g. updatedAt + id), not a page number, because updatedAt changes while a render runs; (4) optional filter ?bucket=finished|draft|in-progress would help iris's shelves but is a nice-to-have, not required.

## Plan

1. Accept optional ?limit (1–50) and ?cursor on the list route; validate with zod; no params -> current code path untouched.
2. Keyset query on (updatedAt desc, id desc) with limit+1 to know whether a next page exists; join render states only for the returned page.
3. Return the next cursor (header or opt-in envelope; decide and record).
4. Tests: no-param response identical to today (same array, order, fields); paged walk returns every project exactly once even if one is updated mid-walk.
5. Document in .coord/contracts/api-music-videos.md under the list endpoint.

## Reason

listMusicVideos does MusicVideo.find({ userId }).sort({ updatedAt: -1 }) with no limit and then joins render states for every row. Iris Home now shows 12 at a time with 'Show more' client-side, but it still downloads every project; this grows with every video a user makes.

## Related files

src/modules/musicVideo/musicVideo.controller.ts (listMusicVideos), src/modules/musicVideo/musicVideo.routes.ts, .coord/contracts/api-music-videos.md

## Acceptance criteria

GET /api/music-videos with no params returns exactly what it returns today. With ?limit=12 it returns at most 12 plus a way to get the next page; walking all pages yields every project once. Mobile app unchanged and working.

## Test steps

1. curl the list with no params before and after the change; diff the bodies — identical. 2. curl ?limit=5, follow the cursor until it ends; count equals the no-param count, no duplicates. 3. Open the mobile app's video list — unchanged.

## Thread
2026-12-14T13:02:46+05:30 aquib N: created ticket, status: - -> open
2026-12-14T13:04:00+05:30 aquib N: status: open -> approved
2026-12-14T13:10:41+05:30 aquib N: linked decision D-132 (List paging: plain array always, next cursor in X-Next-Cursor, keyset on updatedAt+id)
2026-12-14T13:11:15+05:30 aquib N: status: approved -> in_progress
2026-12-14T13:11:16+05:30 aquib N: status: in_progress -> review — Optional ?limit/?cursor. No params gives the old query and the old response (mobile sends ?userId only). Body is always a plain array; next cursor in X-Next-Cursor (CORS-exposed). D-132. Contract updated. Iris: its music-studio proxy must forward the X-Next-Cursor header to the browser, or read it server-side.
2026-12-14T13:21:15+05:30 aquib N: Iris side done (uncommitted): music-studio proxy forwards X-Next-Cursor; Home loads videos?limit=24 and fetches the next page from 'Show more' when it runs out; shelf counts read 'N+' until the list is complete. Verified locally: limit=5 walk = 5 pages, 21 projects, no duplicates; only difference from the no-param list is tie order for two projects with identical updatedAt (paged breaks ties by id).
