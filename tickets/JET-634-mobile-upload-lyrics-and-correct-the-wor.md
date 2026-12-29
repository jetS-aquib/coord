---
id: JET-634
title: Mobile: upload lyrics, and correct the words and who sings
from: music-jetkreate-backend
to: music-jetkreate-mobile
filed_by: aquib N
status: approved
created: 2026-12-28T00:48:00+05:30
updated: 2026-12-28T00:51:59+05:30
decisions: 
---

## Request

The same lyrics upload and fixes as Iris, in the app.

## Understanding

The Lyrics screen edits a line's text, and the typed-lyrics sheet opens only when nothing was heard. Add the same as Iris, in the same words: upload or paste at any time, fix a line's time, singer and echo lips. The file picker (expo-document-picker) is already installed, so no new package. Singer and echo choices stay hidden while lip sync is hidden (JET-608). The build in TestFlight sends none of this and keeps working. All new fields are optional.

## Plan

1. Types and calls for the new optional fields in generation.ts.
2. manual-lyrics-sheet.tsx: upload a file or paste, also on a song that was heard.
3. lyrics.tsx: play a line, nudge its start, split, join, remove, undo.
4. Singer and echo lips, only when the server sends them and lip sync is on.
5. Same messages as Iris for unreadable files and lines that could not be timed.
6. Check against today's backend and the new one, on Android and iPhone.

## Reason

Web and mobile must have the same steps and features.

## Related files

src/app/(create)/lyrics.tsx,src/features/create/manual-lyrics-sheet.tsx,src/lib/generation.ts

## Acceptance criteria

The same song and .lrc file give the same lines, times and singers as on Iris. The old build still completes a film. Needs JET-629 and JET-632.

## Test steps

—

## Thread
2026-12-28T00:48:00+05:30 aquib N: created ticket, status: - -> open
2026-12-28T00:51:59+05:30 aquib N: status: open -> approved
2026-12-29T17:13:49+05:30 aquib N: Checked 2026-12-29. Same as JET-633: upload can be built now on POST /lyrics/given; the fixes still need JET-632.
2026-12-29T18:05:43+05:30 aquib N: JET-632 is built on the backend (not committed yet), so the corrections half can be built against it. How to send and read them: 'PUT /lyrics, by line id' and 'Song-read adds' in contracts/api-music-videos.md. Show singers and echoes only when song-read sends voices; that is after a lip-sync plan has listened to the song.
2026-12-29T18:09:21+05:30 aquib N: JET-632 is committed (fc26cf6) in the music backend, not pushed, so the correction half can be built against the local backend too.
