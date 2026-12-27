---
id: JET-629
title: Lyrics upload: text, .lrc, .srt and .vtt, fitted to the song with word times kept
from: music-jetkreate-backend
to: music-jetkreate-backend
filed_by: aquib N
status: approved
created: 2026-12-28T00:47:21+05:30
updated: 2026-12-28T00:51:41+05:30
decisions: 
---

## Request

Let a person give us the right lyrics as a file or as text, on any song of theirs, and keep the time of every word.

## Understanding

Today typed lyrics (JET-392) work only when the song read heard nothing, and are spread evenly (D-097). They are also stored on the shared read, so one person's words can reach another person with the same audio. Now lyrics can be given even when words were heard, and belong to that person only. Files are read here (plain text work, no new package); timing comes from the video service. If timing fails, line times from the file are used, else the even spread as today, and the answer says which. Assumptions: .lrc word times are used as hints and corrected to the audio; [Chorus] headings, singer names and tags are removed from the words, but singer names are kept as a hint for who sings; library tracks still refuse; existing fields and POST /lyrics/manual keep their shape for the installed app.

## Plan

1. Tests first: one parser per format, bad files, Windows line ends, repeated .lrc time tags, headings, size limits.
2. lyricsFileV1.ts: file text in, lines out.
3. New route for giving lyrics, stored per person beside the corrections; ask the video service for word times.
4. songReadV1 lays the person's lyrics over the read, so story, shots, captions and lip sync all see the same words.
5. Send the timed words on every stitch.
6. POST /lyrics/manual uses the same timing; aligned becomes true when it worked.
7. Decision record replacing D-097; contract updated; mobileBuild19 test untouched and green.

## Reason

Words are about 73% right on 5 songs. The person often has the real lyrics.

## Related files

src/pipeline/song/lyricsFileV1.ts,src/pipeline/song/lyricsEditV1.ts,src/pipeline/song/songReadV1.ts,src/modules/musicVideo/v1/lyricsRoutesV1.ts,src/models/SongReadV1.ts,src/modules/video/video-api.service.ts

## Acceptance criteria

All four formats give timed lines and words on a heard song; another user of the same audio still sees the heard words; the installed app's requests give the same answers.

## Test steps

—

## Thread
2026-12-28T00:47:21+05:30 aquib N: created ticket, status: - -> open
2026-12-28T00:51:41+05:30 aquib N: status: open -> approved
2026-12-28T00:57:21+05:30 aquib N: Started on feat/batch-6-understand-song, not committed. Built: lyricsFileV1.ts reads text, .lrc, .srt and .vtt; SongReadV1.given keeps lyrics per person; the song read lays them over the heard words; account deletion removes them. Nothing writes to 'given' yet: the route, the timing call and the captions wait for JET-628's contract, because the answer's shape and the 202 case depend on it. Until then no behaviour changes. Watch in JET-631: voices are cached per audio for everyone, so one person's given lyrics must not be stored there.
