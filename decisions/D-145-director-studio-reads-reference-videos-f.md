---
id: D-145
title: Director studio reads reference videos from YouTube and public GCS links; only grammar is kept
date: 2026-12-18
status: active
superseded_by: 
repos: music-jetkreate-backend, video-processing-backend, music-jetkreate-web
tickets: JET-579, JET-580
---

## Context

The team tunes directors against trending music videos. Uploading each file by hand is slow; most references are on YouTube. The admin asked for YouTube and public GCS links, several at once.

## Options considered

(a) uploads only; (b) backend downloads YouTube itself; (c) video-processing copies YouTube into our bucket (yt-dlp), everything else unchanged; (d) video-processing reads YouTube directly in analysis and frame extraction (two downloads each).

## Decision

(c). Links are limited to fixed hosts (youtube.com/youtu.be, storage.googleapis.com) so the video service can't be pointed at internal addresses. Public GCS links are read in place and never deleted (not ours). Uploads and YouTube copies are deleted right after reading. Reads run one at a time per backend instance. Admin-only (config.write).

## Reason

One download per video, all download and ffmpeg work stays in video-processing (JET-577), and analysis code needs no change.

## Consequences

Downloading from YouTube is against YouTube's terms of service. We accept it for an internal, admin-only tool that keeps only shot grammar (cut timing, shot types, kinds of place), never the footage, people or content, and deletes the copy within minutes. If that changes (users get this, or footage is kept), revisit. yt-dlp breaks when YouTube changes; a failed fetch marks the reference failed with the reason.
