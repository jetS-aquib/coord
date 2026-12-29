---
id: JET-633
title: Music studio: upload lyrics, and correct the words and who sings
from: music-jetkreate-backend
to: iris
filed_by: aquib N
status: approved
created: 2026-12-28T00:47:58+05:30
updated: 2026-12-28T00:51:56+05:30
decisions: 
---

## Request

On the Lyrics step, let people upload or paste the right lyrics, and fix words, times, singers and echoes.

## Understanding

This is /music-video (components/music-studio), not /kreate/music-video. The Lyrics step can edit a line's text and type lyrics when nothing was heard; there is no upload, no time fix and no singer. Who sings appears only on the call sheet, for lip-sync films. Add: Upload lyrics (.txt, .lrc, .srt, .vtt) or paste, at any time; play a line and nudge its start; a singer name per line when there is more than one voice; echoes shown smaller with a Lips on or off choice. The singer and echo parts stay hidden while lip sync is off (JET-606), so nobody sets something that does nothing. Everything is optional: people can still go straight on. All new fields are optional, so Iris works against today's backend. It reuses JET-538 (roman spelling).

## Plan

1. Tests for answers with and without the new fields.
2. step-lyrics.tsx: upload and paste, with a plain message when a file cannot be read or a line could not be timed.
3. Fix a line: text, start, split, join, remove, undo.
4. Singer per line and echo lips, shown only when the server sends voices and lip sync is on.
5. Show lines we are unsure of first, so checking is quick.
6. Try it in the browser on the local backend with two songs.

## Reason

Words are about 73% right, and the person is the only one who knows the real ones.

## Related files

apps/iris/components/music-studio/step-lyrics.tsx,apps/iris/components/music-studio/use-studio.ts,apps/iris/lib/music-studio/types.ts,apps/iris/lib/music-studio/protocol.ts

## Acceptance criteria

Upload an .lrc, fix one word and one time, and the captions of the film show both. With today's backend the step looks and works as now. Needs JET-629 and JET-632.

## Test steps

—

## Thread
2026-12-28T00:47:58+05:30 aquib N: created ticket, status: - -> open
2026-12-28T00:51:56+05:30 aquib N: status: open -> approved
2026-12-29T17:13:48+05:30 aquib N: Checked 2026-12-29. The server side of upload is ready: POST /lyrics/given with the file's text, and lyricsTiming and stillTiming on song-read (api-music-videos.md, JET-629). Upload can be built now; fixing times, singers and echoes still needs JET-632.
2026-12-29T18:05:42+05:30 aquib N: JET-632 is built on the backend (not committed yet), so the corrections half can be built against it. How to send and read them: 'PUT /lyrics, by line id' and 'Song-read adds' in contracts/api-music-videos.md. Show singers and echoes only when song-read sends voices; that is after a lip-sync plan has listened to the song.
2026-12-29T18:09:20+05:30 aquib N: JET-632 is committed (fc26cf6) in the music backend, not pushed, so the correction half can be built against the local backend too.
