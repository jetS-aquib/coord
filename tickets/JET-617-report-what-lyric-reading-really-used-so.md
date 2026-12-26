---
id: JET-617
title: Report what lyric reading really used, so its true cost can be logged
from: music-jetkreate-backend
to: video-processing-backend
filed_by: aquib N
status: review
created: 2026-12-26T19:15:17+05:30
updated: 2026-12-26T19:27:41+05:30
decisions: 
---

## Request

Say how many Gemini tokens each lyric read used, per model, in the song-read and lyric-transcription answers. The music backend turns that into money. Today it logs a flat guess of $0.01 per minute of song.

## Understanding

One read makes several paid Gemini calls: the whole mix, pieces of the vocal stem, and the lyric sheet, on two models (settings.lyric_gemini_model and SHEET_MODEL), with retries. _post in gemini_transcriber.py already sees every call and adds tokens to the read's collector (core/timing.py), but only for the logs, and as one total for all models. Thinking tokens (thoughtsTokenCount) are not counted, and Google bills them as output.
This service reports tokens only, never money: prices stay in one table in the music backend (JET-602).
From reading the code, the hard part: a read slower than the inline wait answers 202, and the caller then asks again and gets the cached read. So the usage must be kept with the cached transcript and read, or it is lost for exactly the longest songs. Because the same usage can then be returned several times (cache, joined reads, transcription followed by song-read), it carries an id made once per real run, and the caller records each id once.
Assumptions: the callback payload stays as it is for completed reads, since the caller fetches the result. A cancelled or failed read has no result to fetch, so its usage goes in that callback. A stitch that has to transcribe for itself runs outside the read collector today; include it if the change is small, otherwise say so on this request. Demucs and Whisper run on our own server and are not counted. If Google returns no usage for a call, say it is unknown rather than 0.
Compatibility rule (dev's): optional fields only, absent when there is nothing to report; nothing existing changes, and older callers ignore them. Code rules (dev's, 2026-12-26): simple code; small files; a short docstring on each shared function; moving code and changing behaviour go in separate commits.

## Plan

1. Failing tests first: a read with several calls on two models reports each model's tokens; the same read asked for again after a 202 reports the same usage and id.
2. In _post, collect per model: calls, failed calls, input tokens (audio and text apart when Google says), output tokens, thinking tokens, and calls with unknown usage.
3. Keep the usage and its id beside the cached transcript, and copy it into the song read made from it. Entries cached before this simply have none. Do not change READ_VERSION: the sections do not change.
4. Add optional "usage" to the song-read and lyric-transcription answers: { "id": "...", "models": [ { "model", "calls", "failedCalls", "unknownCalls", "inputTokens", "audioInputTokens", "outputTokens", "thinkingTokens" } ] }.
5. Add the same field to the callback of a cancelled or failed read, when calls were made.
6. A read that failed on Gemini and fell back to Whisper still reports the Gemini calls.
7. Check whether a stitch that transcribes for itself can report the same way.
8. Update the contracts video-song-read.md and video-transcription.md.

## Reason

Batch 3 of the music video plan (Money and logs): every AI call has a real cost. Lyric reading is the only AI work whose cost is still a guess.

## Related files

app/processors/lyrics/gemini_transcriber.py, app/core/timing.py, app/services/transcription.py, app/services/song_read.py, app/api/v1/routes/song_read.py, app/api/v1/routes/transcription.py, app/api/v1/deferred.py, app/schemas/song_read.py, app/schemas/transcription.py, .coord/contracts/video-song-read.md, .coord/contracts/video-transcription.md

## Acceptance criteria

The reported tokens for one read equal the sum of its [GEMINI-CALL] log lines, plus thinking tokens. A read that went to 202 reports its usage when fetched. Reading the same song twice returns the same id and makes no new calls. A cancelled read reports the calls it had already made. Without usage the answers are exactly as today, and all existing tests pass. Words, sections and timings do not change.

## Test steps

Without cost: run `.venv/bin/python -m pytest -q tests/test_gemini_usage.py` (fake Gemini answers). 15 pass.

With a real read (paid, needs a yes first), once it is deployed or running locally with a Gemini key:
1. POST /api/v1/song-read with a new song, "lyricEngine": "gemini" and "callbackRequested": true. A long song answers 202.
2. After the callback, send the same request again. The answer has "usage" with an id and one entry per model.
3. Add up prompt_tokens, output_tokens and thinking_tokens on that read's [GEMINI-CALL] log lines. They equal the sums in "usage".
4. Send it once more. Same id, and no new [GEMINI-CALL] lines.
5. Send a song with "lyricEngine": "whisper" that no one read before. The answer has no "usage" field.

## Thread
2026-12-26T19:15:17+05:30 aquib N: created ticket, status: - -> open
2026-12-26T19:19:38+05:30 aquib N: status: open -> approved
2026-12-26T19:27:35+05:30 aquib N: Built, not committed. Shape is step 4 of the plan, unchanged. For JET-602: record each id once, whatever 'cached' says (a 202 read is always fetched as cached). audioInputTokens is part of inputTokens and is absent when Google never split them. A failed call has no token count, so it is in both failedCalls and unknownCalls. Plan step 7: a stitch that transcribes for itself does not report on its job, because that needs new fields on the job state, two callbacks and other contracts; its usage is kept with the cached transcript, so the next read of that song returns it.
2026-12-26T19:27:41+05:30 aquib N: status: approved -> in_progress
2026-12-26T19:27:41+05:30 aquib N: status: in_progress -> review
2026-12-26T19:29:28+05:30 aquib N: Committed baa45b8 on feat/jet-617-gemini-usage, not pushed.
