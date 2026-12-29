---
owner: video-processing-backend
status: active
---

# /api/v1/lyric-alignment

Written for JET-628. A person gives the right lyrics; this says when each word
is sung. Nothing is transcribed. One short Gemini text call (3 to 27 s) writes
Roman-typed Hindi, Punjabi and other languages in their own script, for the
listening only. Lines with no Roman letters are not sent.

Needs `X-Service-Assertion`, minted as for stitching. The body is `extra="forbid"`.

## `POST /api/v1/lyric-alignment`

```jsonc
// request
{
  "audioUrl": "https://…/song.mp3",       // the whole song, not the vocal stem
  "lines": [                              // 1 to 1000, in sung order, every repeat written out
    { "text": "teri walk mein taan hai" },
    { "text": "तेरी वॉक", "start": 24.0, "end": 26.0 }   // rough times are optional
  ],
  "callbackRequested": true               // optional
}
// 200
{
  "lines": [
    { "text": "teri walk mein taan hai", "start": 21.76, "end": 23.4,
      "words": [ { "text": "teri", "start": 21.76, "end": 22.1, "confidence": 0.31, "sure": true } ] }
  ],
  "cached": false,
  "usage": { "id": "…", "models": [ … ] }  // optional, JET-651
}
```

- **Words in are words out**: same words, spelling, script and order. A line is
  split on spaces.
- Times are seconds in the song, never overlapping and never going backwards.
- **`sure: false` means the time only keeps the word in order.** The word was not
  found: never sung, sung very differently, or with no letters (`♪`, `66`). Fine
  for a caption; do not lip sync to it. `confidence` (0 to 1) is for logs: its
  numbers are small, and 0.03 can be a sure word. Never compare it to a cut-off.
- Rough times (`.lrc`, `.srt`) are used only for a line the song did not
  give a sure answer for, only when it was heard more than 3 s away from them,
  and only when they fit between its sure neighbours. They never move a word
  that was found.
- Write every repeat in full. One missing chorus is absorbed; many make the
  lines after them unsure.

**`usage`** (JET-651): the Gemini tokens the script call used, in the shape and
with the rules of song-read's (video-song-read.md). A cached answer repeats the
same `id`: record each `id` once. Absent, not null, when no call was made (no
Roman letters in the lines) or the cached answer is older than the field. A
timing that fails after the call carries it in its callback.

**Slow songs.** As on song-read: with `callbackRequested`, an answer not ready in
about 20 s is `202 {"status": "processing", "request_id"}`, then the usual
callback with `jobId = request_id`. On `completed`, send the same request again:
it is answered from a cache kept for a day. Without the flag the call waits.

| status | when |
|---|---|
| 401 | no assertion, or an invalid, expired or replayed one |
| 409 | cancelled through `/api/v1/song-read/cancel` for the same audio |
| 422 | a bad field, or words that cannot be placed on this song at all |
| 502 | the audio could not be fetched, or Gemini could not write the script; try again |
| 503 | the server is full (honour `Retry-After`), or has no aligner or no `GEMINI_API_KEY` |

## Burning the words

Send `lines` back, as it came or edited by the person, as `timedLyrics` on the
lyrics stitch or `segment-concat`. See video-stitching.md.
