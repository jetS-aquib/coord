---
id: JET-570
title: Music studio UX: one step shell, a visual call-sheet timeline, live dailies, plain errors
from: music-jetkreate-backend
to: iris
filed_by: aquib N
status: review
created: 2026-12-18T02:50:47+05:30
updated: 2026-12-22T12:38:31+05:30
decisions: 
---

## Request

Make the music studio feel like a modern product, not another AI tool, while keeping the upload-and-Continue flow stakeholders like.

## Understanding

Same steps and the same backend calls: UI only, no backend change. Revised 2026-12-22 with the person's approval, after the audit (12/20) and a check of the current code, because about half the first plan already exists. The ms-* classes stay: they already use the shared design tokens, and replacing them is high risk for little visible gain. Lip sync is hidden (JET-565), so there is no who-sings lane. The time estimate is a rough range worked out in the browser, because the backend sends none. Assumption: the finished-video page opened from the library is not a creation step, so it has no progress rail.

## Plan

1. Audit the studio (done). P1s: raw backend errors, a failed project shows its error over another video, no progress on phones, long shot strips overflow, low contrast and 9-10px text.
2. Plain errors: one tested translator used by every studio request, start failures and render errors.
3. Split music-studio.tsx into a state hook and one component per step, with no behaviour change.
4. One progress rail from Song to Film on every creation screen, phones included.
5. One song timeline (waveform, song parts, shots) on both the call sheet and the Working screen; it scrolls for long films, and stills and clips land in it.
6. Rough time left while filming; one clear main button on a stopped film; contrast and text size fixes.

## Reason

music-studio.tsx is one 1,367-line component with ad-hoc ms-* classes; the call sheet is lists; waits are spinners; backend 400 text is shown raw.

## Related files

apps/iris/components/music-studio/*, apps/iris/app/(tools)/music-video/page.tsx, music-studio.css

## Acceptance criteria

Upload to finished video in Iris on desktop and mobile widths with only Continue presses; every step has the same shell; the call sheet shows the timeline; no raw backend errors.

## Test steps

1. Open /music-video and click a video marked Needs you that never started: it opens its own "Your film did not start" screen with a plain reason, not a banner over another video.
2. Open a stopped video (Drafts tab): the song strip shows parts, shots and the wave; click a shot to play it; "Pick up where it stopped" is the only white button.
3. Start a new video and press Continue to the call sheet: the same 7-step rail is on every screen; click a shot in the strip to open its details.
4. Press Film: clips fill the strip, and after two shots and a minute a rough time left appears.
5. Repeat at phone width: the rail shows every step as a dot plus the current name, and nothing is cut off.

## Thread
2026-12-18T02:50:47+05:30 aquib N: created ticket, status: - -> open
2026-12-22T12:27:29+05:30 aquib N: status: open -> approved
2026-12-22T12:31:13+05:30 aquib N: Understanding and Plan revised after the audit and a check of the current code, as the person asked. Kept ms-* classes, dropped the who-sings lane, added the audit's P1 fixes.
2026-12-22T12:38:31+05:30 aquib N: status: approved -> in_progress
2026-12-22T12:38:31+05:30 aquib N: status: in_progress -> review — Built to the revised plan. Not seen running: Lyrics to Ready, a real call sheet and a real filming run (both mocked).
2026-12-22T17:04:34+05:30 aquib N: On prod: new song walked Song to Ready to a real call sheet (2 shots) with the 7-step rail and timeline. Not yet watched: a real filming run (live dailies, time left).
2026-12-22T17:09:15+05:30 aquib N: Prod filming run watched end to end (10s Draft, 2 shots, 71s): Filming 0 of 2, then 2 of 2 with the quality check, Cutting, That's a wrap; film plays, video page opens, unused hold came back. 'Time left' did not show: by design it needs shots still to film after two have landed and a minute has passed, so only a longer film can show it.
