# Archived handoff notes — iris/aquib-n

### 2026-12-31T13:19:06+05:30
JET-675 steps 3 to 7 built in iris, NOT committed (Song and Plan were approved earlier). New: shot-grid.tsx, studio.css. Removed: wrap.tsx, song-strip.tsx. Checked in Chrome with made-up data only, in both themes and at phone width; type check, lint and 101 tests pass. After pictures: ~/Desktop/JET-675-screens/after; the made-up-data tool: .../tool. Not tested: a real upload, a real film, playing from a shot on a real finished video. Next: aquib N looks at it, then commit; one real film only with a yes; then fill Test steps and hand JET-675 back; then batch 9.

### 2026-12-31T12:46:24+05:30
JET-675 steps 1 and 2 built in iris, not committed. Before pictures of every screen are in ~/Desktop/JET-675-screens/before (38), new Song and Plan in .../after, and the made-up-data capture tool in .../tool. The design rules are at the top of components/music-studio/studio.css (new; loaded after music-studio.css). Song: file kept and permission asked after, one waveform, clear part names, "Try again" on a failed price or read. Plan: one preview, one shot list, "Change this shot", one price line. Type check, lint and 100 tests pass. Checked in Chrome with made-up data only: dark, light, phone and 320px; no credits spent, no real upload or film. The change-and-price dialog is still the old one because the finished video page shares it. Next: aquib N approves the look, then the other screens. Not touched otherwise.

### 2026-12-31T12:17:38+05:30
JET-675 filed for the music video studio revamp (UI only, before batch 9); it waits for aquib N to approve it. No code changed. Audited every screen in Chrome and made two real 10-second films: Omni charged 194 credits, Seedance 2.5 charged 309. The full findings, rules and steps are in the request. The tracker artifact has its row, first in batch 9. The local database drops were the network, not Node: on a phone hotspot over a third of IPv4 requests failed on Node 24 as well as 26, and another network had none. Next: once approved, steps 1 and 2 (capture the screens, then redo Song and Plan and show the look). Still open from before: JET-606, JET-607 and JET-668 are committed, not pushed, and one real lip-sync film.

### 2026-12-31T02:57:38+05:30

Session ended while on JET-598. Touched: plan-for-review.md. Nothing committed. (written automatically — no one said what is next)

### 2026-12-31T00:49:08+05:30
JET-668 committed in iris (4b02f879), not pushed. Checked in Chrome. Real answers: the local backend already sends lipSync on Seedance 2.5, song-read says the song is ready, and the price moves from 426 to 428 credits. Faked: a song that cannot, a refused price, a refused start both ways, and starting again after a failed start. No film was started. The local dev server runs Node 26 and keeps losing the database (ERR_HTTP2_INVALID_SESSION); the repo needs Node 24.15+. Next: push, then one real lip-sync film (costs credits), then Test steps. JET-606 and JET-607 are also not pushed.

### 2026-12-30T17:45:00+05:30
JET-668 built in iris, not committed: the Lip sync switch follows song-read's lipSync, the price is asked with lipSync, a lip_sync_unavailable refusal turns it off and keeps the rest, and the echo tick box waits for echoChoice (D-176). Two faults fixed on the way: musicRequest dropped refusals that carry `message` instead of `error`, and after a failed start "Make the plan" replayed the same failed film (old request key). Type check, lint and 99 tests pass. NOT seen in a browser: Chrome was not connected. Next: browser check, then commit. JET-606 and JET-607 are committed, not pushed.

### 2026-12-30T16:44:40+05:30
JET-607 committed in iris (936511ec), not pushed: the five steps Song, People, Story, Plan, Film. New Story step (step-story.tsx) on JET-664's story-ideas; the old Director, Direction and Ready steps are now "More control" (story-control.tsx); one button, "Make the plan", and nothing films before the plan is approved. Type check, lint and 97 tests pass. Walked through in Chrome to the start request with story ideas, pitch and start faked; the Plan and Film screens were not opened, and no real ideas or film were made. The user chose real screens over a sketch, so five people still have to try it. Next: push, one real run, fill Test steps. JET-606 is still not pushed.

### 2026-12-30T13:47:00+05:30
JET-606 committed in iris (c99fef81), not pushed: all directors with no "More directors", and a Lip sync switch that follows the lipSync field on GET /models (lipSyncChoice in lib/music-studio/types.ts). Type check and lint pass, 92 tests pass; seen in Chrome with the field faked. The backend does not send the field yet, so the switch is hidden: see the note on JET-568. Next: push, then a real Seedance lip-sync film once the backend sends it, then fill Test steps.

### 2026-12-30T12:32:22+05:30

JET-659 committed (a9c29c3e), not pushed: ShotVideo in studio-ui.tsx loops one shot's clip at goodSeconds, used by the filming page, the wrap's shot row and the saved video's shot row. Checked in a browser with a made-up clip, not with a real one. JET-633's corrections half is committed too (1bec0f32). Next: push, try a real film and a real lyric save, fill in Test steps.

### 2026-12-29T18:12:33+05:30
JET-644 (People step before the director) and JET-633's upload half committed in iris (acfeaf12), not pushed. JET-633's corrections half is built on JET-632, not committed: words, times, split, join, add, remove, undo by line id, and "It's right" on unsure lines (new lyric-rows.ts). Singer and echo choices are built but hidden while lip sync is off (LIP_SYNC_ENABLED). Type check, lint and 89 tests pass; walked through in Chrome with a stand-in server, not a real save. After a rebase the earlier commits are: JET-615 b4c707c2, 618 a7932b32, 620 2c4a992a, 625 ba56647a, 626 dad9c718, 636 064ca6f9. Next: commit, push with or after the backend's JET-629/632/642/643, one real save and one real set, fill Test steps.

### 2026-12-29T12:01:51+05:30
JET-636 committed in iris (167c0118), not pushed. Release it with or after JET-635. Next: push, make one real set, fill Test steps.

### 2026-12-28T18:19:36+05:30
JET-636 built in iris, not committed: a set with made.wholeBody shows Face, Front, Side, Back; changing the face offers the other three, changing the front offers side and back, with the price; a picture with no known name is still shown. Type check, lint and 81 tests pass; seen in Chrome with a stand-in set and the real price (16), not a real new set. Release after JET-635, which is built but not committed. Next: commit, make one real set, fill Test steps.

### 2026-12-28T00:55:31+05:30
JET-626 committed in iris (fb20af17), not pushed; the plan tracker artifact shows JET-625 and JET-626 as built. Next: push, try one real picture set (costs credits), fill Test steps for both. The board is not syncing from this machine.

### 2026-12-28T00:49:55+05:30
JET-625 committed in iris (947bbe2b), not pushed. JET-626 built, not committed: a card for each person, outfit, place, prop and crowd on the call sheet (film-items.tsx), a side panel to add a photo, describe, change and approve pictures (picture-panel.tsx, use-pictures.ts), and "Describe one" / "Clean up" on the Direction step. Type check, lint and 79 tests pass. Walked through in Chrome with real prices but fake drawing and a fake film. The backend gives no price for redrawing stills, so the panel says it in words. Next: person's check and commit, one real set (costs credits), fill Test steps. The board is not syncing from this machine.

### 2026-12-28T00:32:58+05:30

Session ended while on JET-598. Touched: one-app-called-jetkreate.md. Nothing committed. (written automatically — no one said what is next)

### 2026-12-26T21:27:44+05:30
JET-620 committed in iris (4166c9d7), not pushed: the schema check tells a missing table from a database that did not answer and logs the real error (DATABASE_URL redacted); sign-in, the chat screens and music-video say it can't be reached; the auth POST answers JSON so the button shows the right page. .nvmrc 24.24.0, engines >=24.15 <25 (older Node 24 lacks mock.module exports, so tests fail there). Type check, lint and the new test pass; 11 older test failures are the same without this change. Deployed Node version not seen directly: handover.md says 24 and eve needs >=24. Next: push, fill Test steps.

### 2026-12-26T20:42:36+05:30
JET-618 committed in iris (c997907b), not pushed: the edit price shows what is charged and says filming again is free for now, an offer line on the finished video's change bar, and a bill on That's a wrap and the video page (new bill.ts, film-bill.tsx). Type check, lint and 72 tests pass; seen in Chrome against a fake API with the new fields and without them, not the real backend (JET-602 is not deployed). Next: push, try it with the backend branch running, fill Test steps. The board is not syncing from this machine.

### 2026-12-26T18:33:22+05:30
JET-615 committed in iris (60541588), not pushed: change, price, undo, keep-as-is, delete, re-cuts and reel on the video page; the permission box says what to do; Make another carries the song. Type check, lint and 68 tests pass; walked through in Chrome against a fake API only, not the real backend. Next: try one real edit (costs credits), including undoing a mobile edit on web; push; fill Test steps and send for review. The board is not syncing from this machine.

### 2026-12-23T13:27:49+05:30
JET-598 committed in iris, not pushed: both facts lines end with the backend's filmedOn label and resolution (types.ts, step-working.tsx, video-detail.tsx, one test). Type check and 67 tests pass; seen on localhost with real videos (1080p and 720p) and with the field removed. JET-596 (7295f1c7) is committed, not pushed. Next: push both, close.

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

### 2026-12-14T15:56:22+05:30

Session ended while on JET-531. Touched: apps/iris/components/music-studio/wrap.tsx. Nothing committed. (written automatically — no one said what is next)

### 2026-12-14T15:02:58+05:30

Session ended while on JET-531. Touched: apps/iris/lib/music-studio/quality.ts, apps/iris/lib/music-studio/quality.test.mts, apps/iris/components/music-studio/quality.tsx. 1 commit. (written automatically — no one said what is next)

### 2026-12-14T13:21:26+05:30

Session ended while on JET-531. Touched: apps/iris/app/api/music-studio/[...path]/route.ts. Nothing committed. (written automatically — no one said what is next)

### 2026-12-14T12:15:59+05:30

Session ended while on JET-531. Touched: apps/iris/app/api/music-studio/[...path]/route.ts. Nothing committed. (written automatically — no one said what is next)

### 2026-12-11T11:56:43+05:30

Session ended while on JET-531. 2 commits. (written automatically — no one said what is next)

### 2026-12-09 18:30
Failed renders split from blocked in render-phase (D-131): "Your shots are safe" / "Filming stopped", honest footer. JET-531 all 9 items done, in review. JET-532 filed to video-processing-backend (empty lyrics window crashes the stitch). Next: user verifies JET-531 and approves JET-530/532; nothing committed.

### 2026-12-09 17:05
Done (uncommitted): D-131 render-phase.ts (one tested function for the render lifecycle; fixes paused rail/verb, resumeQueued freeze, orphan "Starting" cards, confirm fall-through, stale reading flag); sweeping waveform (mobile planning-stage grammar, iris colours); finished/detail screen polish; action bar pinned; busy text in footer; balance refresh after refund. Two 20s renders watched end to end.
Next: aquib to approve JET-530 (backend payload fixes) and JET-531 (remaining iris state bugs); commit on go.

<!-- newest first: add a new "### <timestamp>" block on top; what was done, what's next -->
### 2026-12-09T16:55:06+05:30

Session ended. Touched: apps/iris/lib/music-studio/render-phase.ts. Nothing committed. (written automatically — no one said what is next)

### 2026-12-09T16:16:13+05:30

Done (uncommitted): iris links music accounts server-to-server (JET-529; needs IRIS_PARTNER_SECRET on both sides), music credits pill, director chip and quality checks, and a restyle of the music module onto iris tokens (D-130). Verified in the browser up to Ready on localhost:5001. Local dev needs BETTER_AUTH_URL to match the port, and the music backend's ALLOWED_ORIGINS must include the iris origin.
Next: review the rendering and finished screens with a real render; commit when aquib says so; add the deployed iris origin to the music backend's ALLOWED_ORIGINS before release.

### 2026-12-09T15:28:46+05:30

Session ended. Touched: we-have-now-cloned-unified-tiger.md, cross-repo-file-request-first.md. Nothing committed. (written automatically — no one said what is next)
