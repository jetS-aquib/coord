---
id: JET-538
title: Lyrics step shows Devanagari: show each line's roman spelling (roman ?? text), as mobile does
from: video-processing-backend
to: iris
filed_by: aquib N
status: in_progress
created: 2026-12-14T16:45:30+05:30
updated: 2026-12-14T17:37:12+05:30
decisions: 
---

## Request

On the music-video Lyrics step, show the romanized spelling of Indic lyric lines instead of the original script, and start the Edit box from it.

## Understanding

Song-read lines carry text (as heard, e.g. Devanagari) and roman (the spelling the video burns; only present when it differs) — JET-268/269. music-jetkreate-backend keeps roman (SongReadV1.ts:79) and mobile renders roman ?? text. iris reads only line.text, so 'Rhythm is a prancer_4 Indian 2' shows आ... / त न ना on the Lyrics step while the burnt video shows aa... / ta na na. Reproduced on the video backend: every Devanagari line has roman. Assumptions: (1) the burnt video is already romanized for untouched lines, because untouched lines are not sent as lyricLines; not checked against the server render. (2) Sending a line back in its own roman spelling counts as unedited (applyLyricEditsV1 / changedLyricLinesV1 compare against line.roman), so the save and render paths need no change. (3) Today an edit made in iris starts from Devanagari and burns in Devanagari; starting the Edit box from roman fixes that too.

## Plan

1. lib/music-video/lyrics.ts (and the section line type music-studio uses): add optional roman?: string.
2. components/music-studio/music-studio.tsx:904: render line.roman ?? line.text.
3. music-studio.tsx:903: Edit box value lyricEdits[key] ?? line.roman ?? line.text.
4. components/music-studio/quality.tsx:181: cut-timeline lyric track shows line.roman ?? line.text.
5. Leave the PUT at :536/:539 as is (the backend already treats text or roman sent back as untouched).

## Reason

Creators check the words on the Lyrics step against the video. iris shows a script the video never burns, and an edit made there burns in Devanagari.

## Related files

apps/iris/components/music-studio/music-studio.tsx,apps/iris/components/music-studio/quality.tsx,apps/iris/lib/music-video/lyrics.ts

## Acceptance criteria

On 'Rhythm is a prancer_4 Indian 2' the Lyrics step and cut timeline show 'aa...' and 'ta na na...' with no Devanagari; English lines unchanged; opening Edit and saving without changes marks nothing as edited; a render burns the same spelling the page shows.

## Test steps

—

## Thread
2026-12-14T16:45:30+05:30 aquib N: created ticket, status: - -> open
2026-12-14T17:35:48+05:30 aquib N: status: open -> approved
2026-12-14T17:37:12+05:30 aquib N: status: approved -> in_progress — picked up in iris
