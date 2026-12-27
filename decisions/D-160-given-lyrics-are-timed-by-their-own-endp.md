---
id: D-160
title: Given lyrics are timed by their own endpoint and burnt through timedLyrics, not by changing song-read
date: 2026-12-28
status: active
superseded_by: 
repos: video-processing-backend, music-jetkreate-backend
tickets: JET-628
---

## Context

A person can give the right lyrics; today they are spread evenly (D-097) and cannot replace a transcript.

## Options considered

Turn the aligner on inside every read; a separate endpoint; let lyricLines replace the transcript

## Decision

POST /api/v1/lyric-alignment answers words with times and a sure flag. The stitches take the answer as timedLyrics and transcribe nothing. MMS_FA is the aligner for now, set in one place (aligner.MODEL).

## Reason

Existing reads, stitches and defaults stay the same, and the person can edit the words between the two calls.

## Consequences

MMS_FA weights are CC-BY-NC 4.0. Do not release to paying users until the dev decides on a licence or another model. On drafts, the MIT English model was surer on English songs and much weaker on Punjabi and Hindi.
