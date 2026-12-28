---
id: JET-640
title: One set of lyrics everywhere: always send the stored words to the stitch, keep casting in step, retry failed song reads
from: video-processing-backend
to: music-jetkreate-backend
filed_by: aquib N
status: approved
created: 2026-12-29T01:03:23+05:30
updated: 2026-12-29T02:24:37+05:30
decisions: D-164, D-165
---

## Request

Make story, casting, captions and lip sync use the same lyrics and times. Found by the song read audit in video-processing-backend.

## Understanding

The song read is stored here for good, but the stitch is sent only corrected lines. The rest are burnt from the video service's own transcript, kept 24 hours; after that the song is transcribed again, and across repeat readings only 57% of lines had the same words and start time. A correction can then be burnt beside the wrong line it replaces (reproduced in the video service). Casting reads MusicVideo.lyrics, which fillLyricsV1 does not refresh once filled. A read whose words failed counts as fresh because only downbeats and the version are checked. SONG_READ_CACHE_V1 is 11 and predates the latest lyric fixes. The casting, freshness and version points come from reading the code, not from running it. Assumptions: the stitch already takes timed lyrics (JET-628), so no new video service field is needed for captions; this overlaps step 5 of JET-629 (send timed words on every stitch), which stays there, and this request widens it to heard lyrics with no upload; raising the version re-reads each stored song once when next used, which costs one read each; typed lyrics are kept.

## Plan

1. Tests first.
2. With JET-629 step 5: every stitch that shows lyrics sends the full stored lines as timed lyrics, corrections and given lyrics laid over, whether or not anything was edited.
3. Casting reads the current lyrics instead of the copy filled once.
4. A stored read whose words failed is not fresh, so it is read again; uses the field from the video service request.
5. Store the word times and doubtful marks when the video service sends them.
6. Raise SONG_READ_CACHE_V1 once the video service request is deployed, so songs are re-read once and not twice.

## Reason

Captions can show different words from the ones the story and lip sync were made from, and a corrected line can appear next to the wrong one.

## Related files

src/pipeline/song/songReadV1.ts,src/pipeline/song/lyricsEditV1.ts,src/pipeline/assembly/stitchV1.ts,src/pipeline/run/startRenderV1.ts,src/models/SongReadV1.ts,src/modules/video/videoApi/stitchV1.ts,src/modules/video/videoApi/typesV1.ts

## Acceptance criteria

A render stitched days after its song read burns exactly the stored words. A corrected line never appears beside the old one. Casting sees corrected lyrics. A song whose words failed once gets them on the next read.

## Test steps

Run the video service with JET-628 and JET-639, and this backend against it.

1. `POST /api/v1/music-videos/song-read` with a song's `audioUrl`. Lines carry `words` with times, and some carry `doubtful: true`.
2. `PUT /api/v1/music-videos/lyrics` with one line's `start` and `end` and a new `text`. Make a short captioned film. The new line shows once, the old one never, and the video service logs "timed lines given; nothing transcribed".
3. In the database set that song's `cacheVersion` to 11 and ask for the read again. The correction is still there.
4. Start the video service with an empty GEMINI_API_KEY and `WHISPER_MODEL=nope`, and read a new song: tempo, no lines. Start it normally, wait 5 minutes and read again: the lines are there.

## Thread
2026-12-29T01:03:23+05:30 aquib N: created ticket, status: - -> open
2026-12-29T01:05:03+05:30 aquib N: status: open -> approved
2026-12-29T02:23:54+05:30 aquib N: linked decision D-164 (One set of lyrics: the stored song read feeds story, cast and captions)
2026-12-29T02:24:37+05:30 aquib N: linked decision D-165 (The stored song read is the one set of lyrics for story, cast and captions)
2026-12-29T02:24:37+05:30 aquib N: Built, not committed. Beyond the plan: corrections are moved to the new lines when a song is read again, because raising the version would have dropped them all; a read Whisper wrote when Gemini was asked is also asked for again; failed reads are not charged. Casting: lyrics the person typed on the project still win. Accented Latin words need JET-641 in the video service. Not tried: a real stitch end to end.
