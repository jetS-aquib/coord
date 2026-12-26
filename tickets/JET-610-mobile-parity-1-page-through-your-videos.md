---
id: JET-610
title: Mobile parity 1: page through 'your videos', filter them, and say what really happened to a stopped one
from: music-jetkreate-backend
to: music-jetkreate-mobile
filed_by: aquib N
status: review
created: 2026-12-26T15:33:11+05:30
updated: 2026-12-26T19:04:30+05:30
decisions: 
---

## Request

Load videos a page at a time, add All / Finished / Drafts, and label stopped films as stopped.

## Understanding

Home loads every video at once (48 on the test account). GET /api/music-videos already takes ?limit and ?cursor and returns the next cursor in the X-Next-Cursor header; without them it returns the full list, which is what installed builds use. The app's api() helper returns only the body, so it must expose that header. Seen in the emulator: projects whose film stopped are labelled DRAFT and counted as 'in progress', and open to 'That did not finish. The render stopped.' with no cause. Assumption: the header count must come from loaded items or be dropped, because the server sends no total. Rules: the backend stays additive, the build in App Review needs none of this, and no backend change is required. Works against today's server. JS only, so it can go out over the air to builds with the same fingerprint. Code: simple, small files, short comments.

## Plan

1. api(): a way to read a response header, existing callers unchanged.
2. listMusicVideos(limit, cursor); Home loads more near the end; pull to refresh restarts from the first page.
3. The 15 s refresh updates the first page without dropping later ones.
4. Filter: All, Finished, Drafts, as on web.
5. A stopped film says Stopped, not Draft; 'in progress' counts only films being made.
6. Build JET-599 (model and resolution) in the same update.

## Reason

Web and mobile should offer the same things (dev, 2026-12-26). Found by comparing the code of both apps and walking the app in the emulator.

## Related files

src/lib/api.ts, src/lib/music-videos.ts, src/app/(app)/index.tsx, src/features/create/narration.ts

## Acceptance criteria

With 48 videos the first page loads alone and scrolling brings the rest, with no repeats or gaps. Deleting or finishing a video while scrolled keeps the place. A stopped film is never called a draft.

## Test steps

1. Run the backend from feat/batch-1-safety-net and open Home on the 48-video account. The count has a "+" and more videos load as you scroll, with none repeated.
2. Wait 15 seconds while scrolled down. The list stays where it is.
3. Tap Drafts. A stopped film says "Stopped" and a failed one "Failed". Open the stopped one: it says "Filming stopped" and how many shots are saved.
4. Scroll down, long-press a video you do not need and delete it. The list stays where it is.
5. `node scripts/library-check.mts` prints "library: ok".

## Thread
2026-12-26T15:33:11+05:30 aquib N: created ticket, status: - -> open
2026-12-26T18:22:04+05:30 aquib N: status: open -> approved
2026-12-26T19:04:30+05:30 aquib N: status: approved -> in_progress — built in 1f0f132
2026-12-26T19:04:30+05:30 aquib N: status: in_progress -> review — Committed as 1f0f132, not pushed. Tested on the Android emulator with a stub server; not yet on a real backend or iOS.
