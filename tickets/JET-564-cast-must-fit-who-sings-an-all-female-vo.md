---
id: JET-564
title: Cast must fit who sings: an all-female vocal got a director cast of one man
from: music-jetkreate-backend
to: music-jetkreate-backend
filed_by: aquib N
status: approved
created: 2026-12-18T00:53:27+05:30
updated: 2026-12-18T01:46:53+05:30
decisions: 
---

## Request

On GmjHindi-Song3 (one female voice throughout), a director picked a single cast member, a man. The song's voice should drive the cast: a female vocal needs a woman on screen as the singer, and lip sync must never end up with nobody who can sing the voice.

## Understanding

Assumptions: the lead performer should match the main vocal's gender unless the person chose a cast photo themselves (their own face or a picked co-star always wins, and we say so in the call sheet). Applies to every render, not just lip sync, since a woman's voice over a man performing reads wrong either way. Duets: one cast member per voice where we can. The voices listen (~30 s, one Gemini audio call, cached per song) would then run at read time for every song, not only on lip sync.

## Plan

1. Warm songVoicesV1 with the song read (cached per audio) so casting can see it.
2. Casting (director cast pick): pass the main voice's gender; the lead performer is that gender; a second voice adds a second cast member of its gender when the director allows two.
3. Person's own photos win; when they clash with the voice, the call sheet says so (no block).
4. Lip sync: refuse at plan time with a plain message if no cast member can sing the main voice.
5. Tests: female vocal -> female lead; duet -> one each; own male photo on a female vocal -> kept, warned.

## Reason

The song's voices are already heard (voicesV1: gender per voice) but only on lip-sync renders and only after casting. Casting from the brief and director ignores them, so the lead can be the wrong gender for the voice; on lip sync that leaves the voice with no singer, so no shot sings.

## Related files

—

## Acceptance criteria

—

## Test steps

—

## Thread
2026-12-18T00:53:27+05:30 aquib N: created ticket, status: - -> open
2026-12-18T01:46:53+05:30 aquib N: status: open -> approved
