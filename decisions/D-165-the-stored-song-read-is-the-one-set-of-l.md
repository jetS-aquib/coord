---
id: D-165
title: The stored song read is the one set of lyrics for story, cast and captions
date: 2026-12-29
status: active
superseded_by: 
repos: music-jetkreate-backend, video-processing-backend
tickets: JET-640
---

## Context

Captions were burnt from the video service's own 24-hour transcript plus our corrected lines. Transcribed again, a song gave only 57% of lines the same words and start, so a correction could appear beside the old line. Casting read a copy of the lyrics that was filled once and never refreshed. A read whose words failed counted as good for ever.

## Options considered

Keep sending only corrections; send corrections with looser matching; send the whole stored song every time

## Decision

Every captioned stitch sends the stored lines whole, with word times, given lyrics and corrections laid over (timedLyrics, JET-628). The video service transcribes only a song we hold no words for. Cast and story use what the person typed on the project, else the read as it is now, else the transcript; nothing is copied onto MusicVideo.lyrics any more, which replaces that part of D-030 (its transcript store stays). A read whose words failed, or that Whisper wrote when Gemini was asked, is asked for again and not charged, and never replaces good stored words. When a song is read again each correction moves to the new line sung at that moment.

## Reason

One source cannot disagree with itself. Matching corrections by time against a second transcript cannot be made safe. Without moving corrections, raising SONG_READ_CACHE_V1 would have silently dropped every one of them.

## Consequences

The video service must be released first: an older one refuses timedLyrics, and songs would be read twice. Raising the version to 12 reads each stored song once more on its next use. A film finished before this is stitched once more the next time its lyrics are saved, even if nothing changed. Accented Latin words are misspelt on this path until JET-641. If a new read splits one corrected line in two, the correction sits on one part.
