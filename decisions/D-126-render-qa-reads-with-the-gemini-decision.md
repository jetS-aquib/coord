---
id: D-126
title: Render QA reads with the Gemini Decisions API, not flash; shadow first
date: 2026-12-08
status: superseded
superseded_by: D-127
repos: music-jetkreate-backend
tickets: JET-525, JET-526
---

## Context

The still check and clip QA asked gemini-3-flash-preview closed questions (a people count and booleans) at LOW/high thinking. Clip QA cost about $0.011 and 14s per clip. Google released the Decisions API (gemini-decision-1): calibrated probabilities over fixed answers, no output tokens, $0.10/M input.

## Options considered

1) Keep flash. 2) Decisions on bare questions. 3) Decisions with per-question true/false criteria. 4) Decisions on the whole video instead of 6 frames. 5) Decisions with a lower yes cut-off (0.3). 6) Decisions only when confident, flash otherwise.

## Decision

Option 3, behind a per-check flag that starts in shadow, plus a deterministic ffmpeg scdet scene-jump check inside clips. The hero take pick and the correction rewrite stay on flash for now.

## Reason

Human-labelled (JET-525): on 13 clips flash had failed for a re-render, Decisions was right on 11 and flash on 3; flash false-alarmed on all 10 fine ones. On 60 stills: same redraw decision 95% vs flash 88%. 6-20x cheaper and about 4x faster per check. Rejected: bare questions (87%, a raised-arms false alarm), whole video (24 of 40 clips falsely flagged as panels), cut-off 0.3 (37 false still redraws), confidence routing (under 12% of calls confident on every answer).

## Consequences

Decisions missed 2 of 3 real defects, both mid-clip jumps, hence the scdet check. Shadow mode first because the labelled set is small (13 clips) and every labelled clip was one flash had failed. The reference sheet holds cast only, so location is judged from text alone by either model. The SDK stays at 2.17 (raw fetch) until bumping it is its own change.
