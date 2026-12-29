---
id: D-169
title: Lyric fixes go line by line, by id; a text-only save still replaces only text
date: 2026-12-29
status: active
superseded_by: 
repos: music-jetkreate-backend, iris, music-jetkreate-mobile
tickets: JET-632
---

## Context

People need to fix a line's time and singer, and add, split, join and undo lines. The installed app sends every line's text with no id and cannot be changed quickly.

## Options considered

A: send the whole list again with more fields. B: send only the changed lines, by id. C: a new route.

## Decision

B, on the same PUT /lyrics. A line's id is the time it was read with, so old reads need no migration, and it stays when the time changes. A text-only save keeps fixes made by id. Voice names are carried over when a song is listened to again, so a saved singer cannot become someone else.

## Reason

With A, the installed app would wipe fixes made elsewhere, and two screens open at once would overwrite each other. C would give two places that save the same thing.

## Consequences

The ids change when a song is read again, so an old screen gets a 409 and loads again. The corrections themselves move with their lines. Echo choices are kept but no echo gets lips until the rules are settled.
