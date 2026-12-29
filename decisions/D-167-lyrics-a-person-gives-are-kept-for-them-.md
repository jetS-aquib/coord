---
id: D-167
title: Lyrics a person gives are kept for them alone and timed to the voice
date: 2026-12-29
status: active
superseded_by: 
repos: music-jetkreate-backend, video-processing-backend
tickets: JET-629
---

## Context

D-097 spread typed lyrics evenly and wrote them on the song read, which everyone with the same audio shares. The video service can now time given words (JET-628).

## Options considered

Wait for the times before answering; answer 202 and make the app ask again; save quick times at once and replace them when the voice times arrive

## Decision

Given lyrics live in SongReadV1.given, one entry a person. They are saved at once with the file's own times or an even spread, then timed by /api/v1/lyric-alignment. Under 30% of words found means they are not this song's words, and the quick times stay. A render waits up to 3 minutes for the times. POST /lyrics/given works on any song; POST /lyrics/manual keeps its checks and shape. Library tracks still refuse.

## Reason

The installed app cannot read a 202, and one person's words must not reach another. On real songs 76 to 100% of words were found with the right lyrics and 1 to 2% with another song's, so 30% separates them safely.

## Consequences

The timing under way is lost if the server restarts; giving the lyrics again fixes it. Who sings is listened for again on every plan of such a song until JET-631 keeps it with the lyrics.
