---
id: JET-590
title: Director's pitch must match the picks the person kept or changed
from: music-jetkreate-backend
to: music-jetkreate-backend
filed_by: aquib N
status: review
created: 2026-12-22T15:15:51+05:30
updated: 2026-12-22T16:07:08+05:30
decisions: 
---

## Request

When someone keeps a starter look's picks or changes a pick by hand, the director's pitch must describe those picks, and the render must follow the picks if the two still differ.

## Understanding

1. POST /brief does not receive the picks already made, so the pitch is written blind to them. 2. scriptV1 and treatmentV1 give the model both the picks ('what the artist asked for') and the pitch as a commitment, with no rule for a conflict. 3. Assumption: the picks win, because they are the person's latest choice. 4. Additive only: older apps that send no picks get exactly today's brief, and TestFlight keeps working. 5. Iris needs a small follow-up to send the picks to /brief.

## Plan

1. /brief accepts an optional 'picks' object (story, cast, place, mood, where). When sent, the prompt tells the director those are fixed and the pitch must describe them; ranked keeps them first.
2. scriptV1 and treatmentV1: one added sentence, only when there is a pitch: where the pitch and what the artist asked for disagree on who, where or mood, follow what the artist asked for.
3. Tests: no picks sent gives an unchanged brief prompt; with picks they appear as fixed; the conflict rule appears only with a pitch.
4. Update the api-music-videos contract; then Iris sends the picks.

## Reason

Smoke test 2026-12-22 on prod: the pitch promised two people in a warm bedroom while the picks said one person at a chai stall; the call sheet mixed both. Iris now refills picks a previous director set, but starter looks and hand-made picks can still disagree with the pitch.

## Related files

src/modules/musicVideo/musicVideoV1.routes.ts, src/pipeline/direction/briefV1.ts, src/pipeline/direction/scriptV1.ts, src/pipeline/direction/treatmentV1.ts

## Acceptance criteria

With picks 'just one' and 'a chai stall', the pitch describes one person at a chai stall. With a pitch about two people and picks for one, the call sheet has one person. A request without picks behaves as today.

## Test steps

Music backend deployed with this change. Unit tests: `npx vitest run src/pipeline/direction/tests/fixedPicksV1.test.ts`.

1. In the studio, let a director write a pitch. Change "who's in it" to "Just one" when the pitch talks about two people, then make a 10 s Draft with stills first. The call sheet has one person throughout.
2. POST /api/v1/music-videos/brief with a directorId and `picks: { "cast": "solo", "where": "a chai stall" }`. The pitch is about one person at a chai stall, and `ranked.cast[0]` is `solo`.
3. The same call without `picks` answers as before. The TestFlight app's brief screen still works.

## Thread
2026-12-22T15:15:51+05:30 aquib N: created ticket, status: - -> open
2026-12-22T15:21:31+05:30 aquib N: status: open -> approved
2026-12-22T16:06:03+05:30 aquib N: Browser test found two gaps, fixed in the backend (not committed yet): with any cast but a crowd, every prompt now says nobody is added around the cast; and the treatment's self-review can no longer move the video off a place the person picked. Same inputs, real models, 4 runs each: before 0/4 stayed in the picked place and all had crowds, after 4/4 stayed and none did.
2026-12-22T16:07:08+05:30 aquib N: status: approved -> in_progress
2026-12-22T16:07:08+05:30 aquib N: status: in_progress -> review
