---
id: JET-530
title: Music render/video payload fixes seen in iris end-to-end runs
from: iris
to: music-jetkreate-backend
filed_by: aquib N
status: approved
created: 2026-12-09T16:54:24+05:30
updated: 2026-12-09T17:45:52+05:30
decisions: 
---

## Request

Fix six backend issues seen while watching two 20s renders end to end from iris (2026-12-09).

## Understanding

Observed from iris at localhost:5001 against the local music backend. 1) Orphan projects: GET /videos returns projects with status in_production but no renderJobId, startJobId, renderStatus or startError, last updated weeks ago (mv_1793777050775_ocz5q8, mv_1792566114743_ehhik6); opening one returns 'No render in progress for this project'. 2) GET /projects/:id/detail returns assets.cast[].imageUrl as empty string while the call sheet for the same render has portraits. 3) Crew log copy: 'Heard the track: 164 BPM, 1 sections' (plural with 1). 4) publish.hashtags come back with and without a leading # depending on the run. 5) render payload fields progress and crew[] are relied on by iris (D-130) but are not in contracts/api-music-videos.md. 6) direction.place in detail can read 'At home' while direction.where is a palace courtyard. Assumptions: these are backend data/copy issues, not iris parsing; iris already works around 2 and 4 display-side (D-130) and hides orphans from In progress (D-131).

## Plan

1. Orphans: either set startError when a start never produced a job, or move such projects back to draft (one-off cleanup + guard in the start path).
2. detail: fill cast imageUrl from the same source the call sheet uses.
3. Pluralise the music-supervisor crew line.
4. Normalise hashtags to one form (with or without #) and say which in the contract.
5. Add progress (0-100) and crew[] {at, chair, line} to the render payload section of the contract.
6. Drop or reconcile direction.place when a custom where is set.

## Reason

Found during the D-130 / D-131 end-to-end UX review in iris.

## Related files

—

## Acceptance criteria

Opening any project listed as in_production reaches a render or shows its start error; detail cast has portraits; crew line reads '1 section'; hashtags consistent and documented; contract lists progress and crew.

## Test steps

—

## Thread
2026-12-09T16:54:24+05:30 aquib N: created ticket, status: - -> open
2026-12-09T17:45:52+05:30 aquib N: status: open -> approved
