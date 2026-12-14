---
title: iris and music-jetkreate-backend changed together, 2026-12-14
added: 2026-12-14
updated: 2026-12-14
by: aquib N
---

aquib N changed iris and music-jetkreate-backend in the same sitting.

**iris** — apps/iris/components/music-studio/fix-shots.tsx, apps/iris/components/music-studio/music-rail.tsx, apps/iris/components/music-studio/music-studio.tsx, apps/iris/components/music-studio/wrap.tsx, apps/iris/app/api/music-studio/[...path]/route.ts, apps/iris/lib/music-studio/library.ts, apps/iris/lib/music-studio/library.test.mts
  - JET-531: music-studio proxy: compare Origin to the request's own origin
  - JET-531: music home: loading placeholders instead of a false empty state during the silent link
  - JET-531: music home: library filters, uniform tiles, show more, real video length
  - JET-531: music create flow (playback bar, named steps, production card, clean titles) + library paging via X-Next-Cursor (JET-536)
  - JET-531: music song step: title and shape while the song is read (like mobile)
  - JET-531: music render screens: shot timeline on call sheet and finished video, call-sheet progress rail and honest cost line, filming start time
  - JET-531: music quality checks made visible (script supervisor card, tile scans and stamps, take bars, wrap badge) and an edit bay for the cut stage
  - JET-531: music create steps aligned (director's note, one-row styles, "Below:" cue); render URL survives reload (?video=); quality checks follow the stage, pass/fail only, "what we caught" summary at the cut
  - JET-531: music: wrap page and video page redesigned film-first for tall and wide (big player, large title, shared playable shot row); QC "Quality check" placed by shape; draggable part window; lyrics spacing; lettering preview hidden
  - JET-531: music song read waits for the song's length + 5 min, survives brief network errors, and stops its animation with a clear message when it gives up
  - JET-531: music blocked renders open a fix screen (why each shot failed, suggested wording, re-film only those or cut without them) wired through the proxy; failed tiles open their reason; quality check rests when nothing is filming and shows every re-shot shot that fits; re-shooting stamp no longer collides with the spinner; "I'll direct myself" never waits on or overwrites the person's picks; header named Music-video
  - JET-538: lyrics show each line's roman spelling (roman || text) on the Lyrics step, edit boxes and cut timeline, as mobile; an edited line drops its stale roman
  - JET-531: music-video uses the side pane like Director (new, your videos, drafts, in progress with status, recent, credits); in-page brand bar removed, steps bar only while creating
  - JET-531: music pick-a-track redesigned: one clickable drop zone (permission box nudges instead of disabling), looks moved into the side column; Browse songs card removed
  - JET-531: music keeps one draft (replacing asks first), drops it once the server owns the video or after a week untouched; create steps live in the URL and a reload reopens them only for a recent draft; style row leads with the chosen look; "Below:" hint no longer carries over
  - JET-531: music filming and call-sheet footer sits at the bottom again (the see-through top bar no longer takes 68px from the page)
  - JET-531: music keeps up to 5 drafts (current one moves to Drafts; with 5, starting another asks before deleting the oldest); every draft expires after a week untouched or once filming
**music-jetkreate-backend** — now-we-have-integrated-iridescent-kay.md, iris-is-platform-wallet.md, src/modules/musicVideo/musicVideo.controller.ts, src/index.ts, src/modules/musicVideo/listPaging.test.ts, src/services/render/renderOrchestratorV1.ts, src/services/render/planFailureV1.test.ts, api-music-videos.md

_Written automatically from the activity log._

Why they moved together is not recorded here. If you know, write it under this line —
that sentence is the whole point, and the rest is only there so you recognise the change.

Why they moved together is not recorded here. If you know, write it under this line —
that sentence is the whole point, and the rest is only there so you recognise the change.

Why they moved together is not recorded here. If you know, write it under this line —
that sentence is the whole point, and the rest is only there so you recognise the change.

Why they moved together is not recorded here. If you know, write it under this line —
that sentence is the whole point, and the rest is only there so you recognise the change.

Why they moved together is not recorded here. If you know, write it under this line —
that sentence is the whole point, and the rest is only there so you recognise the change.

Why they moved together is not recorded here. If you know, write it under this line —
that sentence is the whole point, and the rest is only there so you recognise the change.

Why they moved together is not recorded here. If you know, write it under this line —
that sentence is the whole point, and the rest is only there so you recognise the change.

Why they moved together is not recorded here. If you know, write it under this line —
that sentence is the whole point, and the rest is only there so you recognise the change.

Why they moved together is not recorded here. If you know, write it under this line —
that sentence is the whole point, and the rest is only there so you recognise the change.

Why they moved together is not recorded here. If you know, write it under this line —
that sentence is the whole point, and the rest is only there so you recognise the change.

Why they moved together is not recorded here. If you know, write it under this line —
that sentence is the whole point, and the rest is only there so you recognise the change.

Why they moved together is not recorded here. If you know, write it under this line —
that sentence is the whole point, and the rest is only there so you recognise the change.

Why they moved together is not recorded here. If you know, write it under this line —
that sentence is the whole point, and the rest is only there so you recognise the change.

Why they moved together is not recorded here. If you know, write it under this line —
that sentence is the whole point, and the rest is only there so you recognise the change.

Why they moved together is not recorded here. If you know, write it under this line —
that sentence is the whole point, and the rest is only there so you recognise the change.

Why they moved together is not recorded here. If you know, write it under this line —
that sentence is the whole point, and the rest is only there so you recognise the change.
