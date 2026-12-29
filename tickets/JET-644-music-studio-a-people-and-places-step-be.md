---
id: JET-644
title: Music studio: a People and places step before the director, where one photo becomes a full set
from: music-jetkreate-backend
to: iris
filed_by: aquib N
status: approved
created: 2026-12-29T12:52:37+05:30
updated: 2026-12-29T17:22:23+05:30
decisions: 
---

## Request

Make setting up people and places a clear first step, so one photo becomes a full set before anything is planned.

## Understanding

Today photos sit under 'Your photos', marked optional, on the Direction screen, below a pitch written without them. The full set is behind a small 'Clean up' link that does not say what it does.
New step 'People and places', right after the song and before the director, while the song is being read. One photo in, then one clear button: 'Make the full set', with the price. It draws every view, the person looks and presses 'Use these', and everything after is planned from them.
Assumptions: (a) one tap, never by itself, because it spends credits; (b) 'Use just my photo' and 'Skip, let the director choose' stay, so nobody is forced to pay; (c) they can go on while pictures are drawn, but filming waits until each set is approved or set aside; (d) it reuses the photo tray and picture maker already built, moved and not rebuilt; (e) it is the People step of the five-step journey, brought forward, so JET-607 then only keeps the rest; (f) only /music-video changes; (g) same words and order as mobile.

## Plan

Revised 2026-12-29: JET-642 and JET-643 are built, so "until then" below no longer applies. Every film now also draws a missing set by itself while planning (JET-648), but for a real person only their clothes. So this step is how someone sees and approves their own set before the story, and the words should say that skipping still gives a full film.

1. The new step, using today's photo and picture parts. Remove the photo section from Direction; the call sheet cards stay.
2. After a photo: what we saw in it, then 'Make the full set' with the views named and the price, or 'Use just my photo'.
3. Show each view as it lands. Say that the back and hidden sides are our guess. Then Use these, Change something or Try again.
4. A real person: Your photo, Front, Side, Back, once JET-642 is in. Until then, today's views.
5. Send the people and places with /brief (JET-643), and ask for a new pitch if they change.
6. Older drafts open with their photos in the new step. A server without the picture maker shows today's screens.

## Reason

People do not find the full set today, and what they add arrives after the pitch. Web and mobile get the same step.

## Related files

apps/iris/components/music-studio, apps/iris/lib/music-studio

## Acceptance criteria

Someone new, with one photo of a person and one of a place, gets two approved sets without help, before seeing a pitch, and the pitch is about them. The price shown is the price charged. Skipping still makes a film.

## Test steps

—

## Thread
2026-12-29T12:52:37+05:30 aquib N: created ticket, status: - -> open
2026-12-29T17:22:23+05:30 aquib N: status: open -> approved
