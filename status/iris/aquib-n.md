# iris — aquib N

- **Current task:** JET-598 model and resolution on "That's a wrap" and the video page (in review)
- **Status:** waiting on human
- **Blockers:** —
- **Last updated:** 2026-12-23T13:27:49+05:30

## Handoff notes

### 2026-12-23T13:27:49+05:30
JET-598 built in iris, not committed: both facts lines end with the backend's filmedOn label and resolution (types.ts, step-working.tsx, video-detail.tsx, one test). Type check and 67 tests pass; seen on localhost with real videos (1080p and 720p) and with the field removed. JET-596 (7295f1c7) is committed, not pushed. Next: commit, push both, close.

### 2026-12-23T12:21:50+05:30

JET-596 committed in iris, not pushed: the call sheet line and its schema field are gone (call-sheet.tsx, types.ts). No backend or mobile change. Type check and 66 tests pass; seen on localhost with real call sheet data. Next: push, close.

### 2026-12-23T12:13:20+05:30

JET-595 is live and was watched on a real 10 s Draft on prod ('Prod test JET-595'); works. JET-594 also holds there: quoted about 116, charged 113, no 'other' line. Next: the user closes 594 and 595; decide on the outdated 'Not in the estimate' line on the call sheet.

### 2026-12-22T19:54:30+05:30

JET-595 committed in iris, not pushed: render-phase.ts says "Checking your shots" when the stage is "checking". Type check and 66 music studio tests pass; not watched on a live render. JET-592 and JET-593 are still waiting to be closed. Next: push, then watch one short film reach the check.

### 2026-12-22T16:10:50+05:30

JET-592 and JET-593 live on prod (1de117e0), both handed back for review. A real 10s Draft ('Prod test JET-592') was made on prod from song to finished film; all screens worked. It was quoted about 98 credits and charged 108, plus 5 under 'other' and 2 for pitches. Next: decide whether to file the quote gap at music-jetkreate-backend; see 'time left' on a longer film.

### 2026-12-22T12:38:37+05:30

JET-565 and JET-570 built in iris, uncommitted, both handed back for review. music-studio.tsx is split into use-studio.ts plus one file per step; plain errors in lib/music-studio/errors.ts; one 7-step rail; song-strip.tsx on the call sheet and Working screen. Typecheck, lint and 63 tests pass. Call sheet and filming were checked with mocked data only. Next: walk a new song through to a real call sheet and film, then commit.

### 2026-12-22T11:45:11+05:30

JET-589 committed in iris (6d69335e) and handed back for review: music charges appear on Usage under jetKreate Music, with tier labels and a kind per call category. JET-585 (37e4a9c6, 3836d9ad) is also waiting on review. D-154: Omni is music's floor. Nothing pushed. Next: the reviewer closes 585 and 589; the backend works JET-587.

### 2026-12-21T19:10:30+05:30

JET-585 committed in iris (37e4a9c6) and handed back for review. Migration run on Neon branch ep-crimson-thunder-auqo30za; the Atlas pages were checked in the browser; the signed API smoke test passed 23/23. Next: the music backend switches to the wallet per api-music-wallet.md. Before the prod deploy, confirm the untracked prod migrations (newer than git) with the team, reset the neondb_owner password, and delete the test branch.

### 2026-12-21T19:30:00+05:30

JET-585 built in iris, uncommitted: migration 0071_music_wallet (not yet run), lib/music-wallet/*, app/api/internal/music/[...op], Atlas Music card on plan/customer Pricing tabs, music-tier features in Access, sweep skips mvideo: holds plus 7-day release, contract api-music-wallet.md. Typecheck, tests, build green. Next: run the migration on a DB branch, hand-test, commit, then `coord review 585` with test steps.

### 2026-12-21T18:09:35+05:30

Session ended while on JET-531. 1 commit. (written automatically — no one said what is next)

### 2026-12-21T14:27:12+05:30

Session ended while on JET-531. 1 commit. (written automatically — no one said what is next)

### 2026-12-17T16:59:26+05:30

Session ended while on JET-531. 1 commit. (written automatically — no one said what is next)

### 2026-12-15T19:30:00+05:30

Batch 2 committed (2c10ea1). Batches 3-5 iris side built, uncommitted, endpoints checked through the proxy; needs a manual run on a fresh call sheet. Batch 6 blocked on JET-533. Gaps needing backend: three pitches, per-portrait note on recast.

### 2026-12-15T17:30:00+05:30

JET-544 batch 2 built, uncommitted, waiting on a manual test: SSE follow in music-studio.tsx, events path allowlisted in protocol.ts, just-in tile reveal, notify-on-finish button. Next JET-544 parts wait on JET-541/542/543/533.

### 2026-12-14T17:57:09+05:30

Session ended while on JET-531. Touched: apps/iris/components/music-studio/music-studio.tsx. Nothing committed. (written automatically — no one said what is next)

### 2026-12-14T17:04:45+05:30

Session ended while on JET-531. 1 commit. (written automatically — no one said what is next)

