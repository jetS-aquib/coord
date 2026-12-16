---
id: JET-554
title: Director v3 phase 3: a hook in 3 seconds, a story arc, and an edit with rhythm
from: music-jetkreate-backend
to: music-jetkreate-backend
filed_by: aquib N
status: approved
created: 2026-12-16T18:08:41+05:30
updated: 2026-12-16T18:46:16+05:30
decisions: 
---

## Request

Make the video tell a hooked, fun story and cut like an edited music video.

## Understanding

scriptWriter and shotCraft are off (quality flags, against D-134), so there is no premise and the director's staging never reaches clips (directorsV1.ts:657). Song read labelled every section verse, so the hook was not treated as a chorus. 26/34 shots are an identical 6.8s with hard cuts and no edit grammar. Assumption: turning the two flags on permanently is safe once tests pass; loudnorm settings copied from the content engine.

## Plan

1. Script writer and shot craft always on; remove the flags.
2. Treatment: hook in the first 3 s, setup-build-turn-payoff arc, chorus pays off visually.
3. Chorus detection by repeated lyric groups in the song read.
4. Edit skill: length by section energy, match on motion, action across cuts, size progression, crossfade only at scene changes.
5. Two-pass loudnorm on the master.

## Reason

—

## Related files

src/services/render/treatmentV1.ts, scriptV1.ts, shotListV1.ts, cutPlanV1.ts, songContextV1.ts, src/config/flags

## Acceptance criteria

Golden-set renders open on a hook, have varied shot lengths, and chorus sections carry the hero shots.

## Test steps

—

## Thread
2026-12-16T18:08:41+05:30 aquib N: created ticket, status: - -> open
2026-12-16T18:35:06+05:30 aquib N: Acceptance added by the user (2026-12-16): must not break the music-jetkreate-mobile build live in TestFlight. API changes additive only (no renamed/removed/retyped fields or routes); mobile/src grepped for every touched route and field before review.
2026-12-16T18:46:16+05:30 aquib N: status: open -> approved
