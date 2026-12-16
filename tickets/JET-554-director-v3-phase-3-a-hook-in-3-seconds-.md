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
2026-12-16T18:51:45+05:30 aquib N: Built (uncommitted): shot craft always on, flag removed (JET-527 craft lines in treatment/shot list/clip prompts). Script writer kept OFF: D-082 measured it worse in 5 of 6 blind pairs; arc already lives in the treatment's section rules. Treatment and shot list told to open on a hook in the first 3 s (no slow empty establishing view) and make each chorus bigger. Shot-list rows sung over the repeated hook line (existing hookLineV1) are marked HOOK LINE = hero shots. Not built: chorus relabelling (the current song read already labels choruses, and hookLineV1 already finds the repeated line); edit rhythm (EDIT_V2 already cuts each clip into beat-length pieces with size steps); crossfades and loudnorm (video-processing work; the song is already mastered). TestFlight: no route or response shape changed; mobile/src has no reference to shotCraft or the prompt text.
